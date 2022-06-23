# Description

The `Ability` abstract class is part of the [Ability System](https://github.com/digocorbellini/EGaDS-Open-Project/wiki/Ability-System). `Ability` is the base class of all abilities that define how the player moves.

`Ability` inherits from [`ScriptableObject`](https://docs.unity3d.com/ScriptReference/ScriptableObject.html). Thus, by adding the `CreateAssetMenu` attribute, abilities can be attached to a game object in the inspector as an asset. (See Unity documentation for `ScriptableObject` for more info)

# Example

The following is an example ability that inherits this class. For a more detailed workflow, check [here](https://github.com/digocorbellini/EGaDS-Open-Project/wiki/Ability-System#typical-workflow)

```csharp
[CreateAssetMenu]
public class MyAbility : Ability
{
//TODO: finish
}
```

# Properties
- `int SlotIndex`: The slot index the ability is held in. If equal to `-1`, then the ability is not in a slot.

# Public Methods
- `bool GetKey()`: Returns true while the user holds down the key corresponding to this ability.
- `bool GetKeyDown()`: Returns true during the frame the user starts pressing down the key corresponding to this ability.
- `bool GetKeyUp()`: Returns true during the frame the user releases the key corresponding to this ability.

# Virtual Properties
- `bool IsPassive`: Describes whether the ability is a passive or standard ability (See [Types of Abilities](https://github.com/digocorbellini/EGaDS-Open-Project/wiki/Ability-System#types-of-abilities)).
- `double SpeedMultiplier`: Multiplier applied to player left-right movement speed, in tiles per second.
- `double JumpHeightAddend`: Number of tiles added to player jump height.
- `double FallSpeedMultiplier`: Multiplier applied to the maximum speed the player falls at, in tiles per second.

# Virtual Methods
- `void Start(PlayerComponents player)`: Called when the player obtains the ability. Once this is called, `Update()` and `FixedUpdate()` will begin to be called.
- `void Update(PlayerComponents player)`: Called every frame when the ability is held by the player.
- `void FixedUpdate(PlayerComponents player)`: Called every fixed frame-rate frame defined by the physics system. Useful for performing operations that are required to be performed at a fixed frequency not dependent on user frame rate.