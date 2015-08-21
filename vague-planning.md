## Where do we go from here?
Now that the original Lakeception prototype is complete, it's time to make it into an actual game.  This means following a few big steps, particularly:

1. Design an [initial concept](#conceptual-design) to find our new direction.
1. Plan the [corresponding architecture](#architectural-design), reusing prototype code only where it fits.
1. [Implement](#initial-implementation) the new design and release an initial playable version.

## Conceptual Design
Herein are the designs for the Real Game.  They should be complete but concise!  Make sure to ask and clarify if something seems stupid or vague.

* Lakeception should be a simple simulation of an ocean-dominated world with the player dropped in as "just another boat".  Make the NPCs and PC functional peers with the same abilities used in the same ways.
* Ports offer various types of missions on a posting board, including courier contracts (ohgodwhy), local defense or outright raids, and even no-obligation rumors of strange sightings or treasure.
 * PCs and NPCs take their missions from the same board, so someone might steal your chance or you could rob their cargo knowing what's up!
* A simple reputation system (hidden!) under the hood helps influence how characters are received by each other or by ports.
 * A character's direct and indirect reputations influence how an external entity reacts.  For example, A and B might know about each other directly and run off that.  But say A knows nothing of B except rumors of B's evil from A's home town, then there's trouble!
 * Reputation fluctuates based on actions taken, such as completing missions, killing boats associated with a particular port, etc.
 * This implies various factions and (re)building relationships with the different groups.  NPCs are seeded with starter reputations to associate them with different ports and make the world seem like it's been going a while.
 * (Maybe!) reputation changes spread to others through direct contact, like a ship coming home with news of pirates sinking someone "good", or two towns with trade agreements passing info via regular shipments.  This means news of a character's deeds will spread locally, ships belonging to a port need to come home instead of magically knowing, and you should leave no witnesses!
 * Be careful of infinitely spreading reputation levels and feedback loops.  There needs to be some diminishing returns mechanism or similar preventative measures to stop the reputation system from cancelling itself out or playing [Extreme Telephone](https://en.wikipedia.org/wiki/Telephone_(game)) with itself.
* NPCs have a few archetypal AI behaviors like "aggressive", "timid", or "scavenger" that set their goals/define their actions and combine with reputations to choose valid targets.

## Architectural Design
The original Lakeception code is pretty smelly, so we should design a new architecture based on the new direction, THEN borrow and refactor any prototype code that fits.  For this, we should probably:

1. Draw **[system diagrams](https://en.wikipedia.org/wiki/System_context_diagram)**.  These are the high level "back of the envelope" kind, nothing excessive like UML.
1. **Commit stubs** of required classes and functions for easy starting points.

### Things to consider
In general:

* **Automated Testing** for the basic parts.  It's hard to auto-test the "actual" game, but we can test some of the math.
* **Automated Deployment** for playable versions of the game.  If even we have a hard time getting the game, RIP players.

Game specific:

* An **[[event system|Event-Handler]]** will help with decoupling and generally provide better internal messaging.
* Use **mouse input** for selection.  It's way better than freezing the player's movement and scrolling with the keyboard.  We're not a terminal game anymore.

## Implementation
With a bunch of ideas and the basic architecture down, it's time to get it done!

1. Extract tasks to the **issue tracker**, whether features, bug fixes, or refactorings.
1. Build a **milestone** with a particular feature list that forms a solid release and crunch through it!
1. Occasionally hold a **code ~~review~~ spa** to make sure we're awesome, probably shortly before releasing.
1. Release said awesome!