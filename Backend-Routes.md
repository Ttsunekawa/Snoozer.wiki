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

## **session**

* `POST /api/session` - log in
* `DELETE /api/session` - log out

## **leagues**

* `GET /api/leagues/:id` - returns a league
* `POST /api/leagues` - create a new league
* `DELETE /api/leagues/:id` - remove a league
* `PATCH /api/leagues/:id` - update a league

## **teams**
* `POST /api/teams:id` - create a team 
* `PATCH /api/teams/:id` - update a team

Note: `Team` will be instantiated on the creation of a league, so there will be no need to have a `POST`.
Note2: Deleting will not be an option since a league will need the required number of teams to function.

## **players**

* `GET /api/players/` - returns all players
* `GET /api/players/:id/` - returns one player





 