# CMSC 22000 Final report

**Quarter**: Spring 2025

**Feature**: Adding Games: Checkers

## Design and Implementation

External Libraries:
 - We used Phaser.js to implement checkers. It adds much game related functionality, such as sprites and animations, as well as general display functionality like drawing rectangles.

Chigame Dependencies:
 - Our non-sandbox version of checkers relies on Chigame’s user functionality. In order to play in a game of checkers, you must be logged into the chigame website as a user associated with the game.


Our implementation:
 - Checkers is, at its core, an 8x8 grid of rectangles with circles on top. The rectangles represent the checkers board and the circles represent the checkers pieces. Promoted pieces have an SVG image of a crown drawn on top. 
 - We have implemented most of the basic checkers rules, including: promotions, multi jumps, capturing, winning, losing, forfeiting, and drawing
 - In addition to basic checkers functionality, we added some quality of life features in a navbar, settings menu, and informational overlays. These features could likely be extended to games other than checkers, too.
    - The navbar contains:
      - A forfeit button, allowing a player to surrender
      - An offer draw button, which, on click, sends a popup to  the other player asking them to accept or reject the offer. On an accept, the game is ended, otherwise the game continues.
      - A button to toggle a bot on or off so that single player games can be played
      - A button that links to the wiki page for the rules to be referenced during play 
    - The settings menu contains:
      - Colorblind mode to change the color of the pieces
      - Coordinates to display grid markings
      - Mute to turn on sounds
      - Volume slider to adjust the strength of  sounds
      - Resize slider to adjust the size of the board
    - The overlays contain:
      - The score and time of each player
      - The winner of the game
      - Winning prompt changes depending on method of win
      - A play again prompt
        - Clicking yes will reset the game
        - Clicking no will display a spinning piece and a prompt relevant to the winning player 
  - We have also implemented a simpler version on the Chigame server (in src/chigame/static/checkers-prototype)
      - This version allows for two users to play with each other.
        - It locks users out of moving pieces during their opponent's turn.
        - Each user's pov places their pieces at the button of the screen.
        - The board is updated in real time, using POST and GET requests.
        - Only logged in players who are associated with a given checkers game can access that game. If an anonymous user tries to access a checkers game, they are directed to log in. If a user who isn't a player in a checkers game tries to access that game, they cannot view or interact with the board.
        - This version also has a subset of the features from sandbox, such as colorblind mode and coordinates display, but many of these QOL features haven't been implemented yet.

## Next Steps

 - Finish the leftover issues on the scrum board.
 - Add features from the sandbox implementation to the real implementation.
 - Score wins and losses in the Chigame database.
 - Feature wishlist (also check out the checkers user stories on the wiki for more ideas!) :
   - move history functionality.
   - move highlighting for promoted pieces moving backwards.
   - functionality for the bots to move promoted pieces.
   - Force users to make capturing jumps if one is available.
   - Allow the bot to take over for a player midway through a turn.
   - Animate the movement of a promoted piece’s crown after a capturing jump.
 - Integrate checkers with more Chigame features:
   - Achievements
   - Tournaments
   - In-game messages/taunts
 - Add more features to Chigame to make playing checkers better:
   - Report cheating and bad sportsmanship
