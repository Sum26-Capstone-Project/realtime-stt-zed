# Realtime STT for Zed

This Zed extension starts the local realtime speech-to-text service used for Agent prompt dictation. Zed captures microphone audio, streams it over WebSocket to `127.0.0.1:8765`, and inserts returned partial and final transcripts into the active Agent prompt.

## How it works

The extension exposes minimal LSP and MCP stubs solely to participate in Zed's extension lifecycle. Both launchers can start the local service. The MCP launcher also runs a watchdog that stops it after the Zed process exits.

The Agent panel offers English, Russian, French, German, Spanish, Chinese, Italian, Japanese, and Korean, and sends the selected language to the service before streaming.

## Repository layout

- `src/lib.rs` registers the extension and launches the LSP/MCP entry points.
- `lsp-stub.py` and `mcp-stub.py` keep Zed lifecycle slots alive.
- `start-server.sh` and `stop-server.sh` manage the service on port 8765.
- `server/` is the pinned upstream STT-server submodule. Initialise it after cloning if server sources are needed.
