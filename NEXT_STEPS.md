# Garvi — Next Steps

## Phase 1 — AI Chat
1. Verify Gradle sync and run the app on an emulator/device.
2. Test typing, IME Send, Send button, loading state and multi-message chat.
3. Configure a real model provider through a secure secret/configuration path.
4. Add network error, timeout and retry handling.
5. Add streaming responses when the selected provider supports them.
6. Connect the Agent Activity screen to `AgentEvent` instead of static demo steps.
7. Add basic chat persistence after the in-memory flow is stable.

## Phase 2 — Tools
- Register real tools through `ToolRegistry`.
- Give every tool a risk level and permission requirement.
- Validate tool arguments before execution.
- Add explicit approval UI for sensitive actions.

## Phase 3 — MCP
- Add an MCP client boundary.
- Store approved server configuration securely.
- Validate and authorize MCP tools before execution.

## Security rule
Never hard-code API keys, access tokens, passwords, or private credentials in Kotlin source code or Git.
