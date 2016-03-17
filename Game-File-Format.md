The current game state shall be expressed in the following format (file format: .rr).
* For this sample, we assume: 3 players and a simple 5x5 board.
* Each game has a unique randomly generated ID. Games also have an alias and password when they are being set up.
* Each game file lists the current round. Although cumulative scores are kept including past rounds, state is only maintained for the current round.
* We support the following resource types: Wo = wood, St = stone, Wa = water, Go = gold.
 * A player's quantity of resources is expressed in the following format: [type],[quantity]
 * Each player shall have a a line stating his resources, status, and current score in the format **info [name] resources [resource_type,amount] [resource_type,amount]... status score,[amt] start_time,[start_time]** If a resource is not listed, it is assumed to be zero. See below for several examples.
* The grid for the board is expressed in the following format:
 * We support the following square types: Pl = plain, Ri = river, Mo = mountain, Fo = forest, Ca = canyon, Wi = winning square
 * We support the following user additions to a square (1 per square, and some additions are square-type-specific): Bo = boat, Br = bridge, Wa = wall, Tu = tunnel.
 * The format for a square shall be [type],[addition],[owner] -- e.g., Mo,Tu,ZachP. If a square lacks an owner or addition, three commas shall still be used.
 * An _n_-by-_m_ grid shall contain _n_ lines, each with _m_ space-delimited formatted squares.

>RoadRaceDoc 1ba4600f313cc3a

>alias someName password secretPassword

>round 5

>players ZachP,JacobB,JonP

>info ZachP resources Go,5 Wo,3 status score,50 start_time,50045422

>info JacobB resources St,11 status score,30 start_time,50045412

>info JonP resources Wa,16 Go,10 Wo,3 status score,300 start_time,50045442

>board 5,5

>Fo,Br,ZachP Ca,, Pl,Tu,JacobB Pl,Bo,JacobB Mo,Wa,JonP

>Ri,Wa, Mo,Bo, Fo,Wa,ZachP Pl,Wa,JonP Pl,Wa,

>Mo,Bo,JonP Ri,Tu,JonP Mo,,JacobB Pl,Tu,JacobB Ri,Br,ZachP

>Pl,Wa,JacobB Fo,Bo,JacobB Fo,Wa,JonP Ca,Tu, Ri,Wa,JacobB

>Mo,Bo,JacobB Ri,, Ca,Br, Ca,Br,JonP Mo,Bo,JonP

>EndRoadRaceDoc