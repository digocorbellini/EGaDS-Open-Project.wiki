# Introduction

Hey contributor! This page will guide you through creating a movement ability for the game using the [Ability System](/digocorbellini/EGaDS-Open-Project/wiki/Ability-System). Before trying this out on your own, please clone the project onto your computer and open it up in Unity. Once you have gone through this guide, be sure to also check out the [main documentation](/digocorbellini/EGaDS-Open-Project/wiki/Ability-System) for the ability system for more detailed info and a typical workflow!

In this tutorial, we will more specifically be creating an ability that allows the player to rise upwards for a certain amount of time by the press of a button. Whether or not this ability would actually be incorporated into the game is up to you contributors to figure out!

# The Tutorial

## 1. Create your ability script

In Unity's project navigation panel, navigate to the `Assets/Scripts/Abilities/` directory. This is where all custom abilities of the game are stored. Right click, then select **Create** > **C# Script**. Rename the new file to something like `MyAbility`, but in general naming conventions should follow: `<AbilityName>Ability`.

## 2. Set up your ability class

Double click on the file you just created in Unity to open it up in your text editor. You should see something like the following:

```csharp
public class MyAbility : MonoBehaviour
{
    // Start is called before the first frame update
    void Start()
    {
        
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}
```

Now, change `MonoBehaviour` into either `TriggeredAbility` or `PassiveAbility`, depending on which type of ability you will be creating. A triggered ability is one triggered by the press of a key, while a passive ability does not require any input from the player. For more information about the 2 types of abilities, check [here](/digocorbellini/EGaDS-Open-Project/wiki/Ability-System#types-of-abilities). Since our ability for this tutorial, which allows the player to rise upwards, requires player input, we will be creating a **triggered ability**.

Secondly, since abilities are [ScriptableObjects](https://docs.unity3d.com/ScriptReference/ScriptableObject.html), they can be added to the project as an asset file. To allow for this, add `[CreateAssetMenu(menuName = "Abilities/MyAbility")]` above the class declaration. 

And finally, since we do not need the `Start()` and `Update()` methods, you may delete those. Your resulting ability class should look like the following:

```csharp
[CreateAssetMenu(menuName = "Abilities/MyAbility")]
public class MyAbility : TriggeredAbility
{
    
}
```

## 3. Set up useful fields

For our ability, we will be needing the following field variables:

```csharp
[SerializeField]
private float _riseHeight = 8.0f; // in tiles

[SerializeField]
private float _riseSpeed = 5.0f; // in tiles per second

[SerializeField]
private float _cooldownTime = 0.5f; // in seconds

private bool _isRising;
private bool _isInCooldown;
private float _timer;
private float _savedFallSpeedMultiplier;
```

`_riseHeight`, `_riseSpeed`, and `_cooldownTime` are the settings for the ability, which would be able to be adjusted in the inspector panel in Unity (later in this tutorial) due to `[SerializeField]`. `_isRising`, `_isInCooldown`, `_timer`, and `_savedFallSpeedMultiplier` will be used by our script's logic in the next steps.

## 4. Create start logic

With the ability system, a player can remove an ability and add it back later. Due to this, it is recommended to use the `Start()` method, which is run when the player obtains the ability, to reset any fields:

```csharp
// Inside MyAbility class
public override void AbilityStart(PlayerComponents player)
{
	_isRising = false;
	_timer = -1;
}
```

## 5. Detect key presses

In order to detect key presses, we first set up the `AbilityUpdate()` method, which will be run every frame while the player holds the ability. 

Now, we can use the `GetKeyDown()` method provided by the TriggeredAbility class to check if the player just started pressing down the desired key for our ability in the current frame. For more information on the input system for abilities, check [here](/digocorbellini/EGaDS-Open-Project/wiki/Ability-System#input-system). 

Your code should now look like something similar to this:

```csharp
// inside MyAbility class
public override void AbilityUpdate(PlayerComponents player)
{
	if (GetKeyDown())
	{
		// code in here will be run whenever the player starts pressing the key associated with this ability
	}
}
```

## 6. Activate the ability

Earlier, we created the field `_isRising`. Now, set that to true to mark that the ability has been activated.

Other than that, we also want to somehow block the player from activating any other ability while ours is running. To do this, pass `this` (a reference to the ability itself) to the `AcquireFocus()` method of the ability manager (`player.abilityManager`). For more info on focus, check [here](/digocorbellini/EGaDS-Open-Project/wiki/Ability-System#focus).

Finally, since the script responsible for causing the player to fall will interfere with our ability, we can use **modifiers** to change default movement behavior. In this case, we can set `FallSpeedMultiplier` of the ability to `0`. For a list of the different modifiers abilities have access to, check [here](/digocorbellini/EGaDS-Open-Project/wiki/Ability#properties).

Our code should now look like this:

```csharp
// inside AbilityUpdate()
if (GetKeyDown())
{
	// AcquireFocus() returns false if focus failed to be acquired, such as when 
	// another ability is in focus and doesn't want your ability to be activated
	if (player.abilityManager.AcquireFocus(this))
	{
		_isRising = true;

		// modifiers might have been set in the inspector, so you should save it
		// so you know what to set it back to after the ability finishes
		_savedFallSpeedMultiplier = FallSpeedMultiplier;

		FallSpeedMultiplier = 0;
	}
}
```

## 7. Apply effects on player

Making the player rise is pretty simple. We can just use the player's [transform](https://docs.unity3d.com/ScriptReference/Transform.html). Also, the player should not be able to activate the ability while it is rising, so let us check for that too.

```csharp
// inside AbilityUpdate()
// merged the 2 if statements to compact it
if (!_isRising && GetKeyDown() && player.abilityManager.AcquireFocus(this))
{
	// set _isRising and FallSpeedMultiplier
}
if (_isRising)
{
	// move player up (don't forget to scale the speed with deltaTime!)
	player.transform.position += new Vector3(0, _riseSpeed*Time.deltaTime);
}
```

## 8. Deactivate the ability

To finish running an ability, we can use a simple timer system. For our ability, the time until the ability ends can be calculated with `_riseHeight` and `_riseSpeed`:

```csharp
// inside AbilityUpdate()
if (!_isRising && GetKeyDown() && player.abilityManager.AcquireFocus(this))
{
	// set _isRising and FallSpeedMultiplier

	_timer = _riseHeight / _riseSpeed; // start the timer
}
if (_isRising)
{
	// move player up

	_timer -= Time.deltaTime; // progress the timer
	
	if (_timer < 0) // deactivate the ability
	{
		_isRising = false;
		FallSpeedMultiplier = _savedFallSpeedMultiplier;
	}
}
```

## 9. Create a cooldown

Of course, we don't want the player to keep spamming the rise key to continuously go up all the way into the sky! One way we can prevent this is by adding a cooldown system. To do this, we can use the same `_timer` we used for ability deactivation for this:

```csharp
// in AbilityUpdate()
if (!_isInCooldown && !_isRising && GetKeyDown() && player.abilityManager.AcquireFocus(this))
{
	// set _isRising and FallSpeedMultiplier and start timer
}
if (_isRising)
{
	// move player up and progress timer
	
	if (_timer < 0) // deactivate the ability
	{
		// reset _isRising and FallSpeedMultiplier

		_isInCooldown = true;
		_timer = _cooldownTime
	}
}
if (_isInCooldown)
{
	_timer -= Time.deltaTime;
	if (_timer < 0)
	{
		_isInCooldown = false;
	}
}
```