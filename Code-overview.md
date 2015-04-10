# brief introduction to individual classes
## Main
`Main` is the entry point. It:

1. loads dependencies and 
2. polyfills `requestAnimationFrame`. 
3. it creates a `Game` object and tell it to start on document ready. 

##Game
`Game` has the top-level game logics. It 

1. initiates all lifecycle-related function calls. the lifecycle is explained [here](https://github.com/jasonycw/TyphoonTycoon/wiki/Lifecycle)
2. creates and maintains `Stage`, `UI`, and perhaps others.

####Game.loop()
It is the game's main loop component. it calls requestAnimationFrame() to loop itself every screen redraw. It recalculates `dt` for timing, and calls the important `Game.tick()` and `Stage.render()` to drive the game lifecycle

####Game.tick()
It is the main game logic loop. it

1. calls `Game.updateEntities()` every tick to update all related game objects, and 
2. spawns a new enemy if needed.

####Game.addPower(), Game.reducePower() and Game.getAvailablePower()
Manages the power for structures, should actually be abstracted into its own object. `addPower()` is called when a structure (generator or consumer) is spawn, and  `reducePower()` when they are destroyed.