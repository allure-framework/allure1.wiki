Allure follows [xUnit](http://en.wikipedia.org/wiki/XUnit) testing approach with minor additions.

### behavior-driven development 
A variation on the test-driven development process wherein the focus of the 
tests is to clearly describe the expected behavior of the system under test (SUT).
The emphasis is on Tests as Documentation rather than merely using tests for 
veriﬁ cation. 
Behavior-driven development can be done using traditional members of the 
xUnit family. New “members” of the family, however, have been built speciﬁ -
cally to emphasize the change in focus. They include changes in terminology 788 Glossary
(e.g., “test” becomes “spec”; “ﬁ xture” becomes “context”) and more explicit 
framework support for clarity of the speciﬁ cation.

### feature
A testable unit of functionality that can be built onto the evolving software system. In eXtreme Programming, a user story corresponds roughly to a feature.

### test
A procedure, whether manually executed or automated, that can be used to 
verify that the system under test (SUT) is behaving as expected. Often called a 
test case.

### test case 
Usually a synonym for “test.” In xUnit, it may also refer to a Testcase Class,
which is actually a Test Suite Factory as well as a place to put a set of related 
Test Methods.

### test context 
Everything a system under test (SUT) needs to have in place so that we can exercise the SUT for the purpose of verifying its behavior. For this reason, RSpec
calls the test ﬁ xture (as used in xUnit) a “context.” 
Context: a set fruits with 
 contents = {apple, orange, pear}
Exercise: remove orange from the fruits set
Verify: fruits set contents = {apple, pear}
In this example, the ﬁ xture consists of a single set and is created directly in the 
test. How we choose to construct the ﬁ xture has very far-reaching ramiﬁ cations 
for all aspects of test writing and maintenance.

### test error 
When a test is run, an error that keeps the test from running to completion. The 
error may be explicitly raised or thrown by the system under test (SUT) or by 
the test itself, or it may be thrown by the runtime system (e.g., operating system, 
virtual machine). In general, it is much easier to debug a test error than a test
failure because the cause of the problem tends to be much more local to where 
the test error occurs. Compare with test failure and test success.

### test failure 
When a test is run and the actual outcome does not match the expected outcome. Compare with test error and test success.

### test result 
A test or test suite can be run many times, each time yielding a different test 
result.

### test run 
A test or test suite can be run many times, each time yielding a different test
result. Some commercial test automation tools record the results of each test run 
for prosperity.

### test success 
A situation in which a test is run and all actual outcomes match the expected 
outcomes. Compare with test failure and test error.

### test suite 
A way to name a collection of tests that we want to run together.

### user story (or just story)
The unit of incremental development in eXtreme Programming. We must INVEST 
in good user stories—that is, each user story must be Independent, Negotiable, 
Valuable, Estimatable, Small, and Testable [XP123]. A user story corresponds 
roughly to a “feature” in non-eXtreme Programming terminology and is typically 
decomposed into one or more tasks to be carried out by project team members.
