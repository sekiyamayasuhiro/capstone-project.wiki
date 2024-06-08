# User Authentication

## Register a new user.

-   POST /api/auth/signup

## Log in a user.

-   POST /api/auth/login

## Log out a user.

-   POST /api/auth/logout

## Get current user.

-   GET /api/auth/session

# Leagues

## Create a new league.

-   POST /api/leagues

## Get all leagues for logged-in user.

-   GET /api/leagues

## Get a specific league.

-   GET /api/leagues/:id

## Update a specific league.

-   PUT /api/leagues/:id

## Delete a specific league.

-   DELETE /api/leagues/:id

# Teams

## Create a new team within a league.

-   POST /api/leagues/:league_id/teams

## Get all teams for a specific league.

-   GET /api/leagues/:league_id/teams

## Get a specific team within a league.

-   GET /api/leagues/:league_id/teams/:team_id

## Update a specific team within a league.

-   PUT /api/leagues/:league_id/teams/:team_id

## Delete a specific team within a league.

-   DELETE /api/leagues/:league_id/teams/:team_id

# Players

## Get all players.

-   GET /api/players

## Get a specific player's details.

-   GET /api/players/:id

## Get a specific player's stats.

-   GET /api/players/:id/stats

# Rosters

## Add a player to a team roster.

-   POST /api/leagues/:league_id/teams/:team_id/rosters

## Get all players in a team roster.

-   GET /api/leagues/:league_id/teams/:team_id/rosters

## Remove a player from a team roster.

-   DELETE /api/leagues/:league_id/teams/:team_id/rosters/:roster_id

# Scouting Reports

## Create a scouting report for a player.

-   POST /api/reports

## Get all scouting reports for the logged-in user.

-   GET /api/reports

## Get a specific scouting report.

-   GET /api/reports/:id

## Update a specific scouting report.

-   PUT /api/reports/:id

## Delete a specific scouting report.

-   DELETE /api/reports/:id

# Gallery

## Add an image to the gallery.

-   POST /api/gallery

## Get all images in the gallery for the logged-in user.

-   GET /api/gallery

## Update an image's note.

-   PUT /api/gallery/:id

## Remove an image from the gallery.

-   DELETE /api/gallery/:id

# Player Comparisons

## Compare stats between two players.

-   GET /api/compare/:player1_id/:player2_id
