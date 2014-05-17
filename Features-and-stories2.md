You can group test results by features and stories (BDD-like)

### Java

In order to group your tests by **features** and **stories** simply annotate test suite or test case with **@Features** or **@Stories** annotations. Each of these annotations can take either one string or a string array because one test case can relate to several features or stories:
```java
@Features("My Feature")
@Stories({"Story1", "Story2"})
@Test
public void myTest() {
    ...
}
```