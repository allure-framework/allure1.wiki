**Parameter** is any value describing your test environment or current test case. For example, parameter can store either things that don't change during all tests - test stand address or something that changes from test case to test case - test page URL.

Adding parameters in Java looks like:
```java
public class TestClass {
    ...
    @Parameter("My Param")
    private String myParameter;
    ...
}
```
Any value assigned to such field will be shown in report.