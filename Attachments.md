An [attachment](https://github.com/allure-framework/allure-core/wiki/Glossary#attachment) in Java code is simply a method annotated with **@Attachment** returns either String or byte array which should be added to report:
```java
@Attachment
public String performedActions(ActionSequence actionSequence) {
    return actionSequence.toString();
}

@Attachment(value = "Page screenshot", type = "image/png")
public byte[] saveScreenshot(byte[] screenShot) {
    return screenShot;
}
```

## Removing attachments for passed test cases
In order to economize free disk space you can remove attachments if corresponding test case passed. This is done  `allure.report.remove.attachments` system property. Simply set this property somewhere in tests code to PCRE regular expression and Allure will remove any attachment which name matches this regular expression. For example if your test saves a lot of PNG screenshots and you don't want to store them for passed cases - set system property `allure.report.remove.attachments=.*\.png`. To apply this setting globally you can put file named `allure.properties` in your classpath. See [AllureConfig](https://github.com/allure-framework/allure-core/blob/master/allure-model/src/main/java/ru/yandex/qatools/allure/config/AllureConfig.java) for existing properties list.

## Placeholders
Attachment name supports the same placeholders like [steps](https://github.com/allure-framework/allure-core/wiki/Steps#placeholders) do.