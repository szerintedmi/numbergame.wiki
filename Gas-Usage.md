# Gas usage considerations
We are using far too much gas currently and it also increases

The issue is multiple fold:
* gas cost for updateResult() increases linearly with number of bets. It will cause closeRound() to fail when there are too many bets (to be calculated). We will reach block gasLimit very soon.
* updateResult() called when last bet revealed. It is gas intensive because it iterates through on all bets and works on two mappings which are in storage
* We must pay the gas cost (in ether) for the Oraclize callback from placeBet(). The last callback will be the expensive one but we don't know which callback will be the last so we always send the cost for a highest callback. Oraclize doesn't refund so it's a waste.   

## Measurements
In order to evalute optimisations (and refactoring) we need to keep record of gas usage and compare it time time.

### as of 5-Jun-2017 (gastest_001 tag)
|                                    | After deploy | later   | with  winner | no winner | with  winner | no winner | 
|-------------------------------------|--------------|---------|--------------|-----------|--------------|-----------| 
|    Number of players                | 1            | 1       | 4            | 4         | 10           | 10        | 
|    Starting round (by 1st player)   | 165,900      | 166,212 | 151,212      | 151,212   | 151,212      | 151,212   | 
|    Placing 1st Bet                  | 174,989      | 160,660 | 160,660      | 160,660   | 160,660      | 160,660   | 
|    Placing 2nd and consecutive bets |              |         | 145,660      | 145,660   | 145,660      | 145,660   | 
|    1st _callback                    |              |         | 88,179       | 88,179    | 88,179       | 88,179    | 
|    consecutive callbacks            |              |         | 73,179       | 73,179    | 73,179       | 73,179    | 
|    Last _callback (closing round)   | 199,738      | 199,738 | 299,160      | 223,114   | 528,196      | 274,408   | 
|                                     |              |         |              |           |              |           | 
|    Total gas cost in gas            | 540,627      | 526,610 | 1,282,549    | 1,206,503 | 2,824,619    | 2,570,831 | 
|    Per player gas cost in gas       | 540,627      | 526,610 | 320,637      | 301,626   | 282,462      | 257,083   | 
