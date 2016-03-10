A save file would be a simple .txt file made in the following manner.

The saving and loading of the game state will essentially involve file I/O. Each Square object will have a resource or road status. For example, Square X has 20 wood. Square Y is rocks. Square Z is a plain. Each Square will then write its status and image as appropriate to the save file.
Example:
Square X: 
"image.png"
terrain status
resource status
Owner or no owner as relevant

Players will have their resource banks and overall square ownership saved to the file as well. 
Example:
Player Name: "foo"
Wood: 20
Stone: 40
Metal: 20

Finally, the time will be saved to a file.
Example:
Current time(from server)
1:33.70 (min:sec)

An actuall save file would look something like this:

Game Time:
3 minutes
20 seconds

Square 1:
"forest.png"
20 wood
Forest
Owner: none

Square 2:
"quarry.png"
10 rock
Rocky
Owner: Bob

Square 3:
"meadow.png"
None
Grasslands
Owner: Bob

and so on until player list

Player Name: Bob
Resources:
100 wood
200 metal
5 stone
89 gold

Player Name: Jones
Resources
200 wood
55 metal
22 stone
9001 gold

*and so on until end of file*

end of file