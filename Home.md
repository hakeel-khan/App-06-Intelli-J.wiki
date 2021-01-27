# App06: Zuul Game Console Application
Here my game is based in a university and the objective of the game is for the user to find all the items and the key which they can open a special door and win the treasure which is stashed away. Best of luck!
## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.  
For this purpose you game should contain a minimum of 8 rooms.  
The game prototype must include the following new features:-
1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (minimum of 3 individually)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognised command words (minimum of 4 individually)
5. A clear single objective.
## Example Zuul Rooms
![Zuul Starting Rooms](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/Zuul-00.jpg)
## Example of Game Requirements
Out game will consist of 8 rooms based on the classic Calossal Cave Adventure and the objective is to find the hidden treasure which is in a room that is difficult to find.  Some of the rooms have items that must be used in order to progress.
### Item List
1. Popcorn
2. Water-bottle
3. Keys (allows you to open a door within the game)
4. Treasure

## Software Design
### UML Use Case Diagram (20 Marks for 10 use cases)
*The student should add a use case diagram summarising the functionality of the game* 
![Use Case Diagram](https://github.com/hakeel-khan/App-06-Intelli-J/blob/main/images/Class%20diagram.JPG)  
### UML Class Diagram (20 marks for 10 classes)
*The student should replace this class diagram with a class diagram of their completed game* 
The design must be an extension of this basic design.   
![Basic Design](https://github.com/hakeel-khan/App-06-Intelli-J/blob/main/images/UML%20diagram.JPG)
*The student should include a more detailed Class Diagram *
## Black Box Testing (40 marks for 20 Black Box Tests)
*Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|    
| 01 | North from outside university  | "Go north" from outside | You are outside in the car park. | reached outside carpark | no comment |    
| 02 | East from outside university | "Go east" from outside| You are in a lecture theatre. | reached at the theatre | gives you an option to pick up the popcorn |  
| 03 | East from carpark | "Go East" from carpark | exit message | "there is no door" | no comment |   
| 04 | Pick up popcorn from theatre | "Pick popcorn" from theatre | energy increased | "your score is:1" | no comment | 
| 05 | South from carpark | "Go South" from carpark | you are outside the university | reached the university | no comment |  
| 06 | Wrong text "west" from outside university | "west" from outside university | wrong direction | "I don't what you mean" | no comment |  
| 07 | Picking up extra item "pick popcorn" | "Pick popcorn" from theatre  | Cannot pick item again | popcorn was added to your inventory | did not pick up item |  
| 08 | West from theatre | "Go west" from theatre | you are in the campus pub | you are at the campus pub | no comment |  
| 09 | North from campus pub | "Go North" from campus pub | you are at the gym | you are at the gym | no comment |  
| 10 | pick up water-bottle from Gym | "pick water-bottle" from valley | picked up the water bottle | "water-bottle was added to your inventory" | no comment |  
| 11 | Wrong picking up text water bottle from gym | "pick water bottle" from gym | Invalid item | "there is no item in this room" | no comment |  
| 12 | South from gym | "Go south" from gym | you are in the campus pub | you are in the campus pub | no comment |  
| 13 | South from campus pub | "Go South" from campus pub | you are at café | you are at the café | you can pick up the keys|  
| 14 | pick up keys from café | "pick keys" from café | picked up the keys | "keys was added to your inventory" | no comment |  
| 15 | Wrong picking up text keys from café | "pick up keys" from café | Invalid item | "there is no item in this room" | no comment |   
| 16 | East from café | "Go East" from Café| you are at the computing lab| you are in a computing lab | no comment|
| 17 | East from computing lab | "Go East" from computing lab| you are at the computing admin office| you are at the computing admin office | no comment| 
| 18 | South from computing admin office | "Go South" from computing admin office | you are at the computing admin office | you are at the basement | no comment |  
| 19 | Wrong picking up text treasure from basement | "pick treasure" from basement | Invalid item | "there is no item in this room" | no comment | 
| 20 | pick up treasure from basement | "pick treasure" from basement | picked up the treasure | "Congratulations Hakeel, you won the game" | no comment |  
    
## Game Walkthroughs (Testing 40% of total)
*To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below.
These walkthroughs should include*
1. Going into each of the rooms
2. Winning the game
3. Loosing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
   
![Game](https://github.com/hakeel-khan/App-06-Intelli-J/blob/main/images/Snip.JPG)
![Game](https://github.com/hakeel-khan/App-06-Intelli-J/blob/main/images/Winning%20the%20game.JPG)
## Programming Issues (20 marks for 10 issues)
*Each member of the team must have posted at least 3 issues and a total of 10 issues*
1. Game allows the user to pick up the items as many times he would like.
2. Include a map 
3. With the help feature change that instead of the game description
## Application Evaluation (10 Marks for 5 improvements)
*An evaluation with list of at least 5 ways the game can be improved or extended.*
1.The game can be improved by adding a map which the user knows where he is and can choose where to go.
2.Allowing the user to only pick up the item once and not repeatedly.
3.Including number amount of moves the user can make which can allow them to lose the game.
4.Allowing the user to interact with the items for example, the water bottle can increase the moves he has left.
5.Adding more rooms and items making the game more interesting.