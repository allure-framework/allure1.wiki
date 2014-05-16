To generate allure test results: (using *entry point* if enabled)
~~~Python
 py.test --alluredir [path_to_report_dir]
 # WARNING [path_to_report_dir] will be purged at first run
~~~

Then use one of following tools to generate report:
* [Allure Maven Plugin](https://github.com/allure-framework/allure-core/wiki/Allure-Maven-Plugin)
* [Allure Command Line Interface](https://github.com/allure-framework/allure-core/wiki/Allure-Command-Line-Interface)
* [Allure Jenkins Plugin](https://github.com/allure-framework/allure-core/wiki/Allure-Jenkins-Plugin)
* [Allure TeamCity Plugin](https://github.com/allure-framework/allure-core/wiki/Allure-TeamCity-Plugin)

see more at https://github.com/allure-framework/allure-python/