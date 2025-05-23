## Internal API Reference
The internal achievements API uses the Django REST Framework. This API was created for the demo game, specifically so that achievements could be added without directly interfacing with the database.

## Endpoints
The internal API currently has the following endpoints: <br>

* achievements/api/
  * GET - Gets all the achievements
  * POST - Creates a new achievement

* achievements/api/user-achievements/
  * GET - Gets all the user achievements (note that it does not filter by user)
  * POST - Creates a new user achievement

* achievements/api/award-achievement/
  * POST - Creates an achievement in the demo game for clicking a button

