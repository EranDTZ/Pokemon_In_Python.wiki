

# GameGUI

upon initialization of the game, we load the gameGUI with a screen object. The screen, its properties and it's size are set in the main file of the game before the main while loop of the game.

We used a scale function to scale the location of the pokemons, agents, and nodes to the screen size. 
We also used this function to make our GUI window resizable. 

The rest of the methods are simple function for drawing the graph, agents, pokemons and background. 
These 3 main drawing methods are being called each iteration of the main while loop of the game.

When drawing a pokemon we use it's value to show a different picture of different pokemon. 
The higher the value of the pokemon, the more evolved the pokemon is. 

**We also used small location adjustments and rotation, to differ between pokemons with positive or negative types**
![Untitled](https://user-images.githubusercontent.com/90526270/148655580-3fb4a4a6-3a47-4aa5-88e8-b769f214cdc0.png)

We also drew the node IDs for debugging purposes. 

an example of case #1 running for 10 seconds
https://user-images.githubusercontent.com/90526270/148676768-e2cd3ede-52e8-4132-8474-31ac5b3d56b0.mp4

 



