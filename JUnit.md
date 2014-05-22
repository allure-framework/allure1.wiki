Allure report can be generated for any JUnit test. In order to get test results you need:

* Add AllureRunListener to JUnit
* Add AspectJ Weaver and respective properties
* Run tests

## Maven

See example project: https://github.com/allure-framework/allure-junit-example

## Ant

Right now using Allure with Ant is not possible because [RunListener](http://junit.sourceforge.net/javadoc/org/junit/runner/notification/RunListener.html) that we provide is only supported in JUnit 4 whereas even the latest version of Ant requires the implementation of JUnit 3 specific interfaces.