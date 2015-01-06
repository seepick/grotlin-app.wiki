
* !!! find a product name!!!
* !! unify logging. logback vs log4j2? slf4j for android (for appengine its solved locally, how about prod env?)
* ! use a custom (vnd) accept type (instead of application/version) to support versioning
* ? gauge vs jbehave vs ... bdd?

## multi

* bean validation (BUG)
   * java.lang.NoClassDefFoundError: Could not initialize class com.google.apphosting.runtime.security.shared.stub.javax.naming.InitialContext
   at org.jboss.resteasy.plugins.validation.AbstractValidatorContextResolver.getValidatorFactory(AbstractValidatorContextResolver.java:50)
* ! hacky hack gradle filter resources: build.dependsOn filterSwirlConfig
* - invalidate access token after x hours
* - during build, dont cache version.properties, so buildDate is up2date
* -- add swagger
* ? use http://java-websocket.org instead?

## app

* BUG: bugfix on orientation (saveInstance, ..)
* ! testing requires some effort (android.jar is just a stub); also how to run regular unit tests??
* BIG: ! black background should only apply to activity (not dialogs, toasts, etc)
* BUG: ! logging doesnt work, SLF4J <= DEBUG doesnt get printed in logcat
* have a look at: https://github.com/vladlichonos/kotlinAndroidLib
