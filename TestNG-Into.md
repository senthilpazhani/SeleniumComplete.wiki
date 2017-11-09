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
