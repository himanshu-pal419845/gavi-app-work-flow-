# Garvi AI Agent — Phase 0 Status

## Completed in this iteration

- Existing Jetpack Compose UI preserved.
- Agent runtime boundary added.
- Model provider abstraction added.
- Offline demo model added for development.
- Tool interface and registry added.
- Permission risk model added.
- Security validation boundary added.

## Architecture

UI → AgentOrchestrator → ModelProvider / ToolRegistry → PermissionManager → SecurityManager

## Intentionally not implemented yet

- Real AI API credentials
- Remote network calls
- Real MCP transport
- Shell/file execution
- Persistent memory
- Production authentication

These should be added one layer at a time after the app builds cleanly.
