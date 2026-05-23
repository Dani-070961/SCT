# SCT – System Control Tool

Claude Code workspace for the SCT project — a PowerShell-based toolset for managing and testing GBAD system components.

## What's in SCT

| Script | Purpose |
|--------|---------|
| `SCT.ps1` | Main entry point; loads settings and launches the GUI |
| `TestSystemConnection.ps1` | Verifies connectivity to all configured servers |
| `TestNetworkComponentsConnection.ps1` | Pings and reports status of network equipment |
| `SystemStatus.ps1` | Displays live system and service health |
| `ShutdownAll.ps1` | Gracefully shuts down all managed nodes |

## Configuration

All runtime parameters live in `Settings\settings.xml`. Key sections:

- `NetEqAll` — network equipment inventory (name, IP, location)
- `Servers` / `ServersVR` — server groups
- `TimersDelays` — ping counts, watchdog intervals
- `GUI` — font size, window dimensions, auto-resolution

## Requirements

- Windows PowerShell 5.1+
- VMware PowerCLI (`VMware.Vim` module) for VM-related scripts
- Network access to the configured IP ranges

## Usage

Run scripts directly from the `SRC\` folder or launch the pre-built executables from `Application\`.
