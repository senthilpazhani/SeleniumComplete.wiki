## Introduction
TestNG is a testing framework designed to simplify a broad range of testing needs.

### Writing a test is typically a three-step process:
* Write the business logic of your test and insert TestNG annotations in your code.
* Add the information about your test (e.g. the class name, the groups you wish to run, etc...) in a testng.xml file or in build.xml.
* Run TestNG.

### Concepts:
* A **suite** is represented by one XML file. It can contain one or more tests and is defined by the <suite> tag.
* A **test** is represented by <test> and can contain one or more TestNG classes.
* A **TestNG class** is a Java class that contains at least one TestNG annotation. It is represented by the <class> tag and can contain one or more test methods.
* A **test method** is a Java method annotated by @Test in your source.

## Annotations
Configuration information for a TestNG class:
* **@BeforeSuite**: The annotated method will be run **before all tests in this suite** have run.
* **@AfterSuite**: The annotated method will be run **after all tests in this suite** have run.
* **@BeforeTest**: The annotated method will be run **before any test method belonging to the classes inside the <test> tag** is run.
* **@AfterTest**: The annotated method will be run **after all the test methods belonging to the classes inside the <test> tag** have run.
* **@BeforeGroups**: The list of groups that this configuration method will run before. This method is guaranteed to run shortly **before the first test method that belongs to any of these groups** is invoked.
* **@AfterGroups**: The list of groups that this configuration method will run after. This method is guaranteed to run shortly **after the last test method that belongs to any of these groups** is invoked.
* **@BeforeClass**: The annotated method will be run **before the first test method in the current class** is invoked.
* **@AfterClass**: The annotated method will be run **after all the test methods in the current class** have been run.
* **@BeforeMethod**: The annotated method will be run **before each test method**.
* **@AfterMethod**: The annotated method will be run **after each test method**.

   **Properties**:
   1. **alwaysRun**: For before methods (beforeSuite, beforeTest, beforeTestClass and beforeTestMethod, but not beforeGroups): If set to true, this configuration method will be run regardless of what groups it belongs to. For after methods (afterSuite, afterClass, ...): If set to true, this configuration method will be run even if one or more methods invoked previously failed or was skipped.
   2. **dependsOnGroups**: The list of groups this method depends on
   3. **dependsOnMethods**: The list of methods this method depends on
   4. **enabled**: Whether methods on this class/method are enabled
   5. **groups**: The list of groups this class/method belongs to
   6. **inheritGroups**: If true, this method will belong to groups specified in the @Test annotation at the class level
* **@DataProvider**: Marks a method as supplying data for a test method. The annotated method must return an Object[][] where each Object[] can be assigned the parameter list of the test method. The @Test method that wants to receive data from this DataProvider needs to use a dataProvider name equals to the name of this annotation.

   **Properties**:
   1. **name**: The name of this data provider. If it's not supplied, the name of this data provider will automatically be set to the name of the method.
   2. **parallel**: If set to true, tests generated using this data provider are run in parallel. Default value is false
* **@Factory**: Marks a method as a factory that returns objects that will be used by TestNG as Test classes. The method must return Object[].
* **@Listeners**: Defines listeners on a test class.

   **Properties**:
   1. **value**: An array of classes that extend org.testng.ITestNGListener.
* **@Parameters**: Describes how to pass parameters to a @Test method.

   **Properties**:
   1. **value**: The list of variables used to fill the parameters of this method.
* **@Test**: Marks a class or a method as part of the test.
    
  **Properties**:
  1. **alwaysRun**: If set to true, this test method will always be run even if it depends on a method that failed.
  2. **dataProvider**: The name of the data provider for this test method.
  3. **dataProviderClass**: The class where to look for the data provider. If not specified, the data provider will be looked on the class of the current test method or one of its base classes. If this attribute is specified, the data provider method needs to be static on the specified class.
  4. **dependsOnGroups**: The list of groups this method depends on.
  5. **dependsOnMethods**: The list of methods this method depends on.
  6. **description**: The description for this method.
  7. **enabled**: Whether methods on this class/method are enabled.
  8. **expectedExceptions**:	The list of exceptions that a test method is expected to throw. If no exception or a different than one on this list is thrown, this test will be marked a failure.
  9. **groups**: The list of groups this class/method belongs to.
  10. **invocationCount**: The number of times this method should be invoked.
  11. **invocationTimeOut**: The maximum number of milliseconds this test should take for the cumulated time of all the invocationcounts. This attribute will be ignored if invocationCount is not specified.
  12. **priority**: The priority for this test method. Lower priorities will be scheduled first.
  13. **successPercentage**: The percentage of success expected from this method
  14. **singleThreaded**: If set to true, all the methods on this test class are guaranteed to run in the same thread, even if the tests are currently being run with parallel="methods". This attribute can only be used at the class level and it will be ignored if used at the method level. Note: this attribute used to be called sequential (now deprecated).
  15. **timeOut**: The maximum number of milliseconds this test should take.
  16. **threadPoolSize**: The size of the thread pool for this method. The method will be invoked from multiple threads as specified by invocationCount.  Note: this attribute is ignored if **invocationCount** is not specified



