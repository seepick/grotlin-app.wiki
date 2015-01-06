
# General

This is the documentation for the ReSTful Webservice hosted at the [Google App Engine](https://cloud.google.com/appengine/).

## Authorization

Retrieve an access token from POST /users/login and provide it as a header named "X-access_token" for any subsequent request.

### Role Concept

Each endpoint is secured with a specific role: ANONYM, USER, ADMIN (future: MODERATOR).

## Pagination

Provide the two GET query parameters page and size, eg:

/some/endpoint?page=2&size=10 (returns the 3rd page, skipping the first 20 entries)

# Overview

* GET /version ... build/application version number
* GET /admin/resetDB (ADMIN) ... add initial users
* POST /game/random ... get or create new random game
* GET /game/waitingRandomGames (ADMIN) ... list of waiting games
* GET /game/runningGames (ADMIN) ... list of detailed game objects
* GET /game/runningGames/{gameId} .. game details (players, map)
* POST /game/runningGames/{gameId}/attack ... attack order
* POST /game/runningGames/{gameId}/endTurn ... change to distribution phase
* __TODO__ POST /game/runningGames/{gameId}/distribute
* GET /users ... list of non-detailed user objects
* GET /users/profile ... currently logged in detail profile
* POST /users/login ... returns the access token
* POST /users/logout ... destroys the access token
* POST /channel
* POST /channel/push
* GET /channel/connections (ADMIN)

# Endpoints Info

## GET /version

Some descriptive text.

Source: [version.kt](https://github.com/christophpickl/grotlin-app/blob/master/multi/src/main/kotlin/at/cpickl/grotlin/multi/resource/version.kt)

Sample output:

    {
        "version": "foobar"
    }
