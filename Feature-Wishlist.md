This page is intended as a space to list and brainstorm possible new features for chigame. Since chigame is in its infancy, most of these target core functionality that is needed to build a minimally-functional site.

Most features can be completed using the skills that CMSC 22000 students learn in the lectures and homeworks, but some features may require researching additional topics, doing additional data modeling, etc.

## User Profiles + Friending

We need a "user profile" page that shows basic information about the user, and allows them to update certain information about themselves (e.g., their display name on chigame). This page will grow to display historical information about the user like games played, tournaments they have participated in, achievements, etc.

This feature also includes building out a "friending" feature, were users can add each other as friends on chigame. This will eventually allow users to invite only friends to participate in individual matches, etc.

## Games

We need a page that lists all available games on chigame, and pages to display information about individual games. Those pages will eventually include the ability to start a match, a tournament, etc. This also involves fleshing out the game-related models, and possibly integrating with an external API to obtain additional information about games. 

This feature can also include building out an administrative interface for adding new games to chigame, editing their details, etc.

This feature may involve more data modeling work than other features.

## Matches

Users must be able to create matches for a specific game. This feature is not related to implementing the games themselves (that users would play on their web browser) but, rather, involves setting up all the scaffolding for a match to take place, including:

- Creating a "lobby" for the match that other chigame users can join before the match begins.
- Mechanisms for inviting specific users to the lobby (or opening it up just to friends, or specific groups of friends).
- Keeping track of the outcome of a match. 

## Groups + Match Proposals

Besides supporting a "friend" relationship between users, it must also be possible to create groups of users, and to provide mechanisms for inviting someone to join a group of user (note: the users in these groups do not necessarily have to be friends with each other).

Groups must be able to message each other, and to send out "match proposals", where a member of the group suggests playing a specific game, providing a date and time for the match, and other members of the group confirm whether they're interested or not. If enough group members are interested, the match proposal becomes a lobby for that match.

## Tournaments

We would like to support game tournaments, where players are ranked over the course of multiple matches that take place as part of the tournament. As with matches themselves, at this point we are just setting up the scaffolding for creating and managing these tournaments.

We will start with a simple model:

- Only admins can create new tournaments
- There is a period of time when any user on the site can join the tournament.
- Once that period ends, the tournament itself begins. 
- There is a permanent lobby for the tournament. Once enough players join the lobby, a match begins. The lobby is emptied, and it begins accepting users immediately.
- Users can play up to N matches in the tournament (N is set by the admin when creating the tournament). After they have played N matches, they cannot join the tournament lobby.
- The winner of the tournament is the player who accrues the most points (according to the rules of whatever game is being played in the tournament)

In the future, we may want to have more elaborate models like a knockout tournament.

This would be a very design-heavy component, as our current data model does not support tournaments.


## Forum

We would like the chigame site to have a forum section where users can have conversations about specific games, or about general aspects of the site.

This would be a very design-heavy feature, as our current data model does not include any models that would support a forum. Alternatively, it could also involve researching existing Django components that could be plugged into our site to provide a forum-like functionality.

## Game Frontends

Ultimately, it should be possible for users to play multiplayer games in their browser through chigame. To get to that point, it would be valuable for a team or two to start exploring what the implementation of these games could look like on the frontend, as well as the kind of API calls they might need to make to chigame.

This is a very experimental component, as it involves researching technologies that we have not covered in class, particularly the use of JavaScript and JavaScript-based frontend libraries. This doesn't mean you have to already know about these technologies to work on this component; instead, this component can give a team more experience with researching new technologies/libraries for a project.

## APIs

We would like some of the information on chigame to be made available via a REST-ful API. This component could also involve building out some basic frontend functionality that moves away from backend-heavy CRUD pages, and adds more functionality in the frontend (including writing some light JavaScript).

## Miscellaneous Tasks

This is not really a component that could be assigned to a team, but rather a list of miscellaneous tasks that anyone in the project could undertake if they wanted to work on more tasks (beyond the ones they committed to doing in a given sprint):

- Tests: One can never have enough tests. If you're looking for more tasks to work on, writing tests is always an easy way to rake in more task points.
- "Making Things Pretty": We'll own up to it: chigame's frontend is not that great. Making it look nicer, either at the site level or in how individual pages display information, is always a welcome task.





