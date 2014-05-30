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