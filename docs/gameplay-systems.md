# Gameplay systems

[Back to README](../README.md)

## Interaction

[Interactor](../Assets/Scripts/Interactor.cs) uses Physics.OverlapSphereNonAlloc to search within an interaction radius and a configured layer mask. The UI displays an indicator when objects are detected. While E is held, the first detected collider is checked for the [IInteractable](../Assets/Scripts/IInteractable.cs) interface.

## Mineral collection and delivery

Each [MineralDataSO](../Assets/Scripts/Scriptable%20Object/MineralDataSO.cs) asset holds a mineral's name, lore, characteristics, formula, sprite and prefab. The asset data can be edited in the Inspector.

1. Interact with a mineral when the rover's storage is empty.
2. [Mineral](../Assets/Scripts/Mineral.cs) begins a dissolve effect, removes itself from the visual manager and schedules destruction.
3. When it is destroyed, its data is placed in [RoverPocketStorage](../Assets/Scripts/RoverPocketStorage.cs).
4. Interact with the [MineralDeliveryArea](../Assets/Scripts/MineralDeliveryArea.cs) to append that data to the collected list and empty storage.
5. [MineralDeliveryUi](../Assets/Scripts/UI/MineralDeliveryUi.cs) updates the collected count when the delivery event is raised.

Storage holds one mineral at a time. The delivery area stores a list of collected mineral data and a list used to determine the expected total.

## Solar power

[SolarPanelUi](../Assets/Scripts/UI/SolarPanelUi.cs) tracks a power level from zero to 100. It subtracts power while the rover is moving and supports automatic charging while stationary or manual charging through a [ChargingSystem](../Assets/Scripts/ChargingSystem.cs) trigger.

Each UI battery bar represents a fraction of the maximum power. Adjust the charging rate, depletion rate and mode through the component Inspector.

## Visual feedback

[MineralsFxManager](../Assets/Scripts/MineralsFxManager.cs) checks the distance from the player to each mineral and toggles dust or glow particles. [RoverVisuals](../Assets/Scripts/Rover/RoverVisuals.cs) uses the rover's movement state to control its dust effect.

See [limitations](limitations.md) for the current lifecycle and interaction issues.