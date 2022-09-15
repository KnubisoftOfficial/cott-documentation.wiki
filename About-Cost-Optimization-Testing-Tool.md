

***


_Cost Optimization Testing tool_:
***
An accessible and functionally unlimited framework for developing automated tests, which is easily integrated with CI/CD development tools, and can test UI / REST - API within one test scenario with the ability to interact with multiple databases and API.



We are developing a product that will fully cover your needs, working with projects of any complexity. It is no secret that high-quality software is a product, which has a complete testing coverage. Our test framework for `<end2end>` - testing, will bring you a bit closer to developing a perfect software.






## Installation

# 🚀 How to run the tool

We recommend that you use *Intellij IDEA* as your IDE when working with COTT.

The COTT application ***takes 2 arguments*** as input on startup:

1. **The name of the configuration xml file.**

``` -c={configuration-file-name}.xml or --config={configuration-file-name}.xml```

2. **Path to the folder with test resources containing your test scripts and configuration file.**
 
```-p={absolute-path-to-your-resources} or --path={absolute-path-to-test-resources}```

Example 1: ```-c=cott-config.xml -p=/user/projects/test-resources```

Example 2: ```--config=cott-config.xml --path=/user/projects/test-resources```

(note that the filename and path is just an example, you should not create the same filename or the same directories on your device)

## Run from CLI
```
cd cost-optimization-testing-tool
mvn clean install
cd target
java -jar cott-with-dependencies.jar --config={configuration-file-name}.xml --path={absolute-path-to-test-resources}
```

## Run using Docker (host network)

**Note that you must input your own values to {image-name}, {configuration-file-name}, {absolute-path-to-test-resources}.**

You can pull the latest release image from [packages](https://github.com/KnubisoftOfficial/cost-optimization-testing-tool/pkgs/container/cost-optimization-testing-tool)

- Pulling the image
```
docker pull ghcr.io/knubisoftofficial/cost-optimization-testing-tool:master 
docker run --rm --network=host --mount type=bind,source="{absolute-path-to-test-resources}",target="{absolute-path-to-test-resources}" "ghcr.io/knubisoftofficial/cost-optimization-testing-tool:master" "-c={configuration-file-name}.xml" "-p={absolute-path-to-test-resources}"
``` 
or you can use sh script 'run-docker-local' from project root to run docker image

```
docker pull ghcr.io/knubisoftofficial/cost-optimization-testing-tool:master
cd cost-optimization-testing-tool
./run-docker-local ghcr.io/knubisoftofficial/cost-optimization-testing-tool:master -c={configuration-file-name}.xml -p={absolute-path-to-test-resources}
```

- Build your own image
```
cd cost-optimization-testing-tool
docker build . -t {image-name}
docker run --rm --network=host --mount type=bind,source="{absolute-path-to-test-resources}",target="{absolute-path-to-test-resources}" "{image-name}" "-c={configuration-file-name}.xml" "-p={absolute-path-to-test-resources}"
```
or you can use sh script 'run-docker-local' from project root to run docker image
```
cd cost-optimization-testing-tool
docker build . -t {image-name}
./run-docker-local {image-name} -c={configuration-file-name}.xml -p={absolute-path-to-test-resources}
```

## Run via IDE (Intellij IDEA)

- Opportunity 1:

1. Click on Add Configuration...

![add_configuration.png](https://github.com/KnubisoftOfficial/cost-optimization-testing-tool/blob/master/docs/images/add_configuration.png)

2. Click on Add new, then select Application

![add_new_application.png](https://github.com/KnubisoftOfficial/cost-optimization-testing-tool/blob/master/docs/images/add_new_application.png)

3. Enter the settings as in the screenshot, input your own values for
   
   --config={configuration-file-name}.xml --path={absolute-path-to-test-resources}
   
   and

   {your-working-directory} (usually this is the root of the project, should already be set by default)

![settings.png](https://github.com/KnubisoftOfficial/cost-optimization-testing-tool/blob/master/docs/images/settings.png)

4. Сlick Apply + OK

5. Run the COTT

![run.png](https://github.com/KnubisoftOfficial/cost-optimization-testing-tool/blob/master/docs/images/run.png)

- Opportunity 2:

1. Open src/test/java/com/knubisoft/cott/runner/TestRunner.java, right-click on launch icon then click on Modify Run Configuration

![test_runner.png](https://github.com/KnubisoftOfficial/cost-optimization-testing-tool/blob/master/docs/images/test_runner.png)

2. Repeat steps 3 to 5 from the first opportunity.


# 🎯 Run using [site sample](https://github.com/KnubisoftOfficial/cott-test-resources) as a system for testing

- Сlone the [project](https://github.com/KnubisoftOfficial/cott-test-resources) with test resources

- Run the site sample and report server

```
cd cott-test-resources
docker-compose -f docker-compose-site-sample.yaml up -d
docker-compose -f docker-compose-report-server.yaml up -d
```

- Check if the site sample and report server started successfully

It usually takes 1-3 minutes to launch a site.

**site-sample: http://localhost:8080**

**report-server: http://localhost:1010**

- Run the test tool using one of the options in the "How to run the tool" section above

**Use the following arguments:**

```--config=config-local.xml --path=/{your-part-of-path}/cott-test-resources```






***

***




## Main functions



  - 🌎 High level of cross-browser 
  - 📷 Screenshot errors fixation of a tested scenario
  - 📦 Consistent and clear tag structure out of the box
  - 🔀 UI/API testing, within one test scenario
  - 🔑 Custom authorization
  - 🔌 Ability to work with multiple databases and APIs using aliases
  - 📊 Reporting Tool
  - 🔧 Unlimited Integrations






### ```Cross Browser```


COTT can launch testing scripts in such browsers as:


* Google Chrome
* Firefox
* Safari
* Edge
* Opera


Cross Browser Testing with COTT is easy:


> * Convenient cross browser configuration
> * Launched in 3 modes ( Local, Remote, Docker ) 
> * `<screenRecording>` ability in Docker
> * Configuration flexibility of each browser
> * Versioning
> * Maintaining `capabilities` and `options


Browser settings configuration structure:

```xml
    <ui enabled="true">
        <browserSettings>
            <takeScreenshotOfEachUiCommand enable="true"/>
            <webElementAutowait seconds="5"/>
            <browsers>

                <chrome enable="true" maximizedBrowserWindow="true" headlessMode="false" browserWindowSize="800x600">
                    <browserType>
                        <localBrowser/>
                    </browserType>
                    <chromeOptionsArguments>
                        <argument>--incognito</argument>
                    </chromeOptionsArguments>
                </chrome>

                <chrome enable="true" maximizedBrowserWindow="true" headlessMode="true" browserWindowSize="1920x1080">
                    <browserType>
                        <browserInDocker browserVersion="102.0" enableVNC="true">
                            <screenRecording enable="true" outputFolder="/Users/user/e2e-testing-scenarios"/>
                        </browserInDocker>
                    </browserType>
                    <chromeOptionsArguments>
                        <argument>--disable-popup-blocking</argument>
                    </chromeOptionsArguments>
                </chrome>

                <firefox enable="false" maximizedBrowserWindow="false" headlessMode="true">
                    <browserType>
                        <remoteBrowser browserVersion="101.0" remoteBrowserURL="http://localhost:4444/"/>
                    </browserType>
                </firefox>

                <edge enable="false" maximizedBrowserWindow="false" headlessMode="true">
                    <browserType>
                        <remoteBrowser browserVersion="100.0" remoteBrowserURL="http://localhost:4444/"/>
                    </browserType>
                </edge>

```


> Everything listed above allows you to run test scenarios flexibly without local browsers




***


***


### ```Screenshots```
There is a tag in the global configuration file called `<takeScreenshotOfEachUiCommand>` - which is a function that captures each step of UI scenario execution

Advantages:

* Capturing screenshots without launching a browser
* Capturing screenshots in docker
* Automatic generation in scenario folder
* Capturing exceptions

➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖

![screenshot.png](https://github.com/Gibiscus/wiki/blob/main/screenshot.png)

➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖➖



This function also makes it easy to view the scenario step at which an error occurred as `<screenshotsLogging>` captures an exception. Thus, we are able to visually monitor the cause of the scenario error by running the scenario in different browser options


***

***


### `Consistent and clear tag structure out of the box`


COOT has an easy to understand and functional set of tags with a uniform structure, which allows you to quickly master the skills of writing an automated test scenario


***



```sh
'UI script'
```


```xml

<ui comment="Start UI scenario">

    <input comment="Input 'Email'"
           locatorId="locator.email"
           value="testing-tool@gmail.com"/>

    <input comment="Input 'Password'"
           locatorId="locator.password"
           value="Testing#1"/>

    <click comment="Click on 'Log in' button" locatorId="locator.logInButton"/>

</ui>

<postgres comment="Check all user's in system" alias="Api_Alias" file="expected_2.json">
    <query>SELECT * FROM t_user</query>
</postgres>

```

***

```sh
'HTTP - request'
```


```xml
 `   <http comment="Re-login to get a new JWT token" alias="SHOPIZER">`
        `<post url="/api/v1/customer/login">`
            `<response code="200" file="expected_28.json"/>`
            `<body>`
                `<from file="request_28.json"/>`
            `</body>`
        `</post>`
    `</http>`
```

⤵️⤵️⤵️


```sh
"The XSD schema makes working with tags even easier.
To compose a test scenario, you only need to set the necessary values ​​​​in the drop-down parameters"
```


***

***


### `UI/API testing, within one test scenario`


One of the main features of COTT is that within one test scenario with a convenient structure and easy-to-read scripts, we can simultaneously test both `UI` and perform `REST - API` - testing using a variety of approaches such as Data Driven Testing, Behavior Driven Development, Test Driven Development and others. We can also easily access the database and declare variables.


```sh
"Basically, perform end2end software testing:"
```

Advantages of end2end testing:

* Coverage of all levels of the system
* Regression
* System description
* CI/CD
* Global testing report


***

```sh
"Tag's Structure - end2end script:"
```

```xml
   <ui comment="Start UI action">
        
        <click comment="Click on 'Add to cart' 'Spring in Action' book"
               locatorId="shopizer.addToCartSpringBook"/>
    </ui>


  <var comment="Create variable for shp_cart_code value " name="CART_CODE">
        <jpath>$.[0].content.[0].shp_cart_code</jpath>
    </var>


 <http comment="Make sure the order is added to the cart" alias="API">
        <get url="/api/v1/cart/{{CART_CODE}}">
            <response code="200" file="expected_18.json"/>
        </get>
    </http>
```

***


***


### `Custom authorization`


In progress




***


***


### `Ability to work with multiple databases and APIs using aliases`

When setting up a configuration file, for each integration tag in the structure there is a mandatory and unique alias parameter, with the help of which we get interaction with databases and APIs within the test scenario.  
Each service has a flag: `true` & `false` 


* Configure the services you need and easily switch between them 


> Database Integrations

```xml
 <postgres alias="FIRST" enabled="true">
```

```xml
 <mongo alias="SECOND" enabled="true">
```

```xml
 <elasticsearch alias="THIRD" enabled="false">
```

```xml
 <mysql alias="FOURTH" enabled="false">
```



> API Integrations

```xml

    <apiIntegration>
         <api alias="FIRST" url="http://localhost:4000/"/>
    </apiIntegration>

    <apiIntegration>
         <api alias="SECOND" url="http://localhost:8081/"/>
    </apiIntegration>

    <apiIntegration>
         <api alias="THIRD" url="http://localhost:8082/"/>
    </apiIntegration>

```
***

***

### `Reporting Tool`

COOT - has the ability to generate reports both locally and on the server

Features of reports:

> * Convenient dashboard with graphs of the results of passing test scenarios

> * Step-by-step analysis of each step of the test script

> * Access to view screenshots of each step

> * Full stacktrace of each step

> * Availability for the entire development team



![report (1) (1).gif](https://github.com/Gibiscus/wiki/blob/main/report%20(1)%20(1).gif)



***

***

### `Unlimited Integrations`

COOT supports a set of integrations out-of-the-box that you can use to configure your project. If you need a certain integration to test your software, it will not be difficult to add and use it in the future.
As you can imagine, we can automate the testing for a given project structure.

```sh
"Out-of-the-Box Integrations:"
```




> Integrations
* Clickhouse
* DynamoDB
* Elasticsearch
* Kafka
* MongoDB
* MySQL
* Oracle
* Postgres
* RabbitMQ
* Redis
* AWS (S3, SES, SQS)
* Sendgrid






***































