# Vague Planning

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
The original Lakeception code is pretty smelly, so we should design a new architecture based on the new direction, then borrow and refactor any prototype code that fits.  Some general things we should consider this time:

* **Automated Testing** for the basic parts.  It's hard to auto-test the "actual" game, but we can test some of the math.
* **Automated Deployment** for playable versions of the game.  If even we have a hard time getting the game, RIP players.
* **Committing Stubs** for classes and functions as part of the planning.
* **Issue Tracking** for features AND bugs.  This will essentially become our task list (via milestones, below).

And for things specific to games:

* An **[[event system|Event-Handler]]** will probably help decouple things like the UI from the world.  PyGame [has one](https://www.pygame.org/docs/ref/event.html), including [event scheduling](https://www.pygame.org/docs/ref/time.html).

## Initial Implementation
With a bunch of ideas and the basic architecture down, it's time to pick out what's essential to a first release and get it done!  Things that will help here:

* **Milestones** with particular feature lists, as built from issue tracker tickets.  GitHub already supports this, so we just have to decide what goes where and label it.
* **Code ~~Reviews~~ Spas** to clean our code and learn cool tricks.  We should schedule a regular interval where everyone can sit together and talk about it.