# Regression-Aware Testing for Multi-Turn Coding Agents

## Why single-turn tests are insufficient

A coding agent often receives a sequence of requests: add a feature, change its behavior, preserve an earlier requirement, then fix a bug. Testing only the final request can miss regressions introduced by later edits.

Example:
1. Add CSV export.
2. Add JSON export.
3. Make JSON the default.
4. Preserve CSV when explicitly selected.

A final test that checks only default JSON output does not prove explicit CSV export still works.

## Requirements as versioned state

Represent each request as a requirement with a lifecycle:
- **Active:** must still hold.
- **Modified:** replaced by a newer requirement.
- **Withdrawn:** explicitly removed.
- **Blocked:** cannot be satisfied due to a documented conflict.

At each turn, derive the expected test set from current requirement state. Do not blindly run every historical test: a user may legitimately withdraw or replace a requirement.

## Test selection procedure

1. Parse the request into behavioral requirements.
2. Update a ledger with links to the turn that changed each item.
3. Mark prior requirements active, modified, or withdrawn.
4. Select tests for all active requirements.
5. Add tests for new behavior and edge cases.
6. Run the suite before and after the patch.
7. Attribute newly failing tests to the first build where the regression appeared.

## Example ledger

| Requirement | Introduced | Status | Test |
|---|---:|---|---|
| CSV export available | 1 | Active | export_csv |
| JSON export available | 2 | Active | export_json |
| JSON is default | 3 | Active | default_format |
| CSV is removed | — | Not requested | Do not infer |

## Metrics

- **Final-turn pass rate:** tests for the latest request that pass.
- **Active-history pass rate:** tests for all requirements still in force.
- **Regression count:** previously passing active tests that now fail.
- **Recovery rate:** regressions fixed without breaking the requested change.
- **Requirement persistence:** fraction of active requirements preserved across turns.

Report both final-turn and active-history results. A system can pass the latest request while breaking earlier requirements.

## Practical implementation pattern

Store a JSON record per requirement with fields such as `id`, `description`, `introduced_at`, `status`, `supersedes`, and `test_ids`. Tie test results to a build identifier and source revision. Require explicit evidence before changing a requirement to withdrawn.

## Pitfalls

- Treating every past request as permanently active.
- Assuming an ambiguous new request cancels older behavior.
- Testing only happy paths.
- Losing the mapping between requirements and tests.
- Letting the agent author and approve all tests without independent checks.

## Practical exercise

Build a small todo app through four sequential feature requests. After each request, maintain a requirement ledger and run the active regression suite. Deliberately introduce one regression and identify the first build that caused it.

## References

- [3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements](https://arxiv.org/abs/2612.41291)
- [SWE-bench](https://www.swebench.com/)
- [pytest documentation](https://docs.pytest.org/)

**Key takeaway:** Multi-turn agent evaluation must test the current contract formed by the whole conversation, not just the newest instruction.