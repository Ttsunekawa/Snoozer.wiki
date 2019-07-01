# Backend Routes
***

## HTML
***

* `GET /` `StaticPagesController#root`

## API Endpoints
***

## **users**

* `GET /api/users` - returns the user information
* `POST /api/users` - signs a new user up

## **users_teams**



## **session**

* `POST /api/session` - log in
* `DELETE /api/session` - log out

## **leagues**

* `GET /api/leagues/:id` - returns a league
* `POST /api/leagues` - create a new league
* `DELETE /api/leagues/:id` - remove a league
* `PATCH /api/leagues/:id` - update a league

## **teams**
* `POST /api/leagues/:leagueid/teams/:id` - create a team 
* `PATCH /api/leagues/:leagueid/teams/:id` - update a team
* `GET /api/leagues/:leagueid/teams/` - get all teams
* `GET /api/leagues/:leagueid/teams/:id` - get individual team

## **players**

* `GET /api/players/` - returns all players
* `GET /api/players/:id/` - returns one player





 