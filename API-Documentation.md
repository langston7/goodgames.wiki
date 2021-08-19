# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Game Shelves
*  A logged in user can add a new game to their game shelf 
    * `POST /gameshelves/:id/games`
*  A logged in user can create a new custom game shelf
    * `POST /gameshelves`