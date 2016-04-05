#Beta Report
Jon Pridgeon, Jacob Brazeal, Zach Palmer

##Summary

Local gameplay is essentially complete. To play against a particular map, click one of the test case buttons. (Don't try to load more than one test case per window, please.)

Some options:
* Choose difficulty levels
* Adjust volume of sounds [this is incomplete]

As you acquire squares on your journey to the castle, you will accumulate resources fro the squares you own (updated every second.) You will need a variety of resources to continue building your road; click on a square you own to build a road on it. You may be offered trades by the game if you have an excess of one resource. (The Cheater window lets you start with arbitrary resources.)

Various random disasters/bonuses occur throughout the game. 

The objective is to reach the castle square. When this is accomplished, the timer will stop, and the game is finished. Your score is the time it took to get there. [High score functionality incomplete]

We implemented a full slate of sounds (some quite amusing, in our opinion.)

Note that you can save and load local games as well.

## Server Communication
**Clone the RoadService Repo at https://github.com/bjuppl/roadserver**

We have a separate application to manage multiplayer games (up to 4 players.)

Instructions:
* Start the RoadService application. 
* Fire up a RoadRace instance. Click the launch game button to request a game, and fill out the form. 
* Start up to 3 more instances of RoadRace and hit "Join Game." Make sure to put in the same Name and Password you did when you used the launch game dialouge. 

The Server will then send the file to your instances, which will configure them.

While almost all the infrastructure for a multiplayer game is in place, **some of the wiring is incomplete** so, while you will see your opponent, you cannot see his moves. (We are VERY close to completing this implementation.) 

For debugging purposes, a text window in RoadRace logs communication from the server.

The server (theoretically) supports multiple games at once, but we disabled this option for debugging purposes.

## Coming up

We expect to finish multi-player integration over the next week, finish high score functionality, improve the UI, provide some nicer test-cases, and possibly implement dragons.

## Total Hours: 

J. Pridgeon 45 hours 

Z. Palmer 23 hours 

J. Brazeal 34 hours