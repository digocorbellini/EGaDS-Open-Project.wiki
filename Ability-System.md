# What is the system?
In the game, the player should be able to pick up and drop abilities and when multiple abilities are picked up at once, their effects on the player should occur at the same time. The Ability System is the game system which allows for this to happen. This system provides a standard for ability implementations and allows programmers to interface with a general ability manager through defined methods to add and remove abilities, to assign keys to abilities, and to determine the number of abilities that can be equipped at one time.

## Files
This system is made up of the following files:
* Ability.cs - A script which defines the ability scriptable object.
* AbilityManager.cs - A script which defines the ability manager component.
* PlayerComponent.cs - A script which defines a C# class which holds all of the player's components.
* PlayerMovement.cs - A script which implements the player's default movement.

## Declarations
Below is a list of all of the classes present in the system. The methods within each class should be properly commented, so for more information on their use, check the files shown above. 
* Ability - a scriptable object class which all abilities should extend.
* PlayerComponents - a regular C# class which serves as a data container for all of the player's components. It is passed to all of the Ability functions by the ability manager so that abilities may have access to all of the player's components.
* AbilityManager - a MonoBehaviour class which implements the an ability manager. This component will lie on the player gameObject.
* PlayerMovement - a MonoBehaviour class which implements the basic player movement (walking, jumping, and wall jumping).

# How to use the system
## Typical Workflow

## Example code
