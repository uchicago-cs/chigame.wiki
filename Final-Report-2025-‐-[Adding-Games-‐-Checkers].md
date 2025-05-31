# CMSC 22000 Final report

**Quarter**: Spring 2025

**Feature**: Adding Games: Checkers

## Design and Implementation

External Libraries:
 - We used Phaser.js to implement checkers. It adds much game related functionality, such as sprites and animations, as well as general display functionality like drawing rectangles.

Chigame Dependencies:
 - Our non-sandbox version of checkers relies on Chigame’s user functionality. In order to play in a game of checkers, you must be logged into the chigame website as a user associated with the game.


### **Our implementations**
There are currently two implementations of the checkers game: one within the `src/chigame` folder which includes real-time multiplayer and will be referred to as the Chigame implementation, and another within the `src/sandbox` folder which is where all features are initially implemented before being merged into the main Chigame. This version will be referred to as the sandbox implementation. <br> 

Checkers is, at its core, an 8x8 grid of rectangles with circles on top. The rectangles represent the checkers board and the circles represent the checkers pieces. 

### **Sandbox implementation**
The sandbox implementation has a fully functional checkers game. Pieces can move, capture, multi-capture, and be promoted to kings. The king pieces have an SVG image of a crown drawn on top, but there exists a bug in the `dev` branch that draws the image below the piece. The king piece, however, still functions properly and can move backwards or forwards one tile. The implementation also includes winning, losing, forfeiting, and tieing. Everytime a player makes a move, the game switches to the other player’s turn, although this is not tied to a player’s account (i.e. you are essentially taking turns playing as both players in one tab). 

Some additional features include highlighting a piece with a white outline when clicked, highlighting the potential moves a piece can make, and a previous turn indicator. The ability to multi-capture is done using the highlighting potential moves function. For example, let's say that the red piece can capture two black pieces through a multi-capture. The player will have a choice to either complete a single capture and end their round or complete the multi-capture and end their round. Note that either choice is completed in one move. By highlighting potential moves, the game allows the player to either capture one piece or both pieces in one turn. This simplifies things as the game will not need to keep track if the player can capture another piece after already capturing one piece. 

In addition to these basic checkers functionalities, we added some quality of life features in the navbar, settings menu, and an informational overlay. These features could likely be extended to games other than checkers, too.

The navbar’s features include:
* A forfeit button, allowing a player to surrender
* An offer draw button, which, on click, sends a popup to the other player asking them to accept or reject the offer. On an accept, the game is ended, otherwise the game continues. 
* A button to toggle a bot on or off so that single player games can be played
> * The bot has three different stages: easy, medium, hard. The easy bot makes random moves, the medium bot captures when it can, and the hard bot runs through a more sophisticated algorithm to determine the best possible move. 
* A button that links to the wiki page for the rules to be referenced during play

The settings’ features include:
* A colorblind mode to change the color of the pieces. There is currently a small bug that affects the color of the turn indicator of the red piece (making it a black piece) when a user toggles the colorblind mode on then off. This does not affect the gameplay but is just a visual bug, as it will still be the red player’s turn.
* Coordinates to display grid markings
* A mute button to turn on sounds which can also be toggled by pressing `m` on the keyboard
* A volume slider to adjust the strength of sounds
* A resize slider to adjust the size of the board. There is currently another small bug where resizing the board will resize the previous move indicator incorrectly. To recreate this, make a move and then rescale the board. This can be easily fixed by ensuring that the previous move indicator rescales properly. 

The overlays contain:
* The score and time of each player. The timer currently begins once the red player makes a move, however, there is a small bug where toggling on the bot will start the red player’s timer. 
* The winner of the game
* A winning prompt that changes depending on method of win
* A play again prompt
* Clicking yes will reset the game
* Clicking no will display a spinning piece and a prompt relevant to the winning player


### **Chigame implementation** (in src/chigame/static/checkers-prototype) <br>
**IMPORTANT:** Please note that the Chigame implementation currently has a conflict with the dev branch due to the addition of line 348 in `src/config/settings/base.py` that reads `"rest_framework.authentication.SessionAuthentication"`. This is an addition from the Achievements team which was required for their game demo. After communicating with them, it may be possible to remove this line entirely as their demo was just to show off their achievements’ functionality and will not necessarily be part of the actual Chigame achievement. If this line is not commented out or deleted, this will prevent the user from sending POST requests to update the `state` of the board. 

Currently in the Chigame implementation, loading a checkers fixture will allow two different players to access the same board. These players and boards are all part of the `Checkers` and `CheckersTurn` models within the `src/chigame/games` folder, and using a specific URL `games/checkers/<game_id>` (in the `checkers-fixture.json` case `game_id` is 1) players can access the game. For the players to view the game, we implemented within `views.py`, `checkers_game_view`, which will ensure that only players associated with the game can access the board and return data regarding the state of the game. This view calls the `games/template/games/games_checkers.html` which additionally calls a css and javascript file from `games/static/checkers-prototype`. The main code for the game resides within the javascript’s `game.js` file. 

With this whenever the user enters the URL, a checkers board will appear using a GET request within the `views.py`, `checkers_game_get_board_state`, that is called from the `url.py` via the `game.js`, `update` function. This board `state` uses the `CheckersBoard` model to acquire a 2D array of the state of the board. This board will also be mirrored for player 2 such that the player’s pieces will always be at the bottom. Clicking on a piece will highlight the piece and highlight tiles which the piece can move to. The `current_turn_player` in the CheckersBoard model will also be retrieved to lock movement for the next player and only allow the current player to move. Moving a piece will then call the `movePiece` function in the `game.js` which then calls the `checkers_game_update_board_state` from the `views.py` which sends a POST request to update the `state` of the board and the `current_turn_player` in the `CheckersBoard` model. These POST and GET requests ensure that the board is updated in real time. 

Features from the sandbox implementation that have been added to the Chigame implementation include the colorblind mode, coordinates, and a win message once a player’s pieces are all captured. The offer draw, forfeit, scaling the board, turn indicator, play again buttons, move animation, sound effects, king promotion, and double capture are features that have yet to be transferred over to the Chigame implementation.

## Next Steps

The following list is a recommendation for future teams to consider adding. 
* Finish the leftover issues on the scrum board.
* Merging features from the sandbox implementation into the Chigame implementation. An example of this is issue #1235 which aims to add the sound effects from the sandbox implementation to the Chigame implementation.
* Clean up the code in both implementations. A lot of the code in the Chigame implementation is a straight copy from the sandbox implementation and therefore the sandbox one should be written neatly and well documented. 
* Score wins and losses in the Chigame database for each player. This may require editing the existing models or adding new models entirely. 
* Feature wishlist (also check out the checkers user stories on the wiki for more ideas!) :
> * Pressing `h` generates a random move hint. Improve the UI/UX of this feature and make it provide a better hint.
> * Implement different game modes. For example, allow the users to change the time limit of a game or add increments. Right now, the game only supports (5+0).
> * Make the pieces draggable in addition to being clickable.
> * In the real implementation, show the players’ usernames and profile pictures instead of the generic player ‘red’ and ‘black.'
> * Implement move history functionality by displaying a table on the side that shows all past moves. Users can navigate through the game by pressing the left and right arrow keys to view previous or next board states. Please note that this was attempted but failed due to unknown reasons. Our best guess was that we were sending two concurrent POST requests (one to update the board once the player makes a move, and one to store the old board’s state) and this was causing issues with the database. Perhaps the easiest fix around this would be to just send one POST request. 
> * Implement more and better sound effects to the game.
> * Ensure that highlighting potential moves also works for promoted pieces as they currently do not highlight backward moves.
> * Allow the bot to move promoted pieces as the current bots do not have the capability to move a piece backwards. 
> * Force users to make capturing jumps if one is available (although this is entirely dependent on your decisions regarding the rules of the game).
> * Allow the bot to take over for a player midway through a turn.
> * Animate the movement of a promoted piece’s crown after a capturing jump.
> * The crown logo is currently drawn beneath the piece due to a visual bug and should be fixed. It is important to note that this is just a visual bug and does not affect whether the piece is promoted or not. 
> * Fix the issue where the previous move indicator does not scale properly with the board scaling. To recreate this, make a move and then rescale the board. This can be easily fixed by ensuring that the previous move indicator rescales properly. 
> * Fix the issue where toggling colorblind mode on and off produces a visual bug for the red turn indicator. The indicator right now shows a black piece, however, this is just a visual bug and does not affect the gameplay. 

* Integrate checkers with more Chigame features:
> * Achievements: some example of this include capturing your first piece, winning a game, getting a king promotion. 
> * Tournaments
> * In-game messages/taunts: this could be incorporated with the live chat feature. 
* Add more features to Chigame to make playing checkers better:
> * Report cheating and bad sportsmanship



