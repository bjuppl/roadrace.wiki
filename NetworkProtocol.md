# Player-to-server communication
A player's computer may not edit the game file directly. Instead, it can announce a player's intentions (a "request") to the server, which handles the request as appropriate. The server then pushes out updates to the game state to all computers, including the source of the request. Players can send multiple request at once to a server - one per line. 

Request format:

*First line contains game ID and player name. E.g., 
>a005f35ec2565de JacobB

* To build an addition on a square: get [square_x,square_y] [addition_type]. For example, 
>get 3,3 Br
* To 
