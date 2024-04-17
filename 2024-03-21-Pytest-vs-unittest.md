# Pytest vs unittest

Discussion on the differences between Pytest and unittest.

team-python [#13](https://github.com/RSE-Sheffield/team-python/issues/13) 

* [Pytest vs. Unittest: Which Is Better? | The PyCharm Blog](https://blog.jetbrains.com/pycharm/2024/03/pytest-vs-unittest/)

> Depends on the teams needs, experience and philosophy


## unittest

[unittest](https://docs.python.org/3/library/unittest.html) claims:
> The unittest unit testing framework was originally inspired by JUnit and has a similar flavor as major unit testing frameworks in other languages. It supports test automation, sharing of setup and shutdown code for tests, aggregation of tests into collections, and independence of the tests from the reporting framework.



## Pytest

Pytest claims:

> The pytest framework makes it easy to write small, readable tests, and can scale to support complex functional testing for applications and libraries.

+ [PyTest : Getting Started](https://docs.pytest.org/en/7.4.x/getting-started.html)

### parameterising

+ [@ns-rse : PyTest Parameterisation](https://blog.nshephard.dev/posts/pytest-param/)
+ [Conditional raising](https://docs.pytest.org/en/7.1.x/example/parametrize.html#parametrizing-conditional-raising)
 - https://stackoverflow.com/questions/235025/why-should-unit-tests-test-only-one-thing
 - https://stackoverflow.com/questions/67552586/pytest-mixing-exception-testing-using-pytest-mark-parametrize


### test fixture

Pytest has [fixtures](https://docs.pytest.org/en/7.1.x/explanation/fixtures.html) which are really useful.

> In testing, a fixture provides a defined, reliable and consistent context for the tests. This could include environment (for example a database configured with known parameters) or content (such as a dataset).
> Fixtures define the steps and data that constitute the arrange phase of a test [...]. In pytest, they are functions you define that serve this purpose. They can also be used to define a test’s act phase; this is a powerful technique for designing more complex tests.

Usage:

+ `@pytest.fixture`
+ Not limited to one fixture per test and fixtures can use other fixtures.
+ Fixtures can be parametrised.

### Plugins

There is a wealth of [plugins for Pytest](https://docs.pytest.org/en/7.1.x/reference/plugin_list.html). Some highlights are.

+ [pytest-benchmark](https://pypi.org/project/pytest-benchmark/) - benchmark your tests.
+ [pytest-mpl](https://pypi.org/project/pytest-mpl/) - test your Matplotlib graphs.
+ [pytest-xdist](https://pypi.org/project/pytest-xdist/) - multithreading of tests suite.
+ [pytest-regtest](https://pypi.org/project/pytest-regtest/) - regression tests for output.
+ [pytest-regressions](https://pypi.org/project/pytest-regressions/) - another regression test framework.
+ [inline-snapshots](https://15r10nk.github.io/inline-snapshot/pytest/#__tabbed_1_3) - is yet another way of performing regression tests.

## test case and test suite

[What is a test suite and test case](https://www.browserstack.com/guide/what-is-test-suite-and-test-case)

+ **Test case** - "_It is a sequence of actions necessary to verify a specific functionality or feature of the software. It specifies the prerequisites, post conditions, steps, and data required for feature verification._"
+ **Test suite** - "_Test suites are the logical grouping or collection of test cases to run a single job with different test scenarios._"


## test runner

https://www.devopsschool.com/blog/python-test-runners-to-improve-test-performance/
> A test runner in Python is a tool that is used to discover, execute, and report on the results of unit tests. Test runners are typically used in conjunction with a testing framework, such as unittest or Pytest.


+ [How to use unittest-based tests with pytest](https://docs.pytest.org/en/7.1.x/how-to/unittest.html)


## Links

### Bite Code

[Bite Code!](https://www.bitecode.dev/) is a blog focused on Python and has the following series of articles on testing.

+ [Testing with Python (part 1): the basics](https://www.bitecode.dev/p/testing-with-python-part-1-the-basics)
+ [Testing with Python (part 2): moving to pytest](https://www.bitecode.dev/p/testing-with-python-part-2-moving)

