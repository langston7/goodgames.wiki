# User-facing routes

## `/login`
### Log in page
  * This page displays a log in form
    * `GET /login`
    * `POST /login`
## `/signup`
### Sign up page
  * This page displays a signup form
    * `GET /signup` 
    * `POST /signup`
## `/`
### Homepage
  * This page will display a random game recommendation, and the first game in the Currently Playing shelf, if it exists. It will have a navigation bar, and display game shelves. The game recommendation will be a clickable card that will take the user to that game's info page. On that navigation bar will be a link to go the game shelves and games list.
    * `GET /`
### Links
  * `GET /games/:id` 
  * `POST /api/gameshelves/:id/games`
  * `GET /gameshelves`
## `/games`
### Games
  * This page displays a list of games and being able to click on a game to visit a game page
    * `GET /games`
### Links
  * `GET /games/:id`
## `/games/:id`
### Game Page
  * This page will display a game's reviews, rating, title, description, and have a navigation bar  
    * `GET /games/:id`
### Links
  * `POST /api/gameshelves/:id/games`
  * `GET /games/:id/reviews/new`
  * `GET /games/:gameId/reviews/:reviewId/edit`
  * `POST /games/:gameId/reviews/:reviewId/delete`
## `/games/:id/reviews/new`
### New Reviews
  * This page will display a form to add a review and rating to a game it will also have the picture and title of the game
    * `POST /games/:id/reviews`
    * `GET /games/:id/reviews/new`
## `/reviews/:id/edit`
### Edit Reviews
  * This page will display a form to edit a review with all fields pre-filled with that fields original content 
    * `POST /reviews/:id/edit`
    * `GET /review/:id/edit`
## `/gameshelves`
### All Gameshelves
  * This page will display the users gameshelves and all games that are in any of their gameshelves
    * `GET /gameshelves`
### Links
  * `GET /gameshelves/:id`
  * `POST /api/gameshelves`
  * `DELETE /api/gameshelves/:id`
## `/gameshelves/:id`
### Gameshelves
  * This page will display a single gameshelf with all games within that gameshelf listed 
    * `GET /gameshelves/:id`
### Links
  * `GET /games/:id`
  * `GET /games/:id/reviews/new`
  * `DELETE /api/gameshelves/:id/games/:id`