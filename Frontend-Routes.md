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
  * This page will display two random games, have a navigation bar, and display game shelves. Under each game a link will be displayed that will take the user to that game page. On that navigation bar will be a link to go the game shelves.
    * `GET /`
### Links
    * `/games/:id` 
    * `POST /API/gameshelves/:id/games`
    * `/gameshelves`
## `/games`
### Games
  * This page displays a list of games and being able to click on a game to visit a game page
    * `GET /games`
### Links
    * `/games/:id`
## `/games/:id`
### Game Page
  * This page will display a game's reviews, rating, title, description, and have a navigation bar  
    * `GET /games/:id`
### Links
    * `POST /API/gameshelves/:id/games`
    * `/games/:id/reviews/new`
    * `/reviews/:id/edit`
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
    * `/gameshelves/:id`
    * `POST /API/gameshelves`
    * `DELETE /API/gameshelves/:id` Does this need to be an API route
## `/gameshelves/:id`
### Gameshelves
  * This page will display a single gameshelf with all games within that gameshelf listed 
    * `GET /gameshelves/:id`
### Links
    * `GET /games/:id`
    * `GET /games/:id/reviews/new`
    * `DELETE /API/gameshelves/:id/games/:id`