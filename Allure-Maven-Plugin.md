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

**NOTE:** you need to define ${allure.version} property in your *pom.xml*

### Configuration
Allure maven plugin accepts configurations for **outputDirectory** and **allureResultsDirectory**. You can follow the example below to set the plugin outputDirectory to */path/to/generated/report* and allure results directory to */path/to/XML*:

```xml
<reporting>
    <plugins>
        <plugin>
            <groupId>ru.yandex.qatools.allure</groupId>
            <artifactId>allure-maven-plugin</artifactId>
            <version>${allure.version}</version>
            <configuration>
                <outputDirectory>/path/to/generated/report</outputDirectory>
                <allureResultsDirectory>/path/to/XML</allureResultsDirectory>    
            </configuration>  
        </plugin>
    </plugins>
</reporting>
```