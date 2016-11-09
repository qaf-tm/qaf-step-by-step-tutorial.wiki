# Exercise 3 Run Your First Test

In this Exercise, we will do required run configuration and run the test on chrome browser.

## Configure your run 

### Download ChormeDriver
You can download it from [here](https://sites.google.com/a/chromium.org/chromedriver/downloads)
### Set Application properties

open `application.properties` file and set following properties

``` properties
env.baseurl=http://www.google.com/
driver.name=chromeDriver
webdriver.chrome.driver=<location_of_chromedriver>

```

### Create XML Configuration file
Create/open `testrun_config.xml` under config directory
#### Configuration file to run BDD tests

``` xml

<suite name="QAF Example" verbose="0">
	<test name="BDD Test">
		<classes>
			<class name="com.qmetry.qaf.automation.step.client.text.BDDTestFactory" />
		</classes>
	</test>
</suite>
```
#### Configuration file to run Java tests


``` xml

<suite name="QAF Example" verbose="0">
	<test name="JAVA Test">
		<packages>
			<package name="qaf.example.tests" />
		</packages>
	</test>
</suite>
```
## Run your test
Right click build.xml and run as ant build. You also can right click xml configuration file and run as 'TestNG Suite'

## See Report

Open `dashboard.htm` in Firefox.

## References
  1. [List of properties](https://qmetry.github.io/qaf/latest/properties_list.html)
  2. [Setting Properies](https://qmetry.github.io/qaf/latest/different_ways_of_providing_prop.html)
  3. [How to use driver](https://qmetry.github.io/qaf/latest/how_to_use_driver.html)
  4. [QAF Reporting](https://qmetry.github.io/qaf/latest/qaf_reporting.html)
  5. [XML configuration file](http://testng.org/doc/documentation-main.html#testng-xml)