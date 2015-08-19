# Event Handler
Quick notes before nice formatting:
* PyGame's event system is useful, but only as an "event pump".
* We need an Event Handler on top of PyGame's "pump" to support different parts of the game subscribing to events.
* PyGame supports up to 8 custom events (events with IDs pygame.USEREVENT <= x < pygame.NUMEVENTS, or 24 <= x < 32).
* Though event quantity is limited, we can embed a dict filled with custom data into [Event objects](https://www.pygame.org/docs/ref/event.html#comment_pygame_event_Event) before pushing them to the queue.  This lets us make a few generic events with the specifics in the dict.
* PyGame can [emit events at set intervals](https://www.pygame.org/docs/ref/time.html#pygame.time.set_timer), but it only works off an event ID instead of an Event object.  This means we can't include custom data with auto-repeating events, so it's only good for general ticks.