## Setup
- Download the latest release
- Copy `ShipbreakerIntegrationActions.dll` to `\Integrations\Shipbreaker` inside the Stream Integration App folder
- Launch the Stream Integration App and patch the game.
- Copy `ShipbreakerIntegration.dll` to inside `<Steam Install Folder>\steamapps\common\Hardspace Shipbreaker\Mods`
- Launch Hardspace Shipbreaker

## Integration Actions
- `push` : Pushes the player randomly
  - `forceMin` : The minimum amount of force that can be applied (default: 10000)
  - `forceMax` : The maximum amount of force that can be applied (default: 50000)
- `roll` : Causes the players camera to do a random barrel roll
  - `forceMin` : The minimum amount of force to apply to the barrel roll (default: 0.5)
  - `forceMax` : The maximum amount of force to apply to the barrel roll (default: 1.2)
- `equip_toggle` : Switches out the players currently equipped tool
