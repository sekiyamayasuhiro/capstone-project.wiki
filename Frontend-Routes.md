# Home and Authentication

## Homepage

-   /

## Login

-   /login

## Logout

-   /

## Sign Up

-   /signup

# Leagues

## View all the leagues the logged-in user has created

-   /leagues

## Form to create a new league

-   /leagues/new

## League details page of a specific league

-   /leagues/:league_id

## Form to edit a league's settings

-   /leagues/:league_id/edit

# Teams

## View all the teams within a specific league for the logged-in user

-   /leagues/:league_id/teams

## Form to create a new team within a league

-   /leagues/:league_id/teams/new

## Team details page of a specific team within the league

-   /leagues/:league_id/teams/:team_id

## Form to edit a team's details

-   /leagues/:league_id/teams/:team_id/edit

# Players

## View a list of all the players available in the NBA (ideally)

-   /players

## Player details page

-   /players/:player_id

# Rosters

## View and manage the roster for a specific team

-   /leagues/:league_id/teams/:team_id/roster

# Scouting Reports

## View all scouting reports for a specific player

-   /players/:player_id

## Form to create a new scouting report for a specific player

-   /players/:player_id/reports/new

## Form to edit a specific scouting report for a specific player

-   /players/:player_id/reports/:report_id/edit

# Gallery

## View all images in the logged-in user's gallery

-   /gallery

## Form to upload a new image

-   /gallery/new

## Form to edit the caption of an image

-   /gallery/:image_id/edit

# Player Comparisons

## Page to select two players and view their stat comparisons.

-   /compare
