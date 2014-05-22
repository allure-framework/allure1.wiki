## Intro

All members of the xUnit family implement a basic set of features. They all 
provide a way to perform the following tasks: 
* Specify a test as a Test Method
* Specify the expected results within the test method in the form of calls 
to Assertion Methods
* Aggregate the tests into test suites that can be run as a single operation
* Run one or more tests to get a report on the results of the test run

This is enough for unit testing. But it isn't for other testing levels such as Integration testing or System testing (end-to-end testing). For example end-to-end tests can be last several hours and it's rather difficult to analyze their execution.

Allure can provide supplementary information about test execution and was initially designed to be used not only by test developers but also by project managers and so on.