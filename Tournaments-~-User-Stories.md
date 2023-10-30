# User stories for creating a tournament
As a registered user, I want to create a tournament so that I can invite players and organize competitive matches.

**Actors**: Registered user

**Preconditions**: 
- The user is logged into the website.
- The user is in good standing (not banned or suspended).

**Main Success Scenario**:

1. The user navigates to the "Tournaments" section of the website.
2. The user clicks on the "Create Tournament" button.
3. The website displays a tournament creation form.
4. The user provides a name for the tournament.
5. The user selects the game to be played from a dropdown list of supported games.
6. The user specifies the start and end dates of the tournament.
7. The user can optionally set a maximum number of players or teams.
8. The user can optionally provide a description or any other rules/details for the tournament.
9. The user clicks on the "Submit" button.
10. The website validates the provided data:
    - If there are errors (e.g., missing fields, invalid dates), the website displays an error message prompting the user to correct the issues.
    - If the data is valid, the website saves the tournament details and confirms the creation to the user.
11. The user is redirected to the newly created tournament page, where they can invite players, set up matches, and view tournament details.

**Alternative Flows**:

- 4a. If the user tries to use a tournament name that already exists, the system prompts them to choose another name.
- 5a. If the desired game isn't on the list, the user may need to request it be added by administrators or choose a different game.
- 9a. The user can click on the "Cancel" button to discard the tournament creation process at any step.

**Postconditions**:

- The tournament is successfully created.
- The user can manage and monitor the tournament through its dedicated page.
- Other registered users can view and potentially join the tournament, based on the settings the creator has set.

# User stories for a tournament in progress

- As a participant, I want to receive a notification when my match in the tournament is about to begin, so that I can be prepared and join promptly.

- As a participant, I want clear instructions on how the matches are determined, including who my opponent is and which side I'll be playing (e.g., left or right side of the bracket).

- As a participant, I want the system to update the bracket in real-time after each match, so that I can track my progress and see who my potential future opponents are.

- As a participant, I want to be notified immediately after the match is over, indicating whether I won or lost, and what the next steps are in the tournament.

- As a participant, I want the option to review match statistics, such as scores, time played, and any other relevant metrics, after the match concludes.

- As a participant, I want the ability to engage in live chat with my opponent and spectators during the match, fostering a sense of community and sportsmanship.

- As a participant, I want to see a clear visual representation of the tournament bracket, showing both my progress and the overall state of the tournament.

- As a participant, I want to understand the rules and format of the tournament (e.g., double elimination, single elimination) before it begins, ensuring a fair and competitive environment.

- As a participant, I want to have the option to spectate other ongoing matches within the tournament, providing an opportunity to learn from other players and observe different strategies.

- As a participant, I want to receive a congratulatory message or acknowledgment when I advance to the next round, celebrating my progress in the tournament.

- As a participant, I want the option to communicate with tournament organizers or administrators in case of disputes, technical issues, or other concerns during the tournament.

- As a participant, I want the system to provide clear guidelines on tiebreakers or sudden death scenarios, ensuring a fair resolution in case of a match draw.


## User stories for displaying a tournament

- Double-elimination

  - Spectator

    - William is a spectator of a double-elimination tournament on the website. He can see the schedule for each match, so he knows when to tune in and watch his favorite players compete.

    - Emily is a spectator of a double-elimination tournament on the website. She can see the progress of each match (waiting, live, ended) in real-time. Besides, she can also see the leaderboard for the tournament, so she can keep track of which players are winning and which players have been eliminated.

    - Sophie is watching a double-elimination tournament on the website. She can see the live stream of each match, so she can follow along with the action and see how the players are performing.

    - Austin is watching a double-elimination tournament on the website. She can see the statistics for each player, such as their win-loss record and their average score per match, so she can compare their performance and make predictions about who will win.

    - Annie is watching a double-elimination tournament on the website. She can see the chat room for the tournament, so she can interact with other spectators and discuss the matches in real-time.

    - Davis is a spectator of a double-elimination tournament on the website. He can see the highlights from each match, so he can catch up on any action that he missed.

  - Player

    - Jack is watching a double-elimination tournament on the website. He can see the social media feeds of each player, so he can follow their progress and get updates on their performance. _(This one is hard to implement.)

    - John participates in a tournament on the website. He can see the entire bracket and the schedule for the double-elimination tournament, so he can see who his opponents are and when he will be playing.

    - David is a participant in a double-elimination tournament on the website. Like Emily, he can also see the results of each match in the tournament, so he can keep track of who is winning and who has been eliminated.

    - Sophia is a participant in a double-elimination tournament on the website. She can see her own progress in the tournament, so she can track her own performance and see how far she has advanced.

    - Michael is a participant in a double-elimination tournament on the website. He can see the rules and regulations of the tournament on the sidebar of the website, so he knows what is expected of him and what he needs to do to win.

    - Olivia is a participant in a double-elimination tournament on the website. She can see the prize pool for the tournament on the sidebar of the website, so she knows what she is playing for and what rewards are available.