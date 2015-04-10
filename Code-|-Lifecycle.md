1. main.js is the program entry point
    1. `Game.init()`
        1. show welcome screen
    2. (User hit start button) `Game.start()`
        1. `Game.reset()`
        2. `setInterval()` calls `Game.updateHSI()`
    3. `requestAnimationFrame()` calls `Game.loop()`
        1. `Game.tick(dt)`
            1. `Game.updateEntities()` calls all `Unit.tick()`
            2. Spawn enemies if needed
        2. `Stage.render()`
            1. calls all `Unit.render()`
