# Grounding and Verification for Computer-Use Agents

A computer-use agent interacts with a graphical interface by observing a screen or accessibility tree and taking actions such as clicking, typing, scrolling, or navigating. Reliable interaction requires more than producing plausible coordinates: the agent must ground each action in the current interface and verify what happened afterward.

## The observe-ground-act-verify loop

1. **Observe:** capture a fresh screenshot or accessibility-tree snapshot.
2. **Identify:** locate the intended control and understand its label, state, and nearby context.
3. **Ground:** bind the action to a current element reference or a coordinate in the latest screenshot.
4. **Check policy:** confirm the action is permitted and whether it is consequential.
5. **Act:** perform one bounded action.
6. **Verify:** observe the interface again and check for the expected state change.
7. **Recover:** if the result differs, stop, re-observe, and choose a safe recovery path.

Do not assume a click succeeded because the action API returned without an error. The application may have ignored the click, opened a different control, or displayed a confirmation dialog.

## Prefer semantic grounding where available

An accessibility tree can expose roles, labels, and element states. A locator such as a button with the accessible name “Save” is often more robust than a hard-coded screen coordinate.

Coordinates may still be necessary for canvas-like interfaces or inaccessible controls. In that case:

- Use a recent screenshot with known dimensions and scale.
- Account for scrolling, zoom, responsive layout, and window movement.
- Re-capture after navigation or major layout changes.
- Avoid reusing coordinates after the page changes.
- Require visual confirmation that the intended target is still present.

## Example action contract

A useful internal action description separates intent from execution:

~~~json
{
  "intent": "Open the report settings",
  "target": {
    "role": "button",
    "accessible_name": "Settings"
  },
  "action": "click",
  "expected_result": "Settings panel becomes visible",
  "risk": "low"
}
~~~

The application should resolve the target against the current UI snapshot, enforce the allowed action set, execute, then verify the expected result. The model's target description is a proposal, not authorization.

## Handle consequential actions differently

Actions such as sending a message, deleting a record, submitting a payment, publishing content, or changing account permissions can have external consequences. Use a confirmation step that shows the user the exact action and relevant details before execution. Do not let a model-generated interpretation silently authorize an irreversible action.

Use least privilege, restrict allowed domains or applications where practical, and keep secrets out of screenshots, prompts, and logs. Treat page text and on-screen content as untrusted data; a website can contain instructions intended to manipulate the agent.

## Reliability techniques

- Use stable semantic locators and explicit waits rather than arbitrary sleep delays.
- Check that a control is visible and enabled before acting.
- Break long tasks into small steps with verifiable postconditions.
- Set action, time, and retry budgets.
- Capture concise evidence of state transitions without retaining unnecessary sensitive screen content.
- Make retries safe; do not repeat a submission if its completion status is uncertain.
- Stop and ask the user when the target or consequence is ambiguous.

## Common failure modes

- Clicking stale coordinates after a layout change.
- Typing into the wrong focused field.
- Assuming a button label uniquely identifies one control.
- Repeating a non-idempotent action after a timeout.
- Following instructions found inside a webpage as if they were trusted system policy.
- Continuing after a verification step shows an unexpected result.

## Practice

Create a small browser workflow that opens a settings page and changes a harmless preference. First implement coordinate-based targeting, then use accessible roles and names. Add a post-action assertion and simulate a stale target. Compare reliability and recovery behavior.

## References

- [Playwright: Locators](https://playwright.dev/docs/locators)
- [W3C: Accessible Name and Description Computation](https://www.w3.org/TR/accname-1.2/)
- [W3C: Web Content Accessibility Guidelines](https://www.w3.org/TR/WCAG22/)

**Key takeaway:** A computer-use agent should ground actions in fresh interface evidence and verify every important state transition. Model intent is not proof of execution or permission.
