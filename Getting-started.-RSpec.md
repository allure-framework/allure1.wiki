Add the dependency to your Gemfile

```ruby
 gem 'allure-rspec'
```

And then include it in your spec_helper.rb:

```ruby
    RSpec.configure do |c|
      c.include AllureRSpec::Adaptor
    end
```

Then use one of following tools to generate report:
* [Allure Maven Plugin](https://github.com/allure-framework/allure-core/wiki/Allure-Maven-Plugin)
* [Allure Command Line Interface](https://github.com/allure-framework/allure-core/wiki/Allure-Command-Line-Interface)
* [Allure Jenkins Plugin](https://github.com/allure-framework/allure-core/wiki/Allure-Jenkins-Plugin)
* [Allure TeamCity Plugin](https://github.com/allure-framework/allure-core/wiki/Allure-TeamCity-Plugin)

see more at https://github.com/allure-framework/allure-rspec/