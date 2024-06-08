# User Authentication

## Login

-   As a registered and unauthorized user, I want to log in using my email and password on the /login page.
    -   Upon successful completion, I want to be redirected to the / page.
    -   Upon entering invalid data, I want to be informed of the validations I failed to pass.

## Logout

-   As a logged in user, I want to log out via a sign out button.
    -   Upon successful completion, I want to be redirected to the / page.

## Sign Up

-   As an unregistered and unauthorized user, I want to sign up using my full name, email, username, and password on the /signup page.
    -   Upon successful completion, I want to be redirected to the / page.
    -   Upon entering invalid data, I want to be informed of the validations I failed to pass.

## Demo User

-   As an unregistered and unauthorized user, I want to log in with a guest account using a demo user button.
    -   Upon successful completion, I want to be redirected to the / page.

# League Management

## View Leagues

-   As a logged in user, I want to be able to view all my created leagues on the /leagues page.
    -   I want to have buttons with the options to create, edit, and delete leagues.

## Create a League

-   As a logged in user, I want to be able to add and create a new league using a form on the /leagues/new page.
    -   Upon successful completion, I want to be redirected to the /leagues page.
    -   Upon entering invalid data, I want to be informed of the validations I failed to pass.

## Edit a League

-   As a logged in user, I want to be able to edit a league using a form on the /leagues/:league_id/edit page.
    -   Upon successful completion, I want to be redirected to the /leagues/:league_id page.
    -   Upon entering invalid data, I want to be informed of the validations I failed to pass.

## Delete a League

-   As a logged in user, I want to be able to delete a league on the /leagues page.
    -   Upon successful completion, the chosen league should be removed.

# Team Management

## View Teams

-   As a logged in user, I want to be able to view all my created teams of a specific league on the /leagues/:league_id/teams page.
    -   I want to have buttons with the options to create, edit, and delete teams.

## Create a Team

-   As a logged in user, I want to be able to add and create a new team in a specific league using a form on the /leagues/:league_id/teams/new page.
    -   Upon successful completion, I want to be redirected to the /leagues/:league_id/teams page.
    -   Upon entering invalid data, I want to be informed of the validations I failed to pass.

## Edit a Team

-   As a logged in user, I want to be able to edit a team in a specific league using a form on the /leagues/:league_id/teams/edit page.
    -   Upon successful completion, I want to be redirected to the /leagues/:league_id/teams/:team_id page.
    -   Upon entering invalid data, I want to be informed of the validations I failed to pass.

## Delete a Team

-   As a logged in user, I want to be able to delete a team on the /leagues/:league_id/teams page.
    -   Upon successful completion, the chosen team should be removed.

# Players

## View Players

-   As any user, I want to be able to view a list of all NBA players on the /players page.
    -   I want to be able to filter the players by name, postion, and MORE (in progress).

## Player Details Page

-   As any user, I want to be able to view the specific details and stats of a player on the /players/player_id page.
    -   Logged in users will only be able to create, edit, and delete scouting reports for the specific player at the bottom of the page.

# Roster Management

## Add Player to Roster

-   As a logged in user, I want to be able to select and add a new player to a specific team and league on the /leagues/:league_id/teams/:team_id/roster page.
    -   Upon clicking the add button, I want a modal to pop up showing a list of players, filtered by the specific position slot, to add.

## Remove Player from Roster

-   As a logged in user, I want to be able to select and delete a player from a specific team and league on the /leagues/:league_id/teams/:team_id/roster page.
    -   Upon successful completion, the chosen player should be removed from the roster.

# Scouting Reports

## View Scouting Reports for a Specific Player

-   As a logged in user, I want to be able to view all my scouting reports of a specific player on the /players/player_id page.
    -   I want to have buttons with the options to create, edit, and delete scouting reports.

## Create a Scouting Report

-   As a logged in user, I want to be able to add and create a scouting report of a specific player using a form on the /players/player_id/reports/new page.
    -   Upon successful completion, I want to be redirected to the /players/player_id page.
    -   Upon entering invalid data, I want to be informed of the validations I failed to pass.

## Edit a Scouting Report

-   As a logged in user, I want to be able to edit a scouting report of a specific player using a form on the /players/player_id/reports/:report_id/edit page.
    -   Upon successful completion, I want to be redirected to the /players/player_id page.
    -   Upon entering invalid data, I want to be informed of the validations I failed to pass.

## Delete a Scouting Report

-   As a logged in user, I want to be able to delete a scouting report of a specific player on the /players/player_id page.
    -   Upon successful completion, the chosen scouting report should be removed.

# Gallery

## View Gallery

-   As a logged in user, I want to be able to view all my images in my gallery on the /gallery page.
    -   I want to have buttons with the options to create, edit, and delete images.

## Add Image to Gallery

-   As a logged in user, I want to be able to add an image with a caption using a form on the /gallery/new page.
    -   Upon successful completion, I want to be redirected to the /gallery page.
    -   Upon entering invalid data, I want to be informed of the validations I failed to pass.

## Edit Image Caption

-   As a logged in user, I want to be able to edit an image caption using a form on the /gallery/:image_id/edit page.
    -   Upon successful completion, I want to be redirected to the /gallery/:image_id/ page.
    -   Upon entering invalid data, I want to be informed of the validations I failed to pass.

## Delete Image from Gallery

-   As a logged in user, I want to be able to delete an image from the gallery.
    -   Upon successful completion, the chosen image should be removed.

# Player Comparisons

## Create Comparison

-   As any user, I want be to be able compare stats between two players to help make informed decisions.
    -   Upon making selections, I want to see a stats table comparison as well as an option to view as a graph.
