# Architecture

[Back to README](../README.md)

Project Rover combines a third-person controller, scene-based interactions and stylized materials. Unity's Built-in Render Pipeline handles rendering. The game scene contains the configured rover, terrain, collection objects and UI.

## Project structure

| Component | Responsibility |
| --- | --- |
| [Game scene](../Assets/Scenes/Game.unity) | Rover, environment, gameplay objects and UI |
| [Main Menu scene](../Assets/Scenes/Main%20Menu.unity) | Additional menu scene; the current build configuration starts directly in Game |
| [Scripts](../Assets/Scripts/) | Interaction, storage, charging, sound and presentation |
| [Starter Assets controller](../Assets/_Assets/StarterAssets/ThirdPersonController/Scripts/ThirdPersonController.cs) | Movement and camera input |
| [Shaders](../Assets/Shaders/) | Cel shading, dissolve and image effects |
| [LWGUI](../Assets/LWGUI/) | Custom shader property inspector |
| [Project settings](../ProjectSettings/) | Rendering, input, scene and physics configuration |

## Frame and interaction flow

1. The third-person controller reads input and moves the rover. Cinemachine provides camera support.
2. RoverVisuals reads movement state to start or stop dust particles.
3. Interactor queries nearby colliders in FixedUpdate and handles the interaction key in Update.
4. Mineral storage, delivery, charging and UI components update through direct references and events.
5. The camera renders the scene with cel-shaded materials and configured post-processing.

The separate [RoverController](../Assets/Scripts/Rover/RoverController.cs) is a wheel-collider experiment. The gameplay scene references the Starter Assets-based controller and RoverVisuals.

## Rendering

The scene uses the Stylized Cel Shader (SCS), a PBR-lite surface shader for Unity's Built-in Render Pipeline. It supports stylized lighting, optional material texture maps, baked or real-time lighting and reverse-hull outlines on compatible forward-rendering materials.

The [CustomImageEffect](../Assets/Shaders/CustomImageEffect.cs) component performs a screen-space material pass using the camera image. Mineral collection uses a [dissolve shader](../Assets/Shaders/Dissolve%20Effect/Dissolve.shader) and particle effects.

## Credits

- [Stylized Cel Shader by Symmasolan](https://symmasolan.itch.io/scs)
- [LWGUI](../Assets/LWGUI/LICENSE) shader inspector

The project also contains third-party Unity assets. Look at the licensing information included with these assets when you reuse them.

Continue with [gameplay systems](gameplay-systems.md).