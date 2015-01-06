This is off-spin of the famous round based strategy game "mission risk".
It's implemented in kotlin (a bleeding edge JVM language) using gradle.
Target platform is (FTM) android. JavaScript (web) is in plan, maybe there will be an iOS client as well.

# Handbook

* for local startup, execute: `$ gradle :multi:appengineRun`
* for deployment into cloud, execute: `$ gradle :multi:appengineUpdate`

URLs:
* http://localhost:8888/_ah/admin
* http://localhost:8888/version
* http://swirl-engine.appspot.com/version

## Release Guide

* appengineUpdate


# Tips, Hints and Notes

* android and gradle: http://stackoverflow.com/questions/23875648/android-studio-gradle-failed-to-complete-gradle-execution
* app engine: https://cloud.google.com/appengine/docs/java/endpoints/getstarted/clients/android/connect_backend

* kotlin references
    * forum: https://devnet.jetbrains.com/community/kotlin?view=discussions
    * issue tracker: https://youtrack.jetbrains.com/issues/KT