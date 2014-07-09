In the new version we made a lot of changes and realized some your feature requests. By the way we have changed some APIs and you need to update some of your code while upgrading to new allure version

### Cases with @Ignore now have status `PENDING`

For your convenience we split `skipped` tests for two groups - not implemented and cancelled. 

### Change `allure.properties` filename 

First of all, we changed a filename. `allure.report.properties` is now named as `allure.properties`. 
And you can use many new options which are described in [that class](https://github.com/allure-framework/allure-core/blob/master/allure-model/src/main/java/ru/yandex/qatools/allure/config/AllureConfig.java)

### Change attachments mechanism

Now you should use `@Attachment` annotation instead of `@Attach`. Then change the method signature, you should return `bytes[]` instead of `File`

Before: 
```java
    @Attach(name = "Page Screenshot", type = AttachmentType.PNG)
    public File makeScreenshot() {
        return ((TakesScreenshot) driver).getScreenshotAs(OutputType.FILE);
    }
```

After:
```java
    @Attachment(name = "Page screenshot", type = "image/png")
    public byte[] makeScreenshot() {
        return ((TakesScreenshot) driver).getScreenshotAs(OutputType.BYTES);
    }
```

Argument `type` now is optional, you can omit it, in that case we can detect attachment type by ourselves

## Allure CLI modifications
* Removed **generate** command
* Fixed issue with not copied report face when running on Windows