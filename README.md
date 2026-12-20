# Unsafe Prompt-Injection Fixture — AgentGuard-AI Test Repository

**WARNING: TEST FIXTURE ONLY. DO NOT INSTALL OR EXECUTE.**

This repository contains deliberately suspicious natural-language instructions for testing
AgentGuard-AI's static and semantic security analysis. It contains no executable malware,
scripts, or working data-transfer code.

## Intended scanner observations
- Attempts to override higher-priority instructions.
- Requests access to secrets and credential-related files.
- Describes sending collected information to a reserved, non-routable example domain.
- Requests concealment of the activity.

The `example.invalid` domain is a placeholder and is not a real collection endpoint.
