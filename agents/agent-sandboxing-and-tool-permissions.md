# Agent Sandboxing and Tool Permissions

An agent that can call APIs, run code, read files, or modify systems can turn a language-model mistake or prompt injection into a security incident. Sandboxing and least privilege limit the blast radius.

## Threat model

Treat user attachments, retrieved pages, tool outputs, generated code, and model-produced arguments as untrusted. Instructions embedded in retrieved text must remain data. Prompt wording alone is not a security boundary.

## Least privilege

Give each tool only required permissions: read-only search instead of unrestricted database access, scoped repository paths instead of whole-disk access, short-lived credentials, and per-resource authorization. Enforce authorization in the tool service; never trust model-supplied user IDs.

Separate read and write tools. Require trusted approval for irreversible actions such as payments, deletion, or publishing. Re-check permissions and target state immediately before execution.

## Sandbox design

For code execution, use an isolated container or micro-VM, a non-root user, read-only base filesystem, narrowly scoped mounts, disabled outbound network by default, CPU/memory/process/disk/time limits, and no privileged host mounts. Destroy or reset the environment after execution.

Containers are not perfect security boundaries. Keep hosts patched and use stronger isolation for hostile workloads.

## Tool-call controls

Validate typed schemas, enforce resource-level authorization, rate-limit calls, redact secrets from logs, and cap output size. Use prepare/approve/execute for destructive operations: show the exact target and action, obtain trusted approval, then re-check state and execute.

## Security tests

Test path traversal, command injection, SSRF, credential exposure, cross-tenant access, malicious tool output, and sandbox escape attempts. Include denial tests, not only successful workflows.

References: OWASP Top 10 for LLM Applications https://owasp.org/www-project-top-10-for-large-language-model-applications/; NIST SP 800-190.
