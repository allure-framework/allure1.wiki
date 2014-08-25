This page describes internal details of Allure adapters developments process and is mainly aimed to developers and contributors. 

## Adapter Development Considerations

### Two layer approach
With existing diversity of mainstream programming languages and test frameworks it's very important to follow the same approach when implementing Allure adapters. That's why we're sure that any implementation of Allure adapter for any test framework and any programming language should consist of two main layers:
* **Language API**. Should contain an implementation of core Allure events and logic which saves information about test events to XML (see events list below). Language API should be implemented once for every programming language.
* **Test framework API**. Should contain logic which handles events of concrete test framework and maps them to generic Allure events.
Right now this approach is used with Java-based test frameworks. We already provide events API in [allure-java-commons](https://github.com/allure-framework/allure-core/tree/master/allure-java-commons) module and simply use it in such adapters as [JUnit](https://github.com/allure-framework/allure-core/tree/master/allure-junit-adaptor) and [TestNG](https://github.com/allure-framework/allure-core/tree/master/allure-junit-adaptor) adapters. This is why adapter modules only contain framework-specific code.

### Output files conventions
* Every XML file should be named like the following: **{UUID}-testsuite.xml**, where **{UUID}** is a [universally unique identifier](http://en.wikipedia.org/wiki/Uuid).
* Every XML files should be valid when checked with [Allure schema](https://github.com/allure-framework/allure-core/blob/master/allure-model/src/main/resources/allure.xsd).
* Allure adapter output result should store not only XML files with information about tests but also copies of all attached files.
* Every [attachment](https://github.com/allure-framework/allure-core/wiki/Glossary#attachment) file should be like the following: **{HASH-SUM}-attachment.{EXT}**, where **{HASH-SUM}** is file contents cryptographic hash sum (e.g. [MD5](http://en.wikipedia.org/wiki/MD5), [SHA1](http://en.wikipedia.org/wiki/SHA1), [Whirlpool](http://en.wikipedia.org/wiki/Whirlpool_%28cryptography%29) and so on), **{EXT}** - file extension corresponding to the [MIME type](http://en.wikipedia.org/wiki/MIME) in XML file. We require cryptographic hash sums in order to avoid storing files with duplicate content. 

## Allure Events
The implementation of Allure events for Java is located in [events directory](https://github.com/allure-framework/allure-core/tree/master/allure-java-adaptor-api/src/main/java/ru/yandex/qatools/allure/events).

### AddParameterEvent
Notifies about [parameter](https://github.com/allure-framework/allure-core/wiki/Glossary#parameter) passed to [test](https://github.com/allure-framework/allure-core/wiki/Glossary#test) (name and value).

### MakeAttachmentEvent
Notifies about new [attachment](https://github.com/allure-framework/allure-core/wiki/Glossary#attachment) (attachment byte stream, name and MIME type).

### RemoveAttachmentsEvent
Notifies about removed [attachments](https://github.com/allure-framework/allure-core/wiki/Glossary#attachment). For example you can remove screenshot taken during the test run when the test passes.

### StepCanceledEvent
Notify about canceled [steps](https://github.com/allure-framework/allure-core/wiki/Glossary#step). For example when one step depends on another and it fails we mark the first one as canceled.

### StepFailureEvent
Notify about failed [steps](https://github.com/allure-framework/allure-core/wiki/Glossary#step). That means that one or more of assertions in the step were false.
 
### StepFinishedEvent
Notify that [step](https://github.com/allure-framework/allure-core/wiki/Glossary#step) execution was finished. Mainly used to save timestamp.

### StepStartedEvent
Notify that [step](https://github.com/allure-framework/allure-core/wiki/Glossary#step) execution was started. Mainly used to save timestamp.

### TestCaseCanceledEvent
The same as **StepCanceledEvent** but for [test cases](https://github.com/allure-framework/allure-core/wiki/Glossary#test-case).

### TestCaseFinishedEvent
The same as **StepFinishedEvent** but for [test cases](https://github.com/allure-framework/allure-core/wiki/Glossary#test-case).

### TestCasePendingEvent
Notify about test case explicitly marked as ignored or not implemented. Suitable for tests having no assertions (risky tests). 

### TestCaseStartedEvent
The same as **StepStartedEvent** but for [test cases](https://github.com/allure-framework/allure-core/wiki/Glossary#test-case).

### TestSuiteFinishedEvent
The same as **StepFinishedEvent** but for [test suites](https://github.com/allure-framework/allure-core/wiki/Glossary#test-suite).

### TestSuiteStartedEvent
The same as **StepStartedEvent** but for [test suites](https://github.com/allure-framework/allure-core/wiki/Glossary#test-suite).
