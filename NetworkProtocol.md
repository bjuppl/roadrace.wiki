# Player-to-server communication

## Start game
To coordinate multi-player games, one player starts by configuring a game with a request in the following format (options need not fall in the precise order listed here):
> new_game

> alias [game_name]

> password [password]

> players [x]

> name [player_name]

> level [level]

Where [game_name] is an arbitrary identifier, [password] is a code to keep games private (ma be overridden), [x] is a number from 2 to 4, and [player_name] might be Job, or JonP, etc. [level] is an optional number between 1 and 5. If not specified, the server will auto-generate a level. **Identifiers may not contain spaces or commas.**

If the [password] field is blank, access to a game is open with knowledge of [game_name].

To join a game, simply request
>join [game_name]

>name [player_name]

>password [password]

Where the third line is optional if there is no password. 

Details of the server response are described under the corresponding heading below.

## In-game
A player's computer may not edit the game file directly. Instead, it can announce a player's intentions (a "request") to the server, which handles the request as appropriate. The server then pushes out updates to the game state to all computers, including the source of the request. Players can send multiple request at once to a server - one per line. 

Request format:

* First line contains game ID and player name. E.g., 
>game a005f35ec2565de player JacobB

* To get the current game file: *get gamefile*. This is only necessary when establishing or reestablishing connectivity with the server or starting a new round.
> get gamefile

* To build an addition on a square: *get [square_x,square_y] [addition_type]*. For example, 
>get 3,3 Br
 * The server will verify that the user has adequate resources to make the purchase and that the user owns the square in question.

* To extend the road through a given square, *own [square_x,square_y]*
>own 6,9
 * The server will verify that the user has a path through the given square.
* To change the type of a square for random events
> change 3,3

* To obtain a dragon: *get dragon*
>get dragon
 * The server will deduct the appropriate cost

* To unleash a dragon: *kill people*
>kill people

## End Game

* To indicate a win:

>win

# Server-to-player communication

## Start game
The game cannot begin until the number of users specified have joined. When a user starts a new game (as specified above), the server responds, if successful,
> game_init [game_id]

where [game_id] is the unique identifying number used for the game.

and
> game_no_init

on failure (e.g., because of a syntax error.) The server may also respond
> alias_fail

if the provided alias is already an open game.

When a player tries to join a game, the server checks the alias provided against the list of open games. If no open games match the alias, the server responds
> alias_fail

If the password does not match, the server responds,
> password_fail

If the name supplied is already used in the game, the server responds
> name_fail

Otherwise, the server responds
> game_joined [game_id]

When a player joins, the server also pushes out a list of all players currently joined, given by
> player_list [name1] [name2] ...

When all players have joined, the server proceeds to in-game mode by pushing out
> start_game

## In-game
The server is the definitive source of all action in a game. No GUI actions are undertaken until ordered by the server. The server responds to user-invoked events, and also pushes out its own events at intervals. 

* The first line contains "game_data + game ID". 
* Subsequent lines are preceded by the name of the player to whom they relate. For this document, the player *JonP* is assumed.
* Errors are given by *bad_request*. (Informative, yes?)
* To report scores: *scores [player1_id,score] [player2_id,score] ...
> scores JonP,500 ZachP,600 JacobB,543

* To report the start of a round: *start [round_id]*
> start 2

* To report the end of a round: *end [round_id]*
> end 5

* Square ownership, additions, and resources are granted by the *assign* keyword, and removal of square ownership or addition by the *unassign* keyword.
 * To assign a square: [name] assign [square_x,square_y]
> JonP own 4,5
> JonP unassign 6,2

 * To assign an addition: [name] assign [square_x,square_y] [addition_type]
> JonP get 4,5 Br
> JonP unassign 3,7 Wa

 * To assign resources (note that this is always the cumulative total of that particular resource): [name] assign resource [resource1_type,amount1] [resource2_type,amount2] ... Also note that resources are always set to their current value and so unassign is never necessary to decrease resources.
> JonP assign resource Go,10 Wo,500

* To report the existence of a dragon: *[name] dragon [dragon_id]*
> JonP dragon 17
 * Dragons are not displayed until they are assigned a position by the server.
*To change the type of a square
JonP change 3,3
* To give the current position of a dragon: *[name] dragon [dragon_id] [square_x,square_y]*
> JonP dragon 14 6,7
 * Note that whatever harm the dragon does is computed by the server and reported through other means (although perhaps in the same output file.) The local computer simply moves the dragon as directed and provides animation. Dragons are inherently non-directed; the wander over the board until the are killed, or simply fizzle out.

 