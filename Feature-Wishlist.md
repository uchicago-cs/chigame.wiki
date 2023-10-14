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

## Friend Groups

Besides supporting a "friend" relationship between users, it must also be possible to create groups of friends. 

## Tournaments

TODO

## Forum

TODO

## Game Frontends

TODO

## APIs

TODO

## Miscellaneous Tasks

This is not really a component that could be assigned to a team, but rather a list of miscellaneous tasks that anyone in the project could undertake if they wanted to work on more tasks (beyond the ones they committed to doing in a given sprint):

- TODO





