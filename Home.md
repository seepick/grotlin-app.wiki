This is off-spin of the famous round based strategy game "mission risk".
It's implemented in kotlin (a bleeding edge JVM language) using gradle.
Target platform is (FTM) android. JavaScript (web) is in plan, maybe there will be an iOS client as well.


# Roadmap

## Version 0.1

* basic multiplayer network game working

## Version 0.2

* ...

## Version 0.x

* User Management (registration, locking/unlocking, password change, deletion)

## Version 1.0

# TODOs

* !!! find a product name!!!
* !! unify logging. logback vs log4j2? slf4j for android (for appengine its solved locally, how about prod env?)
* ! use a custom (vnd) accept type (instead of application/version) to support versioning
* ? gauge vs jbehave vs ... bdd?

## multi

* ! hacky hack gradle filter resources: build.dependsOn filterSwirlConfig
* - invalidate access token after x hours
* - during build, dont cache version.properties, so buildDate is up2date
* -- add swagger
* ? use http://java-websocket.org instead?

## app

* zoom map
* reset game
* BUG: bugfix on orientation (saveInstance, ..)
* ! testing requires some effort (android.jar is just a stub); also how to run regular unit tests??
* BIG: ! black background should only apply to activity (not dialogs, toasts, etc)
* BUG: ! logging doesnt work, SLF4J <= DEBUG doesnt get printed in logcat
* have a look at: https://github.com/vladlichonos/kotlinAndroidLib
* ! audio (roll dices, win/lose, button clicks)
* ! improve game UI (end turn button, player list, better response messages)
* - settings (change audio settings)

# Handbook

* for local startup, execute: `$ gradle :multi:appengineRun`
* for deployment into cloud, execute: `$ gradle :multi:appengineUpdate`

URLs:
* http://localhost:8888/_ah/admin
* http://localhost:8888/version
* http://swirl-engine.appspot.com/version


# Tips, Hints and Notes

* android and gradle: http://stackoverflow.com/questions/23875648/android-studio-gradle-failed-to-complete-gradle-execution
* app engine: https://cloud.google.com/appengine/docs/java/endpoints/getstarted/clients/android/connect_backend