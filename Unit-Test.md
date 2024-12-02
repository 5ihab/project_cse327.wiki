# Unit Testing Framework

* [Python's 'unittest'- library](https://docs.python.org/3/library/unittest.html)

# Overview

* The unittest library enables developers to create, organize, and execute tests. It provides several essential components, including test cases, test suites, and test runners, making it easy to test individual units of code or entire systems. Its functionality includes setup and teardown methods, assertions, and test discovery.

# Test Fixture

* A test fixture is a setup designed to establish the environment required for a test to run. It ensures that tests run in a consistent and isolated manner by initializing and cleaning up resources before and after each test.

# Test Case

* A test case represents the smallest unit of testing. In unittest, a test case is created by subclassing unittest.TestCase. Each method in the subclass that starts with test is treated as an individual test.

# Test Suit

* A test suite is a collection of test cases or other test suites. It allows developers to group tests logically, enabling the execution of related tests together.

* `suite = unittest.TestSuite()
suite.addTest(MyTestCase('test_method'))
`