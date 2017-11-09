# Test methods
Test methods are annotated with `@Test`. Methods annotated with `@Test` that **happen to return a value will be ignored**, unless you set `allow-return-values` to `true` in your `testng.xml`.

    `<suite allow-return-values="true"> `
    `or`
    `<test allow-return-values="true">`
# Test groups
Groups are specified in your `testng.xml` file and can be found either under the `<test>` or `<suite>` tag. Groups specified in the `<suite>` tag apply to all the `<test>` tags underneath. Note that groups are accumulative in these tags, ie. if you specify group "a" in <suite> and "b" in <test>, then both "a" and "b" will be included.

Example 1:
It is quite common to have at least two categories of tests:

* Check-in tests.  These tests should be run before you submit new code.  They should typically be fast and just make sure no basic functionality was broken.  
* Functional tests.  These tests should cover all the functionalities of your software and be run at least once a day, although ideally you would want to run them continuously.

Typically, check-in tests are a subset of functional tests. For example, **_you could structure your test by saying that your entire test class belongs to the "`functest`" group, and additionally that a couple of methods belong to the group "`checkintest`":_**

    `public class Test1 {`
      `@Test(groups = { "functest", "checkintest" })`
          `public void testMethod1() {`
      `}`
      `@Test(groups = {"functest", "checkintest"} )`
          `public void testMethod2() {`
      `}`
      `@Test(groups = { "functest" })`
          `public void testMethod3() {`
      `}`
    `}`

Invoking TestNG with

    `<test name="Test1">`
      `<groups>`
        `<run>`
          `<include name="functest"/>`
        `</run>`
      `</groups>`
      `<classes>`
        `<class name="example1.Test1"/>`
      `</classes>`
    `</test>`

will run all the test methods in that classes, while invoking it with `checkintest` will only run `testMethod1()` and `testMethod2()`.

Example 2:
Using regular expressions this time.  Assume that some of your test methods should not be run on Linux, your test would look like:

    `@Test`
    `public class Test1 {`
      `@Test(groups = { "windows.checkintest" })`
      `public void testWindowsOnly() {`
      `}`
      `@Test(groups = {"linux.checkintest"} )`
      `public void testLinuxOnly() {`
      `}`
       `@Test(groups = { "windows.functest" )`
      `public void testWindowsToo() {`
      `}`
    `}`

You could use the following testng.xml to launch only the Windows methods:

    `<test name="Test1">`
      `<groups>`
        `<run>`
          `<include name="windows.*"/>`
        `</run>`
      `</groups>`
      `<classes>`
        `<class name="example1.Test1"/>`
      `</classes>`
    `</test>`


