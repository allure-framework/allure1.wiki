[Parameter](https://github.com/allure-framework/allure-core/wiki/Glossary#parameter) is any value describing your test environment or current test case. For example, parameter can store things that don't change during all tests - test stand address or something that changes from test case to test case - test page URL.

Adding parameters in Java looks like (see https://github.com/allure-framework/allure-core/pull/286):
```java
public class TestClass {
    ...
    @Parameter("My Param")
    private String myParameter;
    ...
}
```
Any value assigned to such field will be shown in report.

**Note:** constant fields (static final) with String or primitive (int, float, long, etc.) value type don't work with @Parameter annotation because of Java implementation particularities.