### Table of Contents
* [What is the system?](#what-is-the-system-)
* [How to use the system](#how-to-use-the-system)
* [Typical Workflow](#typical-workflow)

# What is the system?
In the game, players can pick up and drop abilities. When a player holds multiple abilities, their effects on the player occur at the same time. The Ability System is the game system which allows for this to happen. This system provides a standard for ability implementations and allows programmers to interface with a general ability manager through defined methods to add and remove abilities, assign keys to abilities, and determine the number of abilities that can be equipped at one time.

## Files <!--TODO: add link to directory and files on github-->
This system is made up of the following files found in `Assets/Scripts/AbilitySystem/`: 
* `Ability.cs` - Defines the ability scriptable object. 
* `AbilityManager.cs` - Defines the ability manager component added to the player game object.
* `PlayerComponents.cs` - Defines a C# struct which holds all of the player's components.
* `PlayerMovement.cs` - Implements the player's default movement.

## Declarations
Below is a list of all of the classes present in the system. The methods within each class should be properly commented, so for more information on their use, check the files shown above. 
* [**Ability**](https://github.com/digocorbellini/EGaDS-Open-Project/wiki/Ability) - an abstract class which all abilities should extend.
* **PlayerComponents** - a regular C# struct which serves as a data container for all of the player's components. It is passed to all of the Ability functions by the ability manager so that abilities may have access to all of the player's components.
* **AbilityManager** - a MonoBehaviour class which implements the ability manager. Attached to the player gameObject.
* **PlayerMovement** - a MonoBehaviour class which implements the basic player movement (walking, jumping, and wall jumping). Attached to the player gameObject.

# How to use the system

## Types of abilities 
<!--
james: I think it makes more sense(at least to the player) for something like double jump to be part of the standard abilities.
We could have triggered abilities (any ability triggered by pressing a key) and passive abilities (always active abilities).
Double jump would still get a key, its just that key will only be used for picking up/dropping the ability. (just like how regular passive abilities need a key to pick up/drop it).
-->
There are two main types of abilities that are supported: **passive abilities** and **standard abilities.**
* **Standard abilities** are abilities which must be activated using the press of a key and the key used does not matter.
* **Passive abilities** are abilities which either are always active or abilities which require some sort of custom input (like space for jump) to function. There can only be one active passive ability at a time. 

Abilities have an "Is Passive" flag in the inspector which will be used by the ability manager to differentiate between ability types. When you implement your ability make sure to set this flag accordingly:

[[https://github.com/digocorbellini/EGaDS-Open-Project/blob/main/Docs/AbilitySystem/IsPassive.png|width=400px]]

## Input system
Since players can have multiple active abilities at once, the issue of selecting inputs comes into play. To solve this issue, the ability system has a set of **Hotkeys** which are just pre-determined keycodes that can be assigned to picked up abilities. A standard ability assigned to a hotkey will only be activated if that hotkey is pressed. Passive abilities are also assigned to hotkeys, however, they must not use the Hotkey to activate.
<!--Should we create a new PassiveAbility abstract class that auto sets isPassive to true and hides the GetKey() methods from its children? We could also have a TriggeredAbility class that hides the modifiers, and both classes derive from Ability--> 

As a programmer implementing an ability, you do not have to care about what Hotkey is assigned to your ability since that will be handled by the ability manager. In order to listen for input from the key, we have implemented some methods which you may use: `GetKeyDown()`, `GetKeyUp()`, and `GetKey()`. These methods take no parameters and return true if the specific key event has occurred for the assigned hotkey and false otherwise. Use it as you would with the typical [`GetKeyDown()`](https://docs.unity3d.com/ScriptReference/Input.GetKeyDown.html), [`GetKeyUp()`](https://docs.unity3d.com/ScriptReference/Input.GetKeyUp.html), and [`GetKey()`](https://docs.unity3d.com/ScriptReference/Input.GetKey.html) functions of Unity's [Input](https://docs.unity3d.com/ScriptReference/Input.html) class, except no Keycode must be passed in.

Example: 
```csharp
if (GetKeyDown())
{
    rigidbody2d.velocity = new Vector2(rigidbody2d.velocity.x, speed);
}
```

## Focus
TODO: explain what focus is
When many abilities can be active at once, there is always the risk of overlap during the activation of abilities. For example: during a dash, a double jump should not be able to occur until after the dash is complete. In order to solve this issue, the `AbilityManager` has a `Focus` attribute which allows abilities to grab the manager's "Focus." While in focus, that ability will be the only ability which will be active. That ability must then unacquire the manager's focus once it no longer requires focus. 

TODO: implement focus and discuss how to interface with it here

# Typical Workflow
**1) Create an ability script**

Create a new class named after your ability and extend the `Ability` class. This is the class in which you will be placing your ability implementation. The `Ability` class also extends `ScriptableObject.` This is because all abilities will be scriptable objects, so make sure that you also add in the `[CreateAssetMenu(menuName = "Abilities/NAME_OF_YOUR_ABILITY")]` attribute above your class declaration so that instances of your ability can be made in the unity editor.

Example:
```csharp
[CreateAssetMenu(menuName = "Abilities/NAME_OF_YOUR_ABILITY")]
public class ABILITY_NAME_HERE : Ability { }
```

**2) Override desired methods**

In the ability abstract class, we have provided multiple virtual methods for you to override depending on what functionality you might require. 

`AbilityStart()`, `AbilityUpdate()`, and `AbilityFixedUpdate()` are meant to be treated like their MonoBehaviour equivalent `Start()`, `Update()`, and `FixedUpdate()` methods. The goal is for you to program as if you were just creating a regular unity component using a MonoBehaviour script. This means you are also free to declare any new public or private variables you see fit. An essential difference is that the three ability functions mentioned all take in a `PlayerComponents` object. This object is meant to give you references to all of the components found on the player without having a reference to the player game object and without the need to call `GetComponent()`.

Abilities also have a `Get<name of default movement constant>Multiplier()` methods which can be overridden if you wish to change any of the default movement constants. For example, a method such as `GetSpeedMultiplier()` would multiply the default movement constant by the returned multiplier. 

**3) Get player input**

As mentioned in the section of this wiki page about input, you as the programmer do not have to worry about what keys are used to activate a **standard ability**. In order to listen for the press of an assigned hotkey, each ability has a method called `Get<key event type>()` which can be used to listen for events relating to the assigned hotkey.

However, if you are implementing a **passive ability**, you are allowed to listen for any input you want. You must also set the ability's `IsPassive` flag to true.

**4) (OPTIONAL) Aquire focus**

TODO: implement focus

**5) Create ability instance**

TODO: Talk about how a scriptable object instance must be made as an asset for the ability to exist.

**6) Add ability to ability manager**

TODO: talk about how an ability pick up system is required to standardize the picking up of abilities but for testing, just call add ability to add the ability to the player.

## Example code
TODO: show example ability implementation

