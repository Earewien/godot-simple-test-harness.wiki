To write efficient tests, one needs to understand of a test case is instanciated, what is its life cycle, what it can offers. This section will deal with those subjects.

- [What is a test case ?](#what-is-a-test-case-what-is-testcase-)
- [`TestCase` structure and lifecycle](#testcase-structure-and-lifecycle)

# What is a test case. What is `TestCase` ?

In **STH**, a test case is a set of tested functionnalities. Those functionnalities share some aspects (functional aspects, technical aspects), thus they are grouped into the same test case.

A test case is represented by the `TestCase` class. This class offers : 
- Methods that takes part of the test case lifecycle. Those methods can be redefined to customize test behavior,
- Assertion framework access. A bunch of methods are available in all test cases ; those methods are called assertions, and allow to test specific things depending on the context. Most method names will begin with the `assert_that` prefix, or `await_for` depending of the required type of assertion. **Those methods should never be redefined !**

To create a test case, you simply have to create a GDScript file, that extends `TestCase`. 🎉 That's it !

# `TestCase` structure and lifecycle

