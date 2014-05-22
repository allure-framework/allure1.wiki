**Allure Framework** is a flexible, lightweight multi-language framework for writing self-documenting tests, with the ability to store attachments, such as screenshots, logs and so on.

![Allure Dashboard](https://raw.github.com/allure-framework/allure-core/master/allure-dashboard.png)

* [An example report](http://teamcity.qatools.ru/repository/download/allure_core_master_release/.lastSuccessful/index.html#/home)
* [Overview with Screenshots](https://github.com/allure-framework/allure-core/wiki/Overview-with-Screenshots)
* [FAQ and Troubleshooting](https://github.com/allure-framework/allure-core/wiki/FAQ-and-Troubleshooting)
* [Glossary](https://github.com/allure-framework/allure-core/wiki/Glossary)

## Usage
Allure follows the two-step model consisting of two independent steps: **gathering information about tests** and **generating report**.
### Gathering information about tests
During this step all information about running tests is saved to XML files of the fixed format. To do this we provide so-called **adapters** - small libraries which are attached to concrete test framework and know how to extract test information to XML. Please select one of supported test frameworks for more information:
* [JUnit](https://github.com/allure-framework/allure-core/wiki/Getting-started.-JUnit)
* [Karma](https://github.com/allure-framework/allure-core/wiki/Getting-started.-Karma)
* [PyTest](https://github.com/allure-framework/allure-core/wiki/Getting-started.-PyTest)
* [PHPUnit](https://github.com/allure-framework/allure-core/wiki/Getting-started.-PHPUnit)
* [RSpec](https://github.com/allure-framework/allure-core/wiki/Getting-started.-RSpec)
* [ScalaTest](https://github.com/allure-framework/allure-core/wiki/Getting-started.-ScalaTest)
* [TestNG](https://github.com/allure-framework/allure-core/wiki/Getting-started.-TestNG)

### Generating report
Having XML files created by adapter you can easily generate Allure report with one of the following tools:
* Use [Allure Command Line Tool](https://github.com/allure-framework/allure-core/wiki/Allure-Command-Line-Interface) to generate report by running a console command
* Use [Allure Jenkins Plugin](https://github.com/allure-framework/allure-core/wiki/Allure-Jenkins-Plugin) to generate report as [Jenkins](http://jenkins-ci.org/) job artifact
* Use [Allure Maven Plugin](https://github.com/allure-framework/allure-core/wiki/Allure-Maven-Plugin) to generate report during Maven build
* Use [Allure Teamcity Plugin](https://github.com/allure-framework/allure-core/wiki/Allure-TeamCity-Plugin) to generate report as [Teamcity](http://www.jetbrains.com/teamcity/) build artifact

### Advanced features
This section tells about advanced Allure features. For example you can group your tests by stories or features, attach files, distribute assertions over a set of custom steps and so on. All these features are supported by Java test frameworks so we provide only Java examples. Please refer to concrete adapter guide for more details on how it works with the test framework of your choice.
* [Steps](https://github.com/allure-framework/allure-core/wiki/Steps)
* [Attachments](https://github.com/allure-framework/allure-core/wiki/Attachments)
* [Features & Stories](https://github.com/allure-framework/allure-core/wiki/Features-and-Stories) 
* [Parameters](https://github.com/allure-framework/allure-core/wiki/Parameters)

## Development
* [Contributing and Developing](https://github.com/allure-framework/allure-core/wiki/Contributing-and-Developing)
* [Allure Framework Structure](https://github.com/allure-framework/allure-core/wiki/Allure-Framework-Structure)
* [Allure Lifecycle](https://github.com/allure-framework/allure-core/wiki/Allure-Lifecycle)