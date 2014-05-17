In order to use this adapter you need to add a new dependency to your **composer.json** file:
```
{
    "require": {
	    "php": ">=5.4.0",
	    "allure-framework/allure-phpunit": "~1.0"
    }
}
```
Then add Allure test listener in **phpunit.xml** file:
```xml
<listeners>
    <listener class="Yandex\Allure\Adapter\AllureAdapter" file="vendor/allure-framework/allure-phpunit/Yandex/Allure/Adapter/AllureAdapter.php">
        <arguments>
            <string>allure-report-data</string> <!-- XML files output directory -->
            <boolean>true</boolean> <!-- Whether to delete previous results on rerun -->
        </arguments>
    </listener>
</listeners>
```

Then use one of following tools to generate report:
* [Allure Maven Plugin](https://github.com/allure-framework/allure-core/wiki/Allure-Maven-Plugin)
* [Allure Command Line Interface](https://github.com/allure-framework/allure-core/wiki/Allure-Command-Line-Interface)
* [Allure Jenkins Plugin](https://github.com/allure-framework/allure-core/wiki/Allure-Jenkins-Plugin)
* [Allure TeamCity Plugin](https://github.com/allure-framework/allure-core/wiki/Allure-TeamCity-Plugin)

see more at https://github.com/allure-framework/allure-phpunit/