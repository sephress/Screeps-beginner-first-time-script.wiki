So far as of 1.1 here is my understanding of how the main page works.

1. any kind of prototype you want to use at any level of the code needs to be referenced either directly in the main or the containing prototype page needs to be referenced in the Main. 

2. As of 1.1 the only 'requires' or imports to compare JS to other languages are 'prototype.creep' 'prototype.tower' 'prototype.spawn'
   a. prototype.creep- is where all my references to creep behavior live as well as the function to pull all the roles of the creeps into the game this is 
      where the program looks for the roles I have coded and applies them to creeps in the game as I have created it. I will break down this prototype page 
      in a later entry but for now just know this is where all the code for what a creep is and what it does lives and we call this into existence by 
      telling the game to search all the creeps in the Game.creeps and for each creep runRole as defined by prototype.creep

   b. prototype.tower - is where I have defined the behavior of all the towers in the game that I own. I wanted its own prototype page even though as far 
      as I can tell towers are super simple structures this prototype my evolve into a prototype.structure page at some point but for now this is where 
      this is

   c. prototype.spawn - is as you can immagine the way in which the game 'spawnCreepsIfNecessary' I have several very large functions in this file I use 
      it currently to house all the functions to not only decide to spawn a creep but what creep to spawn and how to generate that type of creep. I dont 
      have vary many body types as of yet but I plan to diversify and simplify the type of creep spawning that prototype.spawn generates I am sure that 
      as I code my opinion on the types of creeps I currently spawn will change. 

Again thanks for reading and I hope that this helps someone in some way.