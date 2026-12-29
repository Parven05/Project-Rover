# Getting started

[Back to README](../README.md)

## Requirements

- Unity Hub and Unity Editor 6000.2.12f1, matching [ProjectVersion.txt](../ProjectSettings/ProjectVersion.txt).
- Git and network access for restoring Unity packages.
- Use the right Unity build support module when you export a standalone or web build.

Package versions are recorded in [manifest.json](../Packages/manifest.json) and the package lock file. Use the Built-in Render Pipeline included in the project settings.

## Build and run

```powershell
git clone https://github.com/Parven05/Project-Rover.git
cd Project-Rover
```

1. In Unity Hub, add the local project folder and open it using Unity 6000.2.12f1.
2. Wait for asset import and package restoration to finish.
3. In the Project window, open [Game.unity](../Assets/Scenes/Game.unity).
4. Press **Play** to run the project in the Editor.

To export a build, open **File > Build Profiles**, select the required standalone platform, and check the scene list. Keep **Game** enabled in the scene list. Select **Build**, then choose an output directory.

## First run

Use the WASD or arrow keys to move and the mouse to look around. Press or hold **E** near minerals and delivery points. Move into a charging station to recharge the applicable battery indicator. The included Starter Assets input configuration also defines gamepad movement and look, Space for jump and Left Shift for sprint.

## Troubleshooting

| Problem | Check |
| --- | --- |
| Editor version mismatch | Use the recorded version to avoid unnecessary asset and package migrations. |
| Missing package or scripts | Allow the Package Manager to restore dependencies and inspect the Console. |
| Blank scene or missing UI | Open the configured scene, enter Play mode and check component references in the Inspector. |

## Credits

- [Stylized Cel Shader by Symmasolan](https://symmasolan.itch.io/scs)
- [LWGUI](../Assets/LWGUI/LICENSE) shader inspector

The project also contains third-party Unity assets. Look at the licensing information included with these assets when you reuse them.
