# gameAlgo

This file is working directly with the main file of the game. 
Before the game begins, the main file will initiate the game Algo.
Upon initialization, all the self values of game Algo are set to zero (-or empty set). And right before the main while loop of the game, it is being updated the the lists of Pokémons, agents and more.. 

During run time of the game, game algo is being used to update the lists of Pokémons and agents, as well as allocating the agents to pokémons. 
gameAlgo is also responsible for refreshing the server (client.move) the correct amount of times per second. 

### highlighted methods in gamealgo 
#### Center agents
This method works only on initialization of the game, it calculates for each agents the most optimized node to spawn at. 
![image](https://user-images.githubusercontent.com/90526270/148654557-cf324006-ce26-4799-99d9-2aea8eba5086.png)

#### Allocate agents
This method calculate for each agent, which Pokémon it should head to. It also sends the command to the server.
The strategy for the allocating algorithm is rather simple, we use a greedy algorithm to decide which pokemon an agent should take.
We first assign pokemons to the fastest agents currently in the game. This greedy method has brought us good grades without a lot of calculations. 

The way we command the agent, is calculating the shortest path from it's location to the pokemon's. Then, we take the next node in the path's list and command the agent (using client.next_edge) to go to the next node. 

#### Load pokemons and load agents
These two methods are being called each iteration of the main loop of the game. 
For each pokemon, loadpoke assign it a source node and destination node. This way, the rest of the methods in gamealgo can know where to send the agents in order to collect the pokemon.  In the following screenshot you can see the calculations needed to find the correct edge for each pokemon. 

![image](https://user-images.githubusercontent.com/90526270/148654769-3da5a9ac-ba49-4a70-990b-c05096431570.png)

#### move
This method is responsible for refreshing the server. 
When no agent is heading currently to a pokemon, the server is being refreshed once every few milliseconds. 
If there is an agent that is currently on an edge heading to a pokemon, we change the strategy for refreshing the server:
We use advanced calculations for predicting the location of the agent, we first found the average amount of distance went for each tick of "tte". Then, we used this number to predict the location of the agent, using his last known location and the amount of "tte" changed since his last known location. 
![image](https://user-images.githubusercontent.com/90526270/148655101-b747fd4e-e500-4e97-81d5-1f7944fb8a19.png)

