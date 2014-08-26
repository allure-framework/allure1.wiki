[Steps](https://github.com/allure-framework/allure-core/wiki/Glossary#test-step) are any actions which constitute testing scenario. Steps can be used in different testing scenarios. They can be parametrized, can do some checks, can have nested steps and create attachments. Each step has a name.

In order to define steps in Java code you need to annotate respective methods with **@Step** annotation. When not specified step name equals to annotated method name converted to human readable format. To define explicit step name:
```java
@Step("Open '{0}' page.")
public void openPageByAddress(String pageAddress) {
     ...
 }
```
## Placeholders
Step names support the following placeholders:
* **{N}** where N is a zero-based positive integer will be replaced by Nth method argument value (0 corresponds to first argument, 1 to the second, etc.). See example above.
* **{method}** will be replaced by annotated method name e.g. **openPageByAddress**