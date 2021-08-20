# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Game Shelves
*  A logged in user can add a new game to their game shelf 
    * `POST api/gameshelves/:id/games`
*  A logged in user can create a new custom game shelf
    * `POST api/gameshelves`
*  A logged in user can delete a custom game shelf from their gameshelves list
    * `DELETE api/gameshelves/:id`
*  A logged in user can delete a game from one of their gameshelves
    * `DELETE api/gameshelves/:id/games/:id`
