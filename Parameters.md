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

**Note that the initializations of constant fields (static final fields where the initializer is a constant string object or primitive value) are not join points, since Java requires their references to be inlined.**