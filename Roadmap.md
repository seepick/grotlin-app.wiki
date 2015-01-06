
__FOCUS on WORKING SOFTWARE, rather than complex (process) documentation__


# Versions

## Version 1.0.1

* make a first draft apk available
    * versioning for android app
* rewrite game activity (local vs network)
* army distribution
* game phases (attack, distribute, game over)

## Version 1.0.2

* play a simple game with another person over the network
* limitation: only __one__ map available
* limitation: only two players
    * would need army distribution on startup (manual selection)
* limitation: only predefined users available
* TECH - simple javascript client

## Version 1.0.3

* create random game settings: choose map, define player count
    * define player count (non hardcoded 2) requires "start game mode"
* zoomable game view

## Version 1.0.x

* User Management (registration, locking/unlocking, password change, deletion)
* more maps
* play sounds
* draw button
* settings activity
* change UI color depending on current player's color
* TECH - add exception in FaultRto on DEV
* TECH - build process for release builds (maven artifact deployment)
* TECH - bean validation
* TECH - unify logging
* @v1: TECH - objectify DB-scheme upgrade

## Version 1.1.0 (first public release)

* community infrastructure setup
    * website
    * (public) forum
    * issue tracker (bugs, features)
    * analytics/tracker (webtrekk?)
* simple animations---
    * rolling dices
    * battle

## Version 2.1.0 (second big milestone release)

* start mode
* battle mode
* spawn mode

## Version 3.1.0 (third big milestone release)

* level (XP)
* boosts
* races
* money
* tutorial
* user stats (detailed profile; regions/games won/lost)
* ranking
* achievements

## Version x.1.0 (somewhen later)

* regions as shapes
* chat
* lobby
* news
* system message popup
* daily reward
* donation button
* static advertisment (or completely ad free?)
* TECH - android testing
* TECH - google analytics
* TECH - ... many more in the code ... ;)

## Version x.x.0 (really really later)

* growing units - armies not only as digits, use icons
* isometric view
* map editor
    * map editor a la c&c (mountains, rivers, trees, ...)
* different region properties, influences def/att (mountains, plain field, ...)

