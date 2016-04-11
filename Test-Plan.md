# Script 1 [Single Player]: 
* Launch the game and select hard difficulty
* Generate a random map using the "Random" button
* Try "possessing" a square that you are not adjacent to (verify a warning message box appears)
* Click on the two adjacent squares to your own (verify that you have acquired them and the sound appears)
* Attempt to build a structure on a square you should not have enough resources to build (verify it does not let you)
* As you gain resources progress across map by building structures (verify that the construction sound is working)
* Random events should occur throughout (verify that the message and effects reinforce the event)
* Acquire the win square (verify that the win message appears and the score is the time multiplied by 130)

# Script 2 [Multiplayer]
* Open two instances of RoadRace and one instance of the server.
* Go to one of the RoadRace windows and click Launch Game.
* Make up a game name and password, enter 2 for the number of players, type your display name, and select the first option from the level list. Click "Launch".
* Go to the other RoadRace instance, click Join Game, and enter the same username and password you did before, with your name. Click "Join Game".
* On the second instance, double-click on your green starting square to add a structure and click one of the squares next to it.
* Switch to the first instance to verify the results, and double-click on the red starting square and click a square next to it.


BUGS
The bugs are mostly in the multiplayer mode:
* More than two players will cause the server to crash
* Winning the game as a player will cause the other player to crash.
* Random events aren't sent over the network.