#rsimulator-core
The rsimulator-core encapsulates all core simulation logic.

It is typically used only from other modules of the rsimulator such as [[rsimulator-aop]] and [[rsimulator-http]] that enables simulation through AOP and HTTP respectively.

It should be used if the rsimulator should be extended to support other "protocols", e.g. Socket connections, MQ etc.

* <a href="#Simulator">Simulator</a>
* <a href="#Test data">Test data</a>
* <a href="#Configuration">Configuration</a>
* <a href="#Script">Script</a>
* <a href="#Hot deploy">Hot deploy</a>

<a name="Simulator">
##Simulator
The Simulator interface is the public interface of the rsimulator-core. Its one public method is declared:

```java
    SimulatorResponse service(String rootPath, String rootRelativePath, String request, String contentType) 
        throws IOException;
```

where

1. rootPath designates the path where to recursively search for test data that match the specified request, see <a href="#Test data">Test data</a>
2. rootRelativePath is a path relative to the root which if specified limits the search to rootPath + rootRelativePath
3. request is an incoming request for which a matching response will be searched
4. contentType is the content type of the request. Currently supported content types are txt and xml
4. and the SimulatorResponse contains the response String and associated Properties, see see <a href="#Properties">Properties</a>

<a name="Test data">
##Test data
###Structure and Naming
The test data is stored in ordinary files and folders.

The root folder is the "rootPath". The purpose of the rootPath is to make it possible to work with independent sets of test data, e.g. one set to be used in development and another one in a demo application.

The folder structure below the rootPath have a correspondance to URLs (or equivalent, see [[rsimulator-aop]] and [[rsimulator-http]]) of incoming requests. If for instance the rsimulator-http recieves a request to http://localhost:8080/Payment/Domestic it will call the Simulator with the rootRelativePath Payment/Domestic. If then the configured rootPath is DEV, the Simulator will search recursively for test data matching the incoming request in the folder DEV/Payment/Domestic and its subfolders. The purpose of the recursive search is to make it possible to structure the test data. See also <a href="#Versions">Versions</a>.

The recommendation for URLs incoming requests are - except for host and port - to use exactly the same as in all environments, including production, i.e. avoid specific configuration. For further information of how this is enabled, see [[rsimulator-http]].

The test data files are request-response pairs and optionally also a property file per pair. Such files must be in the same folder and follow the name conventions:

* Request -  ".*Request\\.[a-zA-Z]+$", e.g. GetDomesticPayment-200806-1-Request.xml, GetCustomer-200806-01-Request.txt
* Response - Exactly the same as the corresponding request file with "Request" replaced with "Response", e.g. GetDomesticPayment-200806-1-Response.xml, GetCustomer-200806-01-Response.txt
* Property - Exactly the same as the corresponding request file with "Request" replaced with "" and the file extension properties, e.g. GetDomesticPayment-200806-1-.properties, GetCustomer-200806-01-.properties

<a name="Versions">
### Versions
The rsimulator-core can be used to support different versions of services, e.g. web services.

Generally, service providers can differentiate service versions by

1. Specific URIs for different versions
2. Something in the content of the service requests and responses that specifies version

Since different service providers uses different strategies and we want to handle versions in a consistent way, the recommendation is to always structure the test data of a service according to URIs in version subfolders. The naming of the subfolder should then follow the version naming of the service provider if such exists. For example, if a service provider uses "1.0" and another provider uses "200806" as version specification, the subfolder names should be "1.0" and "200806" respectively. If no provider convention exists, use the convention "YearMonth" where Year and Month are target release year and month, e.g. "200806".

To give some concrete examples:

1. If a service is provided on the URI x/y/doIt with the specified version 1.2, the test data should be put in the folder x/y/doIt/1.2 (relative rootPath)
2. If a service is provided on the URI x/y/doIt without specified version, the test data should be put in the folder x/y/doIt/200806 (relative rootPath).

###Encoding
All test data files should be UTF-8 encoded.

###Request Matching
The rsimulator-core recursively searches for a test data request matching the incoming request in the rootPath+rootRealtivePath folder and its subfolders. The response paired with the *first* matching request will be returned.

The rsimulator-core supports regular expressions in the test data request. e.g. an incoming request

```xml    
    <Request>
        <UserId>197903081029<UserId>
        <Name>Harald Ljungstroem<Name>
        <Timestamp>20080718102053123<Timestamp>
    </Request>
```

    matches

```xml
    <Request>
        <UserId>197903081029<UserId>
        <Name>H[a-z]+ Ljungstroem<Name>
        <Timestamp>.*<Timestamp>
   </Request>    
```

Except for regular expressions and non-relevant spaces in XML documents, the match must be exact.

*Use regular expression wildcard with some caution...*

###Response Replacement
The rsimulator-core supports regular expression groups, e.g. an incoming request

```text
    Harald Ljungstroem says hello!    
```

that matches the request

```text
    ([a-zA-Z]{6}) ([^ ]+) says hello!    
```

paired with the response

```text
    Hello ${1} ${2} says rsimulator!    
```

will return

```text
    Hello Harald Ljungstroem says rsimulator!    
```

###Test data generation
Some tips for generating test data:

1. Use already existing request-responses of the same type as templates
2. If Web Services, generate from within soapUI
3. IF XML, generate from within Eclipse or similar
4. If text, e.g. XT, tooling needed
5. For all request, a log file
6. Record through rsimulator utils (will be added in future version)

Of course, above is only tips. Use whatever means that suits the needs the best.

<a name="Configuration">
##Configuration
TBD
###rsimulator.properties vs rsimulator-default.properties
TBD
<a name="Cache">
###Cache
TBD
<a name="Properties">
### Properties
TBD
####Delay
TBD
####Response code
TBD (Move to rsimulator-http)

<a name="Script">
##Script
The rsimulator-core supports extension points through scripts invoced from the SimulatorScriptInterceptor.

The SimulatorScriptInterceptor is an interceptor that supports Groovy scripts intercepting invocations of
the <a href="#Simulator">Simulator</a> service method.

The following scripts are supported:

* GlobalRequest.groovy; Must be put in the rootPath folder and is applied before the service method invocation
* &lt;TestName&gt;.groovy; Must be put in the same folder as test request and response and is applied directly after the service method invocation
    * The name of the groovy file must be the same as for the test request, e.g. Test1Request.txt - Test1.groovy
* GlobalResponse.groovy; Must be put in the rootPath folder and is applied secondly after the service method invocation

All script have a Map<String, Object> available through the variable vars. The keys

* contentType
* simulatorResponse
* request
* rootPath
* rootRelativePath

can be used to access invocation arguments and return value.
In addition, the map can be used to communicate arbitrary objects between the Groovy scripts.

If a script sets a SimulatorResponse in the vars map, this SimulatorResponse is directly returned.

<a name="Hot deploy">
##Hot deploy
All changes of test data and configuration are hot deployed, That is, no restart of anything is needed.

Nevertheless, one needs to be aware that this behaviour can be disabled through configuration of <a href="#Cache">Cache</a>. 