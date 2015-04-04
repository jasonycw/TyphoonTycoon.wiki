# brief introduction to individual classes
## Main
`Main` is the entry point. It:
1. loads dependencies and 
2. polyfills `requestAnimationFrame`. 
3. it creates a `Game` object and tell it to start on document ready. 

##Game
`Game` has the top-level game logics. It 
1. initiates all lifecycle-related function calls. the lifecycle is explained [here](there)
2. creates and maintains `Stage`, `UI`, and perhaps others.