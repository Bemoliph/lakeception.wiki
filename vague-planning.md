## Where do we go from here?
Now that the original Lakeception prototype is complete, it's time to make it into an actual game.  This means following a few big steps, particularly:

1. Design an [initial concept](#conceptual-design) to find our new direction.
1. Plan the [corresponding architecture](#architectural-design), reusing prototype code only where it fits.
1. [Implement](#initial-implementation) the new design and release an initial playable version.

## Conceptual Design
Herein are the designs for the Real Game.  They should be complete but concise!  Make sure to ask and clarify if something seems stupid or vague.

* A thing.
* Another thing.

## Architectural Design
The original Lakeception code is pretty smelly, so we should design a new architecture based on the new direction, THEN borrow and refactor any prototype code that fits.  For this, we should probably:

1. Draw basic **[system diagrams](https://en.wikipedia.org/wiki/System_context_diagram)**.  These are the high level "back of the envelope" kind, nothing excessive like UML.
1. **Commit stubs** of classes, functions, and interfaces we agree on for easy starting points.

### Things to consider
In general:

* **Automated Testing** for the basic parts.  It's hard to auto-test the "actual" game, but we can test some of the math.
* **Automated Deployment** for playable versions of the game.  If even we have a hard time getting the game, RIP players.
* **Committing Stubs** for classes and functions as part of the planning.
* **Issue Tracking** for features AND bugs.  This will essentially become our task list (via milestones, below).

Game specific:

* An **[[event system|Event-Handler]]** will help with decoupling and generally provide better internal messaging.

## Implementation
With a bunch of ideas and the basic architecture down, it's time to get it done!

1. Extract tasks to the **issue tracker**, whether features, bug fixes, or refactorings.
1. Build a **milestone** with a particular feature list that forms a solid release and crunch through it!
1. Occasionally hold a **code ~~review~~ spa** to make sure we're awesome, probably shortly before releasing.
1. Release said awesome!