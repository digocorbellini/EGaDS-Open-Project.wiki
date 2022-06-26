# Description

`AbilityManager` is a component attached to the player. The class holds and manages the abilities the player has.

# Constants
- `KeyCode[] TRIGGERED_ABILITY_KEY_CODES`: Defines the hotkey for each triggered ability slot
- `KeyCode[] PASSIVE_ABILITY_KEY_CODES`: Defines the hotkey for each passive ability slot

# Methods
| &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Signature &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | Description |
| --------- | ----------- |
| `bool AcquireFocus(Ability ability)`:   | Acquire the focus on the passed in ability. When this is set, calls to `AbilityUpdate()` and `AbilityFixedUpdate()` of all other abilities will be blocked. See [Focus](/digocorbellini/EGaDS-Open-Project/wiki/Ability-System#focus) for more info. |
| `bool UnacquireFocus(Ability ability)`:   | Unacquire the focus on the passed in ability. `AbilityUpdate()` and `AbilityFixedUpdate()` methods of other abilities will begin to be called again. See [Focus](/digocorbellini/EGaDS-Open-Project/wiki/Ability-System#focus) for more info. |
| `bool AddAbility(Ability ability, int slotIndex)`:   | Adds `ability` at `slotIndex`. The type of `ability` will be used to infer which list it will be added to. Returns `false` if unable to add the ability. |
| `TriggeredAbility RemoveTriggeredAbility(int slotIndex)`: | Removes and returns the ability at `slotIndex` of the triggered ability list.  |
| `PassiveAbility RemovePassiveAbility(int slotIndex)`: | Removes and returns the ability at `slotIndex` of the triggered ability list. |
| `List<TriggeredAbility> SetTriggeredAbilityCount(int count)`: | Sets the number of triggered ability slots and returns any abilities removed. |
| `List<PassiveAbility> SetPassiveAbilityCount(int count)`: | Sets the number of passive ability slots and returns any abilities removed. |
| `float GetSpeedMultiplier()`: | Returns the total multiplier applied to left-right movement speed in tiles per second. |
| `float GetFallSpeedMultiplier()`: | Returns the total multiplier applied to maximum fall speed in tiles per second. |
| `float GetJumpHeightAddend()`: | Returns the total number of tiles added to jump height. |
| `int GetAirJumpAddend()`: | Returns the total number of air jumps. |