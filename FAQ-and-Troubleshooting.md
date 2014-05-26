## I see nothing when opening report page in my browser
That means that report data failed to load. Possible solutions:
 * If you're opening file from local drive ensure that you have a web server installed (**file://** URLs are not supported)
 * If you get 404 error from remote server then check logs in order to verify that report was build successfully
 * If you still experience problems please [email](mailto:allure@yandex-team.ru) us **Debug** section contents and we'll help you to resolve the problem
 * If your test framework is JUnit - check that you're using version 4. Allure is incompatible with version 3 of JUnit and that's why nothing no data is gathered from tests.