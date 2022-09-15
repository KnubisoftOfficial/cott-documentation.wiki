

# Scenario Collecting

* Each test scenario has its own status, which is processed during assembly to run test scenarios 

## Scenario statuses:

```xml
<active="true">
<active="false">
<onlyThis="true">
<variations="name">
```


***


```xml
<active="true">
```
* Status of an active scenario
* Every new test scenario has `active=""true"` status by default
* Not required to be marked

![activeTrue.png](https://github.com/Gibiscus/wiki/blob/main/activeTrue.png)

------------

```xml
<active="false">
```

* Status of an inactive scenario
* Test scenario with status `<active="false">` will not run during the assembly

![activeFalse.png](https://github.com/Gibiscus/wiki/blob/main/activeFalse.png)

------------

```xml
<onlyThis="true">
```
* Status of an active scenario
* If the scenario status is `<onlyThis="true">` - only this scenario will run regardless of the activity of other test scenarios
* It is possible to assign this status to several test scenarios for selective launch

![onlyThisTrue.png](https://github.com/Gibiscus/wiki/blob/main/onlyThisTrue.png)

------------

```xml
<variations="">
```

* Status of variations
* `<variations="">` is a status indicating that this scenario uses csv - variations 

> * Assigned in addition to the above statuses:


![variations_status.png](https://github.com/Gibiscus/wiki/blob/main/variations_status.png)

------------




##  Work description


When running test scenarios in COTT - `Scenario Collector` collects all test scenarios located in the working directory and checks for scenarios’ statuses

Checking for status `onlyThis=""true`

> * When compiling test scripts to run, specifying the status `onlyThis="true"` - Scenario Runner - will only run those scenarios that are in this status, and will ignore the launch of other active scenarios in the status `<active="true">`
> * `onlyThis=""true` - is the most independent scenario status


➖➖➖➖➖➖➖➖➖➖


Checking for status `active="true"`

> * When compiling test scenarios to run, by specifying this status, Scenario Runner will run all test scenarios that are in `active="true"`
> * If there is at least one test `onlyThis=""true` in the test scenarios directory - running all scenarios in the `active="true"` state will be ignored and the scenario in `onlyThis=""true` will be run

➖➖➖➖➖➖➖➖➖➖

Checking for status `active="false"`

> * When compiling test scenarios for launch, by setting the status `active="false"`, Scenario Runner will not let these scenarios run, and will simply ignore them.
> * Status `active="false"` - can be assigned to any scenario you don't want to run; when running all test scenarios in general, then all scripts in this status will be ignored.


***


##  Error processing

Before checking scenarios for statuses, COTT performs a global initialization of all test scenarios for validity.

* Basic Validity Checks

> * Check for correct syntax in all files in a directory
> * Correct structure of each tag
> * Validity of locators, and their correct transfer to the scenario
> * Validity of variations, and their correct transfer to the scenario
> * Matching the paths and names of transferred files
> * Check for required files and folders to run test scenarios


* All of the above steps are processed and initialized before each test scenario run. If an error is detected, the scenarios will not be launched, with the output of the corresponding error and indication of: directory, path, file name, and the nature of the error.


Pros:
> * The user is always aware of the validity of their test scenarios and test data
> * Elimination of bugs on early stages
> * Tests’ stability






***




# Run scenario by `<tag>`

COTT can run scenarios on unique tags that you create and assign to a specific scenario

> * This feature is very useful when working with large volumes of test data, as using scenario triggering by tags gives you the ability to split your test scenarios into blocks, and easily switch between running them

* Configuration example:


```xml
    <runScenariosByTag enable="true">
        <tag name="registrationFlow" enable="true"/>
        <tag name="loginFlow" enable="false"/>
        <tag name="createOrder" enable="true"/>
    </runScenariosByTag>
```

> In this example, `<runScenariosByTag enable="true">` means that tag run filtering is enabled and is ready to run on the specified tags

> All test scenarios that have the registrationFlow & createOrder tag will be sent to launch when Scenario Runner starts


* Assigning a tag to a test script:

![tagScenario.png](https://github.com/Gibiscus/wiki/blob/main/tagScenario.png)


***

> Where `<tags>` - is assigning the tag for the test scenario


```xml
    <tags>
        <tag>registrationFlow</tag>
    </tags>
```



***







# Oauth2 Authentication

In progress

# Locators Plugin

In Progress



# Comparison

COTT has a function of comparison

> This function implies comparing the expected result with the actual one after the step is completed

To compare test results, the following files are used:

* `expected` - expected test result
* `actual` - actual test result

> Having the structure expected_1.json, actual_1.json - the number is put, depending on the step of the test scenario


* Presence of `expected` file is a mandatory parameter for http, postgres - requests

The principle of operation on the example of `postgres`:

```xml

<postgres comment="Check successfully adding Product to shopping cart"
              alias="Shop" file="expected_11.json">
        <query>
            SELECT shp_cart_id, customer_id, shp_cart_code
            FROM shopping_cart
            WHERE merchant_id = 1
        </query>
    </postgres>
```

* Steps:

> * Make a request specifying the `expected` file (with the scenario step number, in this case expected_11.json)
> * Create a file in the scenario folder with the name specified inside the `postgres` request (in this case, expected_11.json)
> * Leave generated expected_11.json empty
> * Run test scenario


> * After running the test scenario and executing this query, `camparison` will automatically generate an `actual_file` with the scenario step number, see an empty file `expected_11.json` and compare it with the query result received in actual_11.json.
  If the result of the request is satisfactory to the user, it will transfer all data from the `actual` file to the `expected` file, for further comparison and successful completion of the test scenario

* `camparison` - will generate the actual file only if the content between `actual` and `expected` does not match







***











 













# Logs

COTT has informative and easy to read logs

> * Каждый тег имеет уникальную структуру отображения в логах, за счет индивидуального подхода и визуализации тегов в логах

> * Each tag has a unique display structure in the logs, due to the individual approach and visualization of tags in the logs

* Uniqueness of logs:

> * Ease of perception
> * Table structure
> * Step by step analysis of the execution of each step of the scenario
> * Detailed analysis of the execution of each tag
> * Informative output of exceptions
> * Displaying the overall result of passing scenarios



## `UI` log's structure

* An example of tags display: 

```xml
<navigate>
<click>
<input>
```



![uiLog's.png](https://github.com/Gibiscus/wiki/blob/main/uiLog's.png)


***

* In these logs, we can see all the specific steps in passing our test scenarios, with a display of the transmitted and used data


* In the `<navigate>` tag we see:

> * Comment - a unique parameter for each tag that describes the action of the step
> * Command type - a parameter indicating the command to be executed `to`, `back` or `reload`
> * URL - used navigation address
> * Execution time - a unique value for each tag that prints the execution time of each command

➖➖➖➖➖➖➖➖➖➖

* In the `<click>` tag we see:

> * Comment - a unique parameter for each tag that describes the action of the step
> * Locator - passed `UI` interaction element, with folder name, and unique element name
> * Execution time - a unique value for each tag that prints the execution time of each command

➖➖➖➖➖➖➖➖➖➖

* In the `<input>` tag we see:

> * Comment - a unique parameter for each tag that describes the action of the step
> * Locator - passed `UI` interaction element, with folder name, and unique element name
> * Value - output of the passed value
> * Execution time - a unique value for each tag that prints the execution time of each command

➖➖➖➖➖➖➖➖➖➖

*  This structure allows you to quickly find errors in the test scenarios, and see the display of high-quality logs 


***


## `http` log's structure

* An example of displaying a `<http>` request:


![httpLogs.png](https://github.com/Gibiscus/wiki/blob/main/httpLogs.png)


***

* In the `<http>` tag we see:

> * Comment - a unique parameter for each tag that describes the action of the step
> * Alias - the unique name of the API we are interacting with
> * Method - display of the `http` method used
> * Endpoint - used endpoint
> * Body - display of the transmitted request body
> * Status code - API response code
> * Execution time - a unique value for each tag that prints the execution time of each command

***



## Structure of the `DB` log's

* An example of displaying a `<postgres>` request:


![postgresLog.png](https://github.com/Gibiscus/wiki/blob/main/postgresLog.png)


***

* In the `<postgres>` tag we see:

> * Comment - a unique parameter for each tag that describes the action of the step
> * Alias - unique `alias` of the database we are interacting with
> * Query - database queries
> * Execution time - a unique value for each tag that prints the execution time of each command


***


* Demonstration of the logs

> Go and find out more

```sh
'To start, click on the running line'
```

***

⤵️

[![Typing SVG](https://readme-typing-svg.herokuapp.com?color=%2336BCF7&lines=<navigate+to+YouTube+demonstration)](https://youtu.be/DIubRYimKUQ)

⤴️




# Data Driven Testing


Any modern software, including web-based applications, is tested for errors. The speed of identifying these errors depends not only on the tools, the number of testers and their experience, but also on the chosen approach. This is what we will talk about.

This is data driven testing. With this approach, test data is stored separately from test cases, for example, in a file or in a database. This separation logically simplifies the tests.
 
* Data-Driven Testing is used in those projects where you need to test individual applications in multiple environments with large data sets and stable test cases.
Typically, the following operations are performed during DDT:
  > * extracting part of the test data from the storage;
  > * data entry in the application form;
  > * checking the results;
  > * continue testing with the next set of inputs.


This method allows a QA specialist to prepare a set of test data at the early stages of development to test the functionality and logic of your project.
 
To create a dataset, the tester only needs to create a file with the required extension and put it in the `data` folder (storage for test data)

Migration to any of the databases is easy to do with the global tag ` <migrate>`⤵️



```xml
    <migrate comment="Add data set for database" alias="postgres">
        <data>site_sample_init_data.sql</data>
    </migrate>
```



***



After the data has been uploaded to the selected database, the QA specialist can create effective test cases, perform data-based testing and use http, SQL queries to interact with the system.
This method covers all sections of the code and the system as a whole with tests, allows you to effectively create integration tests and conduct high-quality regression of the product.
 
* Data-Driven Testing is also great for UI testing.
It allows you to track down a large number of bugs at an early stage of development.
Especially effective for:
 
> * Detection of functionality bugs 
> * Detection of unhandled exceptions when interacting with the interface
> * Detection of loss or distortion of data transmitted through interface elements;




Files available for migration:

>* `sql`
>* `csv`
>* `xlsx`
>* `partiql`
>* `bson`




















