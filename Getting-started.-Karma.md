Install karma-allure-reporter into your project as devDependency
```json
{
  "devDependencies": {
    "karma": "~0.10",
    "karma-allure-reporter": "~1.0.0"
  }
}
```

You can simple do it by:
```bash
npm install karma-allure-reporter --save-dev
```

Allure-reporter has a single config, it's a `reportDir` &mdash; result files location relatively to base dir. By default,
files save right in the base dir.

```js
// karma.conf.js
module.exports = function(config) {
  config.set({
    reporters: ['progress', 'allure'],

    // the default configuration
    allureReport: {
      reportDir: '',
    }
  });
};
```

You can pass list of reporters as a CLI argument too:
```bash
karma start --reporters allure,dots
```

Then use one of following tools to generate report:
* [Allure Maven Plugin](https://github.com/allure-framework/allure-core/wiki/Allure-Maven-Plugin)
* [Allure Command Line Interface](https://github.com/allure-framework/allure-core/wiki/Allure-Command-Line-Interface)
* [Allure Jenkins Plugin](https://github.com/allure-framework/allure-core/wiki/Allure-Jenkins-Plugin)
* [Allure TeamCity Plugin](https://github.com/allure-framework/allure-core/wiki/Allure-TeamCity-Plugin)

see more at https://github.com/allure-framework/karma-allure-reporter/