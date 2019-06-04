# Firebase Storage Layout
4 main sets of information

1. ### **Control Variables**
_Controlled by admins to regulate play from users_
* 1 boolean to lock transfers and substitutions
2. ### **Game Information**
_Input by admins after every game to update scores_
_Tracks all events in each game_
* each game has date, team, opposition and player info
* Player info is split into a tuple for each player
* Each player has 35 fields of info that are only updated if non-zero value being inserted
3. ### **Player Information**
_Tracks all of players information from all games they play_
* Tracks players transfer value and position
* Has tuple for each game this player has played in
* tuples are same data as entered into Game info
* **Players key will be hidden ID number**
4. ### **Team Information**
_Keeps track of all users, their teams and points_
_Each team has individual data stored_
* Teams have lots of meta data: key is owner, name, budget, bonuses, available transfers, total points
* bonuses = triple cap/bench boost - stored as int with 3 values to represent states
* budget is variable with player price changes
* captain is stored as int 1-6, representing one of players

_Next layer is list of gameweeks_
* Each gameweek is tuple storing the points for each player on their team, **and the ID of the player**, captain, Gw total and Cum total


## Plan for creating data
* Game Information created by Mod after each game using admin functions
* Player Information created by Mod after players feature in first game
* Team Information created by User on signup + team submission
* Mod vars setup on app creation

## Plan for adding data
* Game information doesn't need ammended
* Player information automatically appended by game info creation
* Team scores automatically calculated with game info adding.
* Team members changed manually by user on Monday/Tuesday
* Mod vars adjusted by admins during use