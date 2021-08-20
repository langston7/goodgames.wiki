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
    * `GET /games/:id` 
    * `POST /gameshelves/:id/games`
    * `GET /gameshelves`
## `/games`
### Games
  * This page displays a list of games and being able to click on a game to visit a game page
    * `GET /games/:id`
## `/games/:id`
### Game Page
  * This page will display a game's reviews, rating, title, description, and have a navigation bar  
    * ``