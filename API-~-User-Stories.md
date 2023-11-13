# POST User Endpoint:
-Unregistered user Alex will create a unique username and password combination in the initial Chigame "Sign Up" page along with a verified email. This will POST a new user object in the User table of the Chigame database.


# PATCH User Endpoint:
-Existing user Von wants to edit his information such as profile picture or email, and can do so in the "Update Profile" settings of the home page for a signed-in Chigame page.

# POST Friends:
-Existing user Devi accepts a "Friend" invite from another user Allen. Allen's and Devi's "Friends" are updated accordingly, where they are now linked with their respective User IDs in the Friend's database.

# GET Friends:
- Existing user Java selects a user profile that sends GET requests for all of that user's friends, which are all retrieved with the filter to all users linked by ID.

#  POST Tournament Endpoint:
-Admin user Charlie wants to create a public tournament with a max cap of 32 players for a Checkers game. He specifies the number of players, the game ID for Checkers from the game library, tournament style, and visibility (public vs. private) in the POST request to the tournaments database.

-Users will automatically get a notification of this open public tournament through an automated GET API request of the newly added tournament where they will be able to see what game is being played, how many users have joined the tournament, and if there is still availability.

#  GET Tournament Endpoint:
-Admin user Bobby wants to see the results of a public tournament with a max cap of 64 players for Blitz Chess. He is able to view the number of players, game ID for Blitz Chess from the game library, tournament style, and visibility (public vs. private) in the GET request to the tournaments database.

-Users will be able to view the information of this tournament if they are invited and it is private, or if it is public. If they are able to view the tournament, they will then be able to see the names of the players in the tournament. All users will be able to see the game ID of Blitz Chess, and the number of players participating in the tournament.
