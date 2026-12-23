# Limitations

[Back to README](../README.md)

## Code structure and practices

- Storage, delivery and visual managers expose static instance references. Their behavior depends on scene initialization order and correctly assigned Inspector references, making the systems harder to reuse or test independently.
- [Mineral](../Assets/Scripts/Mineral.cs) adds its data to storage inside OnDestroy. This means that normal scene shutdown or unrelated destruction can trigger collection behavior. A separate collection operation would give the gameplay action an explicit lifecycle.
- [MineralDeliveryUi](../Assets/Scripts/UI/MineralDeliveryUi.cs) subscribes to a delivery event without unsubscribing. Recreating the UI while its publisher survives can retain stale subscriptions.
- [SolarPanelUi](../Assets/Scripts/UI/SolarPanelUi.cs) combines energy simulation and UI rendering. Auto-charge uses the depletion rate despite a separate increase-rate field.

## Gameplay correctness

- Interaction uses the first collider in a fixed ten-element query buffer. It does not explicitly choose the nearest interactable, and holding E can invoke interactions repeatedly.
- Mineral collection updates storage only after the dissolve delay. Multiple minerals could begin collection before storage becomes occupied.
- Delivery counts every carried mineral, without checking whether it appears in the expected collection list or preventing duplicates.

See [gameplay systems](gameplay-systems.md) for the relevant implementation.