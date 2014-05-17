Allows to generate Allure report using XML input data. To use the plugin simply add its as dependency to reporting section of your pom.xml file:

```xml
<reporting>
    <plugins>
        <plugin>
            <groupId>ru.yandex.qatools.allure</groupId>
            <artifactId>allure-maven-plugin</artifactId>
            <version>${allure.version}</version>
        </plugin>
    </plugins>
</reporting>
```
