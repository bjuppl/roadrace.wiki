#Beta Report
Jon Pridgeon, Jacob Brazeal, Zach Palmer

##Summary

The game can be loaded by clicking one of two buttons to load the official test cases, or by inputing a path name into the text box in the top left corner. Do not attempt to load more than one game per instance. You can select the difficulty by using one of the radio buttons in the bottom left corner. You will start off with one square marked with a red border in the top left corner. You can claim several adjacent, or touching, squares by clicking on them, which will turn their black borders red to signify your ownership. This will also begin adding resources to your counters, which you can use to build various additions, depending on the type of square. You build these additions by clicking owned squares. The Help Screen will list the various costs. 

Various random disasters/bonuses occur throughout the game. In addition, you may be offered trades if you have an excess of certain resources. This will help you save up the full purchase price of additions. (The Cheater window lets you start with arbitrary resources.)

The objective is to reach the castle square. When this is accomplished, the resource timer will stop, and the game is finished. 

We implemented a full slate of sounds (some quite amusing, in our opinion.)

Note that you can save and load local games as well.

## Server Communication
**Clone the RoadService Repo at https://github.com/bjuppl/roadserver**

Start the RoadService application. After starting an instance of Road Server, use the launch game button to request a game, and fill out the form. Then, use a second instance of RoadRace and hit "Join Game." Make sure to put in the same Name and Password you did when you used the launch game dialouge. The Server will then send the file to your instances, which will configure them.
Currently, the infrastructure is in place for a multiplayer game (the clients can reduce events to signals, the server can handle the data), but **a bit of the wiring is incomplete** so, while you will see your opponent, you cannot see his moves.(We are VERY close to completing this implementation.) For debugging purposes, a text window logs communication from the server.

The server (theoretically) supports multiple games at once, but we disabled this option for debugging purposes.

## Coming up

We expect to finish multi-player integration over the next week, improve the UI, provide some nicer test-cases, and possibly implement dragons.

## Total Hours: 

J. Pridgeon ? hours 

Z. Palmer ? hours 

J. Brazeal 33.5 hours