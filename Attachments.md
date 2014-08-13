 A file with additional information captured during a test such as log, screenshot, log file, dump, server response and so on. When some test fails attachments help to understand the reason of failure faster.

An attachment in Java code is simply a method annotated with **@Attachment** returns either String or byte array which should be added to report:
```java
@Attachment
public String performedActions(ActionSequence actionSequence) {
    return actionSequence.toString();
}

@Attachment(name = "Page screenshot", type = "image/png")
public byte[] saveScreenshot(byte[] screenShot) {
    return screenShot;
}
```

### Clear attachments on successful case result  
You can set system property `allure.report.remove.attachments` to some regexp and Allure will clear any attachment, witch name matches to this regular expression.

For example - your test save a lot of screenshots, but you don't want to see them in successful cases. Then, you set system property `allure.report.remove.attachments=.*\.png` and all attachments with ext `png` will be removed. When in failed cases they still present.

Also, you can put file named `allure.properties` in your classpath with same property and Allure read this value and use it by default.  
>More properties can be found in class [AllureConfig](https://github.com/allure-framework/allure-core/blob/master/allure-model/src/main/java/ru/yandex/qatools/allure/config/AllureConfig.java)