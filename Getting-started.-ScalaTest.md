Simply add the following dependency to build.sbt:
```scala
libraryDependencies += "ru.yandex.qatools.allure" % "allure-scalatest_2.10" % "1.3.8-SNAPSHOT"
```

Then attach **AllureReporter** in build.sbt:
```scala
testOptions in Test ++= Seq(
    Tests.Argument(TestFrameworks.ScalaTest, "-oD"),
    Tests.Argument(TestFrameworks.ScalaTest, "-C", "ru.yandex.qatools.allure.scalatest.AllureReporter")
)
```

see more at https://github.com/allure-framework/allure-scalatest