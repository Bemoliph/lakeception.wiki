## Where do we go from here?
Now that the original Lakeception prototype is complete, it's time to make it into an actual game.  This means following a few big steps, particularly:

1. Design an [initial concept](#conceptual-design) to find our new direction.
1. Plan the [corresponding architecture](#architectural-design), reusing prototype code only where it fits.
1. [Implement](#initial-implementation) the new design and release an initial playable version.

## Conceptual Design
Herein are the designs for the Real Game.  They should be complete but concise!  Make sure to ask and clarify if something seems stupid or vague.

Lakeception should be ~~WATERWORLD 2016~~ a simple simulation of an ocean-dominated world with the player dropped in as "just another boat".  Make the NPCs and PC functional peers with the same abilities used in the same ways.

### Ports
Ports offer various types of missions on a posting board, including:

* Courier contracts (ohgodwhy)
* Local defense or outright raids
* No-obligation rumors of strange sightings, treasure, and other points of interest

PCs and NPCs take their missions from the same board, so someone might steal your chance or you could rob their cargo knowing what's up!

### Reputation
A simple sliding-scale reputation system (hidden under the hood!) helps influence how characters are received by each other or by ports.  Reputations are stored per entity, so each one has its own view of the world.  There are direct and indirect relationships like:

* Character -> Character: How one character directly feels about the second character.
* Associate -> Character: How one character's "trusted associates" (another entity this one holds in high regard, like a home port) view the second character.

For example, Bob and Ted might get along if they're already friends.  But say Bob knows nothing about Ted except rumors of how he was the mighty Cookie Pirate in Bob's home town, then there's trouble!

Reputation fluctuates based on actions taken, such as completing missions, sinking boats associated with a particular port, etc.  This means factions are implicitly formed by entities who help each other out.

It (maybe!) also spreads with diminishing returns between trusted associates in the form of rumors, so actions can have local consequences.  Since reputation spreads by "direct contact" such as a boat coming to port, information propagation takes time.  It also means witnesses can be silenced or ports starved for information (among other resources) via blockade.

**WARNING:** Be careful of infinitely spreading reputation levels and feedback loops.  There needs to be some preventative measure to stop the reputation system from cancelling itself out or playing [Extreme Telephone](https://en.wikipedia.org/wiki/Telephone_(game)) with itself.

### NPC AI
NPCs generally have the same limitations and capabilities as the player, with various archetypes that define their behavior to showcase a particular aspect of the game and make the world seem alive.  These archetypes combine with the NPCs' reputation levels to produce goals that make sense in context of their places in the world.

Some examples of things NPCs could be doing:

* Running trade routes between ports.
* Defending their home port or escorting key ships.
* Pirating traders and other vulnerable vessels.
* Generally exploring.
* Investigating trouble, like finding out what happened to a lost ship or why their best-friend-port no longer sends ships because you killed them all, you bastard.

### World Generation
World generation through biome definitions offers varying environments.  The process should probably be in steps, maybe:

1. Basic terrain generation.
1. Seed points of interest.
1. Add ports and other towns.
1. Fill in NPCs.

### Developer Tools
In-engine developer tools would seriously speed up content creation and bug fixing.  Some useful ideas:
* **Seed changer** for consistent results when debugging or mapping.  Maybe have a default "dev seed" so we don't constantly set it manually when it's not necessary.
* **Biome editor** for configuring biomes and their tiles.  It should allow real time changes, if only by refresh button.
* **Entity editor** for entity definition and inspection.  Should work on the player, NPCs, and ports.

Some debug viewing modes might also be good:
* A **Map** with free scroll and zoom.  Useful for checking biome definitions.
* **Pathfinding visualizer** to show where things are trying to go.

### Random Stuff

* **Auto-moving along a vector**.  The travel vector can be displayed on screen and selected with the mouse (while holding a key?) for ease of use.
* **Smooth movement animations**, like Pokemon.  Just because it's tiled doesn't mean it has to skip.  Goes well with vector movement.
* **Saving and reloading** the game.  Saving the world is just a seed away, but entity states need to be handled more carefully.
* The ability to **pause and resume** the game.

## Architectural Design
The original Lakeception code is pretty smelly, so we should design a new architecture based on the new direction, THEN borrow and refactor any prototype code that fits.  For this, we should probably:

1. Draw **[system diagrams](https://en.wikipedia.org/wiki/System_context_diagram)**.  These are the high level "back of the envelope" kind, nothing excessive like UML.
1. **Commit stubs** of required classes and functions for easy starting points.

### Technical Considerations
* **Automated Testing** for the basic parts.  It's hard to auto-test the "actual" game, but we can test some of the math.
* **Automated Deployment** for playable versions of the game.  If even we have a hard time getting the game, RIP players.
* An **[[event system|Event-Handler]]** will help with decoupling and generally provide better internal messaging.
* Use **mouse input** for selection.  It's way better than freezing the player's movement and scrolling with the keyboard.  We're not a terminal game anymore.

## Implementation
With a bunch of ideas and the basic architecture down, it's time to get it done!

1. Extract tasks to the **issue tracker**, whether features, bug fixes, or refactorings.
1. Build a **milestone** with a particular feature list that forms a solid release and crunch through it!
1. Occasionally hold a **code ~~review~~ spa** to make sure we're awesome, probably shortly before releasing.
1. Release said awesome!