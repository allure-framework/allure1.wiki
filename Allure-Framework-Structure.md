This page describes internal structure of Allure Framework and is mainly created for developers and contributors. 

## Allure Modules
Allure Framework source code is organized as a standard [Maven](http://maven.apache.org/) multi-module project. Each module is briefly described below.
### Allure-cli
Stores source code of Allure command line tool (Allure CLI). This tool is internally using [Airline](https://github.com/airlift/airline) library for parsing command line arguments and [AllureReportGenerator](https://github.com/allure-framework/allure-core/blob/master/allure-report-data/src/main/java/ru/yandex/qatools/allure/data/AllureReportGenerator.java) class to generate report.

### Allure-e2e
Stores Allure end-to-end tests. The entire report generation lifecycle is tested:
* Fixed input XML files are copied from [allure-results](https://github.com/allure-framework/allure-core/tree/master/allure-model/src/test/resources/allure-results) directory of **allure-model** module.
* Report data in JSON format is generated with the logic from **AllureReportGenerator**.
* Web-server with report face is started and a set of [Selenium WebDriver](http://docs.seleniumhq.org/projects/webdriver/) tests are run.

### Allure-java-annotations
Stores annotations (@Attachment, @Step and so on) to be used in Java-based frameworks such as JUnit and TestNG.

### Allure-java-aspects
Stores the implementation of [AspectJ](http://eclipse.org/aspectj/) aspects. We use aspects for such features as [Steps](Steps) and [Attachments](Attachments) because respective annotations can be present on any method in test code.
 
### Allure-java-commons
Contains core Allure classes such as event definitions, lifecycle entry point, exceptions.

### Allure-junit-adaptor
Contains Allure adapter for JUnit test framework. See respective [page](JUnit) for details.

### Allure-maven-plugin
Contains Allure Maven plugin implementation. See the following [page](Allure-Maven-Plugin) for details.

### Allure-model
Stores utility classes and main [XSD](https://github.com/allure-framework/allure-core/blob/master/allure-model/src/main/resources/allure.xsd) file which is used while generating XML results and when validating such XML coming from outside.
 
### Allure-report-data
Contains the implementation of Java Allure report XML files generator. This generator is then used in [Allure CLI](Allure-Command-Line-Interface), [Allure Jenkins Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Allure+Plugin) ,[Allure Maven Plugin](Allure-Maven-Plugin) and [Allure TeamCity Plugin](https://github.com/allure-framework/allure-teamcity-plugin).

### Allure-report-face
Stores [AngularJs](https://angularjs.org/)-based report user interface.

### Allure-testng-adaptor
Contains Allure adapter for TestNG test framework. See respective [page](TestNG) for details.