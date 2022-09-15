<h1 align="center">Reporting Tool 📊 </h1>
<h3 align="center">System Stability Monitoring</h3>


Peculiarities:

* Convenient dashboard with graphs of the results of passing test scenarios
* Using the Reporting Tool locally and on the server
* Step-by-step analysis of each step of the test script
* Full stacktrace of each step
* Access to view screenshots of each step



***

```sh
'To see how the Reporting Tool works, click on the ticker'
```

⤵️

[![Typing SVG](https://readme-typing-svg.herokuapp.com?color=%2336BCF7&lines=<navigate+to+YouTube+channel/>)](https://youtu.be/qJ8di220Ytk)

⤴️


***


## Using the Reporting Tool locally and on the server

 COTT gives you the ability to view the passing statistics of your test scenarios:

* Locally
* On the server

To set up Reporting Tool configurations:
> * Configure `<report>` in global.config.file

➖➖➖➖➖➖➖➖➖➖

![reportConf.png](https://github.com/Gibiscus/wiki/blob/main/reportConf.png)


> * `<extentReports projectName=`""> - Indicating a name of the project
> * `<htmlReportGenerator enable=""/>` - Turning on/Turning off the local report `htmp` - ( true | false )
> * `<klovServerReportGenerator enable="">` - Turning on/Turning off the report on the server ( true | false )
> * ` <mongoDB host="localhost" port="27017"/>` - passing your `host` and `port` to generate the report on the server
> * `<klovServer url="http://localhost:1010"/> ` - indicating `url` of the server


***


### Local report generation

1. To run a local `html` report, make sure that `<htmlReportGenerator enable="true"/>`
2. Run your test scenarios
3. Open the `report` folder
4. Open the generated report in the suggested browser: 


![browserReport.png](https://github.com/Gibiscus/wiki/blob/main/browserReport.png)




* Dashboard `html` - Report 📈

➖➖➖➖➖➖➖➖➖➖

![htmlDashboard.png](https://github.com/Gibiscus/wiki/blob/main/htmlDashboard.png)


***

* The report dashboard contains all the necessary information about the tests passed

> Number of running tests

> Time and launch date

> Test results

> Number of passed/failed steps

> Log events

> Timeline

> Tags


***


* Detailed report Exception

> * Exceptions on each step of the test scenario

➖➖➖➖➖➖➖➖➖➖

![htmlStep.png](https://github.com/Gibiscus/wiki/blob/main/htmlStep.png)



***


***


*  Ability to view every step of the test scenario 
*  Opening the screenshots of each UI step 

➖➖➖➖➖➖➖➖➖➖

![detailHtmlStep.png](https://github.com/Gibiscus/wiki/blob/main/detailHtmlStep.png)



***

***



***

### Report generation on the server

* > To generate a report on the server, you must have a docer-compose-report.file created and configured


* Running a report


1. To run a report on the server, make sure that ` <klovServerReportGenerator enable="true">`
2. Run your docker-compose-report.file
3. Go to the specified `host` in global.config.file - inside the tag `<klovServer url="http://localhost:1010"/>`
4. Run the test scenarios


Dashboard Server Report

➖➖➖➖➖➖➖➖➖➖

![dashboardServerReport.png](https://github.com/Gibiscus/wiki/blob/main/dashboardServerReport.png)


***

The dashboard page contains information about:

> Total number of runs

> Result of the last run

> Number of tests passed

> Number of failed tests

> A general overview of your runs in the form of a graph

> Performance graph

> Ability to sort all runs

> Ability to search for a specific test scenario




* Displaying all the runs:


➖➖➖➖➖➖➖➖➖➖


![allRunServer.png](https://github.com/Gibiscus/wiki/blob/main/allRunServer.png)



***


* Ability to view every step of the test scenario

➖➖➖➖➖➖➖➖➖➖

![StepServerReport.png](https://github.com/Gibiscus/wiki/blob/main/StepServerReport.png)





***

* Detailed display using 'Comparison' functionality

➖➖➖➖➖➖➖➖➖➖

![comparisonServer.png](https://github.com/Gibiscus/wiki/blob/main/comparisonServer.png) 





***

Ability to view all the screenshots of each UI step

➖➖➖➖➖➖➖➖➖➖


![screenServerReport.png](https://github.com/Gibiscus/wiki/blob/main/screenServerReport.png)



***


* Full stackTrace

➖➖➖➖➖➖➖➖➖➖

![stackTraceServer.png](https://github.com/Gibiscus/wiki/blob/main/stackTraceServer.png)





***



