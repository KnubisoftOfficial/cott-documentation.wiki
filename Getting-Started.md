<h1 align="center">Let's write the first test script in COTT 🚀 </h1>
<h3 align="center">Automation is easy</h3>

On this page, we'll take a look at how easy it is:


- ⚙️ Set up a global configuration file
- ▶️ Run scripts
- 🔧 Create the first UI script
- ⛏ Create an API script
- 🛠 Create merge script
- 🔍 View script logs


> Recommended development environment for COTT - IntelliJ IDEA


***
#  Set up a global configuration file

Step:1

* Indicate the default path to the XSD schema using the tag <globalTestConfiguration>


![global_config.png](https://github.com/Gibiscus/wiki/blob/main/global_config.png)
 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

Step:2

* Open a tag:

```xml
 <stopScenarioOnFailure>false</stopScenarioOnFailure> -  to manage ScenarioRunner during exception
```

`true` (when running several or one test scenario, and an exception is detected in one of them, the starter will be stopped with an error output, in a specific scenario and at a specific step)

`false` (when running several or one test scenario, and an exception is detected, the starter will not be stopped, all the scenarios and steps will be executed until the starter finishes working, with a further output of an exception for all the scenarios that have been passed and received an exception)

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

Step:3

* Open a tag: 

```xml
<runScenariosByTag>
```

Name the tags, which will be used to run tags’ scenarios

*  Example:



```xml
   <runScenariosByTag enable="true">
       <tag name="positive_case" enable="true"/>
       <tag name="negative_case" enable="false"/>
   </runScenariosByTag>
```


> Running the scenario by tags is not a mandatory requirement for the user. You have the ability to turn this feature on and off using `enable=""` |`true` or `false`|

> If enable="false" - Scenario Runner will work as usual

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

Step:4


```xml
<ui>
```

* Open `<ui>` tag to configure cross browser

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖
> You have the opportunity to choose flexible configuration settings for one or more types of browsers individually

> For example, you can configure multiple versions and launch modes Chrome Browser

> The number of configurations for the browsers is unlimited

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖


Main tags for opening `<ui>` tag:


```xml
<baseUrl>http//:locahost:8080</baseUrl>
```

> * Inside of it, there should be the URL of the tested site


```xml
<browserSettings>
```
> *  Performs basic cross browser settings

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

Tags inside `<browserSettings>`:

```xml
<takeScreenshotOfEachUiCommand> 
```

> * To enable or disable the screenshot mode

> *  Has `true` | `false` flags


 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖


````xml
<webElementAutowait>
````

> * Interacts with such tags as:

> `click`

> `<input>`

> `assert`

> `dropDown`

> `navigate`

> *  Designed to wait and get elements `<id>`, `<class>`, `<xpath>` from the tree

> *  `<webElementAutowait>` - will work until it finds the page element you needed


Has a parameter `seconds="5"` - to assign a timeout


 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

```xml
<browsers>
```

> Opens up browser configuration settings:

> * chrome

> * opera

> * edge

> * firefox

> * safari


 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖


The structure of browser configuration:


* Chrome `Local` Browser

```xml
          <chrome enable="false" maximizedBrowserWindow="false" headlessMode="false" browserWindowSize="1920x1080">
                <browserType>
                    <localBrowser driverVersion="102.0.5005.27"/>
                </browserType>
                    <chromeOptionsArguments>
                        <argument>--incognito</argument>
                    </chromeOptionsArguments>
          </chrome>
```


> *  `maximizedBrowserWindow=""` - to select browser window size `true` | `false`

> *  `headlessMode=""` - is a built-in `option` browser startup mode `true` | `false`

> *  `browserWindowSize="1920x1080"` - to set browser size with `maximizedBrowserWindow="false"`

> *  `localBrowser driverVersion=""` - to set a specific local browser version

> *  `<chromeOptionsArguments>` - to set arguments


 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖


* Edge `in Docker` Browser


```xml
                <edge enable="true" maximizedBrowserWindow="true" headlessMode="true" browserWindowSize="800x600">
                    <browserType>
                        <browserInDocker browserVersion="91.0.864.37" enableVNC="true">
                            <screenRecording enable="true" outputFolder="/Users/user/e2e-testing-scenarios"/>
                        </browserInDocker>
                    </browserType>
                    <edgeOptionsArguments>
                        <argument>--disable-extensions</argument>
                    </edgeOptionsArguments>
                </edge>
```


> *  `<browserInDocker browserVersion=""` - to select a driver version to run in `docker`

> *  `enableVNC=""` - allows you to connect to a remote desktop session by simply using the `enableVnc()` method of the dockerized browser When using this option, two different technologies are used internally:

> * Virtual Network Computing (VNC), is a desktop sharing graphic system, VNC-сервер he VNC server runs in a browser container.

> * noVNC is VNC web client with an open initial code that uses its own noVNC Docker image to connect via noVNC.

> *  `<screenRecording enable=""` - is a mode for recording test scenarios that pass into `docker` has flag `true` | `false` when using enableVNC="true" 

> *  `outputFolder=""` - to set a specific directory to store the test scenarios records

> *  `<edgeOptionsArguments>` - to set arguments


***

Step:5

```xml
<integration>
```

* Open up `<integration>` to configure integrations

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

> Configure several API 

> Configure several DB 

> Configure services 

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

> * Examples of the configurations



 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

* APIsIntergration


```xml
        <apis>
            <api alias="SHOPIZER" url="http://localhost:8080/"/>
        </apis>
```

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

* PostgresIntegration

```xml

       <postgresIntegration>
            <postgres alias="SHOPIZER" enabled="true">
                <jdbcDriver>org.postgresql.Driver</jdbcDriver>
                <username>postgres</username>
                <password>password</password>
                <connectionUrl>jdbc:postgresql://localhost:5433/SHOPIZER</connectionUrl>
                <schema>salesmanager</schema>
                <hikari>
                    <connectionTimeout>45000</connectionTimeout>
                    <idleTimeout>60000</idleTimeout>
                    <maxLifetime>180000</maxLifetime>
                    <maximumPoolSize>50</maximumPoolSize>
                    <minimumIdle>5</minimumIdle>
                    <connectionInitSql>SELECT 1</connectionInitSql>
                    <connectionTestQuery>SELECT 1</connectionTestQuery>
                    <poolName>core-postgres-db-pool</poolName>
                    <autoCommit>true</autoCommit>
                </hikari>
            </postgres>
        </postgresIntegration>

```
 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

* SendgridIntegration

```xml
        <sendgridIntegration>
            <sendgrid alias="email" enabled="true">
                <apiUrl>http://localhost:8080/</apiUrl>
                <apiKey>apiKey</apiKey>
            </sendgrid>
        </sendgridIntegration>
```

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

* RedisIntegrations

```xml
        <redisIntegration>
            <redis alias="redis" enabled="true">
                <host>localhost</host>
                <port>6379</port>
            </redis>

            <redis alias="redis_two" enabled="true">
                <host>localhost</host>
                <port>6360</port>
            </redis>
        </redisIntegration>
```


 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

>  After creating the configuration file, Edit Configuration in Test Runner

![runner.png](https://github.com/Gibiscus/wiki/blob/main/runner.png)


 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖
> Specify the path of the file with global configurations

![edit_configurations.png](https://github.com/Gibiscus/wiki/blob/main/edit_configurations.png)

 
***
 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖




# Create UI test-script

Step:1

> * Create a folder with the name of the test scenario inside the `scenarios` folder

> * Create a file `scenario.xml` inside of the folder

![scenarios_1.png](https://github.com/Gibiscus/wiki/blob/main/scenarios_1.png)


***

Step:2

> * Open `locators` folder

> * Create a file called `UI` page in the format: `registration.xml`

> * Inside the created file - open the `<page>` tag - fill in the data

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖


![locatorst_xsd.png](https://github.com/Gibiscus/wiki/blob/main/locatorst_xsd.png)

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

> *  Open the tag `<locators>` 

> *  Create the necessary number of locators 


***


Step:3

> * Open the created file `scenario.xml`

> * Open `<scenario>` tag

> * Populate the list of dropdown tags


![scenario get started.png](https://github.com/Gibiscus/wiki/blob/main/scenario%20get%20started.png)



```xml
 <description>
```
*  A description of the tested scenario

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

```xml
<name>
```

* A name of the tested scenario

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖


```xml
<tags>
```

* Setting the tag written in `global-config-file.xml` ( _To run the scenario by tags_ )



 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

⤵️⤵️⤵️



> * Open up `UI` tag in `scenario.xml` and start writing your tested scenario


![choseUItag.png](https://github.com/Gibiscus/wiki/blob/main/choseUItag.png)





***


## YouTube Instructions `UI`


> Instructions for working with the `UI` test scenario

```sh
'To start, click on the running line'
```

***

⤵️

[![Typing SVG](https://readme-typing-svg.herokuapp.com?color=%2336BCF7&lines=<navigate+to+YouTube+instruction)](https://youtu.be/6ihAN0WE1vo)

⤴️



***


# Create REST - API script

Steps:

> * In an already created scenario or in a new one created:

> * Make sure that `UI` tag is closed or absent

> * Open `http` tag

> * Select a request method


 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

⤵️⤵️⤵️

![http_scenario.png](https://github.com/Gibiscus/wiki/blob/main/http_scenario.png)



***

> *  Indicate `endpoint` and `response code`


 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

⤵️⤵️⤵️

![http_response.png](https://github.com/Gibiscus/wiki/blob/main/http_response.png)



***


> * Create an empty `expected_file.json` in the scenario folder

> * Indicate expected_file.json in `http` request

* The number of expected_file - depends on the number of the tested scenario’s step

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

⤵️⤵️⤵️


![expected_api.png](https://github.com/Gibiscus/wiki/blob/main/expected_api.png)



***


> *  Select a transfer type of the body of the request

> *  Open `<body>` tag


 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

⤵️⤵️⤵️

![body_hrrp.png](https://github.com/Gibiscus/wiki/blob/main/body_hrrp.png)

 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖


* An example of transferring the body of the request using `<from>` file parameter


> * Create `request_file.json` to transfer the body of the request (in the scenario folder)

> * Put the body of the request into created `request_file.json`

> * Set a name request_file.json - inside of `<from file=""/>`


 ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖ ➖

⤵️⤵️⤵️


![request_file.png](https://github.com/Gibiscus/wiki/blob/main/request_file.png)



***



## YouTube Instructions `API`

> Instructions for working with the `API` test scenario

```sh
'To start, click on the running line'
```

***

⤵️

[![Typing SVG](https://readme-typing-svg.herokuapp.com?color=%2336BCF7&lines=<navigate+to+YouTube+instruction+API)](https://youtu.be/zqOXVxgTjps)

⤴️


***




# Merge test (UI/API)

> More possibilities

> UI & API in one tested scenario

> High coverage level

> Merge mode 



## YouTube Instructions `Merge Test`

> Instructions for working with the `Merge` test scenario

```sh
'To start, click on the running line'
```

***

⤵️

[![Typing SVG](https://readme-typing-svg.herokuapp.com?color=%2336BCF7&lines=<navigate+to+YouTube+instruction+API)](https://youtu.be/mrpf0fnWid0)

⤴️





 