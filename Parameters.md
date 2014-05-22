Parameters - any your test environment. Such as JDK version for TestRun, test stand address for TestSuite and WebDriver for TestCase.

Adding parameters in Java looks like:
```java
public void myTest() {
    ...
    Allure.LIFECYCLE.fire(new AddParameterEvent("some_name", "some_value"));
    ...
}
```