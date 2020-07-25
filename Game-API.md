## Game class
Controls how the entire game is played out. 

### class Game(team1, team2)
#### parameters: 
* team1 (Team): A team that faces the right side (is an instance / child-class of the Team class)
* team2 (Team): A team that faces the left side
* ball (Ball): The ball used in the game (an instance of the ball class)
* debug (bool): Toggle the game's debug mode (prints extra information on the screen)
* end (bool): End the game, if this is set
* pause (bool): Set if the game is paused
* state (dict): A dictionary containing the current state of the game, contains positions of all the 22 players + the position of the ball
* rewards (int): An integer reward depending on the current state of the game 

#### Functions:
* check_interruptions():  
    Check if the game needs to be paused, ended or run in debug mode, sets the flags accordingly.  
    Also checks whether team1 (generally the human team) need to maintain formation
