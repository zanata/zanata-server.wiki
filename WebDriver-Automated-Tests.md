# **IMPORTANT: Zanata's wiki has moved to https://github.com/zanata/zanata-platform/wiki**
**New link: https://github.com/zanata/zanata-platform/wiki/WebDriver-Automated-Tests**
***

You can see examples under functional-test module.

##### What is Selenium Web Driver?
[Introduction](http://docs.seleniumhq.org/projects/webdriver/)

##### Why do we use it?
WebDriver is a great solution to write and maintain test code. It integrates well into maven build life cycle.
You can find more information [here](http://docs.seleniumhq.org/docs/03_webdriver.jsp).

### How to run it
Functional tests assume a zanata-{version}.war exists in server/zanata-war/target. So assuming you are at zanata server module top level folder:

    $ls -d */
    functional-test/  zanata-dist/  zanata-model/  zanata-war/
    $mvn clean package -Pchromefirefox -DskipTests
    ... BUILD SUCCESS
    $find zanata-war/target -type f -name "zanata*.war"
    zanata-war/target/zanata-{version}.war

**-Pchromefirefox** builds GWT code to work with both. **-Pfirefox** will only build to work with firefox. **-Pchrome** will build for chrome only.

**-DskipTests** skip all unit tests for faster build time :)

    $cd functional-test
    $mvn verify -Dfunctional-test $arguments

You will then watch chrome/firefox pop up and the magic happen - assuming the environment is set up correctly.

### Command line arguments

All the command line arguments you can change when running functional-test can be found in functional-test/pom.xml

### Running in a nested X server

**-Dwebdriver.display=$display** will run the test browser in the targeted display. This is often favourable to having a window pop up that will interrupt your work and possibly cause failures in the test.

    Xnest :1 -ac &
    icewm --display=:1 &
    mvn verify -Dfunctional-test -Dwebdriver.display=:1

### Using the test Categories
The tests are assigned to a ${Category}TestSuite, i.e. **BasicAcceptance**, **Detailed** and **Unstable** TestSuite. Running:

    mvn verify -Dfunctional-test -Dinclude.test.patterns="**/BasicAcceptanceTestSuite.java"

will execute the tests that make up the pull request validation suite.

### Selecting a browser

Firefox may occasionally hang at random, for some users. Chrome seems to run better and faster.
But unlike firefox, chrome requires a [chromedriver](http://code.google.com/p/selenium/wiki/ChromeDriver) in your system. You can download one (match your chrome version) from [here](http://code.google.com/p/chromedriver/downloads/list).

    $cd zanata-war
    $mvn clean package -Pchrome -DskipTests
    $cd ../functional-test
    $mvn verify -Dfunctional-test -Dwebdriver.type=chrome -Dwebdriver.chrome.driver=/path/to/chromedriver -Dwebdriver.chrome.bin=/path/to/google-chrome

### How to run individual test in my IDE

This assumes you have a **zanata-{version}.war** already build and you are currently under **functional-test** folder.

    $mvn integration-test -Dfunctional-test -Dcargo.wait
    $ ...
    $[INFO] Press Ctrl-C to stop the container...

Now JBoss is running and Zanata is deployed. You can now run tests in IDE.

### Structure of Zanata server/functional-test module
Under *[functional-test/src](https://github.com/zanata/zanata-server/tree/master/functional-test)/(test|main)/java/org/zanata/*
#### [page](https://github.com/zanata/zanata-server/tree/master/functional-test/src/main/java/org/zanata/page)/(Section)/(PageName)Page.java
The WebDriver mapped page objects.  These represent a page in the Zanata application, with locators and "actions" one would take on said page.  For example, clickSaveButton().
#### [workflow](https://github.com/zanata/zanata-server/tree/master/functional-test/src/main/java/org/zanata/workflow)/(WorkflowName)Workflow.java
These map to actual Zanata workflows. It encapsulates common user interactions, such as logging in, creating a project etc.
#### [page/WebDriverFactory.java](https://github.com/zanata/zanata-server/blob/master/functional-test/src/main/java/org/zanata/page/WebDriverFactory.java)
This is the factory class to create a singleton WebDriver instance to use. It will read in a properties file and based on the value it will create different driver (i.e. firefox, chrome, etc).
#### [feature/testharness/TestPlan.java](https://github.com/zanata/zanata-server/blob/master/functional-test/src/test/java/org/zanata/feature/testharness/TestPlan.java)
The Test Plan. Any test to be run by Zanata CI needs to be listed in this file.  Try to keep this in the same folder order as listed alphabetically.
#### [feature/testharness/](https://github.com/zanata/zanata-server/tree/master/functional-test/src/test/java/org/zanata/feature/testharness)(SuiteName)TestSuite.java
Test suite Categories, e.g. BasicAcceptance, for categorised test execution
#### [feature](https://github.com/zanata/zanata-server/tree/master/functional-test/src/test/java/org/zanata/feature)/(Section)/*Test.java
The files run by junit runners using WebDriver to perform our automated tests, e.g. [feature/account/RegisterTest.java](https://github.com/zanata/zanata-server/blob/master/functional-test/src/test/java/org/zanata/feature/account/RegisterTest.java).
#### Other bits
##### [src/test/resources/setup.properties](https://github.com/zanata/zanata-server/blob/master/functional-test/src/test/resources/setup.properties)
This file is the properties file being used in WebDriverFactory. It will be filtered by maven.
##### [src/test/resources/zanata-user-config/](https://github.com/zanata/zanata-server/tree/master/functional-test/src/test/resources/zanata-user-config)*.ini
Zanata config file used by tests. It will be filtered by maven.
##### [sample-projects](https://github.com/zanata/zanata-server/tree/master/functional-test/sample-projects)
Sample projects that are used to test zanata client server interaction. zanata.xml and pom.xml will be filtered by maven.
##### [src/test/resources/](https://github.com/zanata/zanata-server/tree/master/functional-test/src/test/resources)
Everything else under this are test data documents, or files needed to set up a JBoss EAP6(AS7) instance for Zanata. See pom.xml under cargo maven plugin.
