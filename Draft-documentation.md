***Note: The documentation of this wiki is currently not up to date!***

#rsimulator
The rsimulator simulates backend systems and interface/class implementations
Its primary purpose is to be an easy to use lightweight development tool promoting productivity.

##Message Types
The rsimulator supports all types of text messages.

##Protocols
The protocols currently supported are http(s) and java class/interface method invocations.
Support for additional protocols can be added with ease, e.g. Socket, MQ

###Http Simulator
Http(s) Get and Post method is supported through the HttpSimulator servlet class.  This servlet is configured as the default servlet of the rsimulator web application and that application is deployed as the default web application on a Jetty Server.

###Aop Simulator
The Aop Simulator is used to simulate java interface method invocations by means of Spring AOP interception. No interface implementation is needed, since the interface implementation is provided by the Aop Simulator together with simulator test data.

To use the Aop Simulator:

* add the rsimulator as a project on the build path of your project
* add the following spring bean to the spring bean configurations of your project, where "basePath" should be the path to the test data root folder and "proxyInterfaces" the comma-separated list of interfaces that you want to simulate

```xml
      <bean id="AopAllianceSimulator" class="org.rsimulator.aop.AopAllianceSimulator" >
          <property name="basePath" value="./testdata"/>
      </bean>
      <bean id="PaymentService" class="org.springframework.aop.framework.ProxyFactoryBean">
          <property name="proxyInterfaces">
              <value>payment.service.PaymentService</value>
          </property>
          <property name="interceptorNames">
              <list>
                  <value>AopAllianceSimulator</value>
              </list>
          </property>
      </bean>
```

* add needed test data:
    * the Aop Simulator uses "basePath" as specified above (and not the one specified in rsimulator.properties)
    * test data should be structured according to interface and method name, e.g. should testdata for a method pay in interface payment.service.PaymentService be put in the folder "your basePath"/payment/service/PaymentService/pay or one of its subfolders
    * the xml representation of java objects is that of XStream, with the following additions
    * a request (method parameters) is surrounded by a "request" tag
    * response (method return value) is surrounded by a "response" tag

##Simulator
The Simulator component contains the logic of the rsimulator. Its one public method is used by protocol supporting classes:

```java
    SimulatorResponse service(String rootPath, String rootRelativePath, String request, String contentType) throws IOException
```

where

1. path designates where to recursively search for matching test data, see <a href="#Test Data">Test Data</a>
2. request is an incoming request, i.e. from a client (via HttpSimulator or X)
3. contentType parameter specifies the content type of the request, e.g. text/xml or text/html
4. and the ControllerResponse contains the response String and request-response Properties, see <a href="#Properties">Properties</a>

<a name="Test Data">
##Test Data
###Structure and Naming
The test data is stored in ordinary files and folders.

The root folder is the "basePath" configured in rsimulator.properties. The purpose of the basePath is to make it possible to work with independent sets of test data, e.g. one set to be used in development and another one in a demo application.

The folder structure below the basePath have a correspondance to URLs of incoming requests. If for instance the !HttpSimulator recieves a request to !http://localhost:8080/Payment/Domestic it will call the Controller with the path Payment/Domestic. If then the configured basePath is UTV, the Controller will search recursively for test data matching the incoming request in the folder UTV/Payment/Domestic and its subfolders. The purpose of the recursive search is to make it possible to structure the test data. See also <a href="#Service Versions">Service Versions</a>.

The URLs of the incoming requests are - except for host and port - exactly the same as the rsimulator clients use in all environments, including production. This makes staging a quite straightforward task.

The test data files are request-response pairs and optionally also a property file per pair. Such files must be in the same folder and follow the name conventions:

* Request -  ".*Request\\.[a-zA-Z]+$", e.g. !GetDomesticPayment-200806-1-Request.xml, !GetCustomer-200806-01-Request.txt
* Response - Exactly the same as the corresponding request file with "Request" replaced with "Response", e.g. !GetDomesticPayment-200806-1-Response.xml, !GetCustomer-200806-01-Response.txt
* Property - Exactly the same as the corresponding request file with "Request" replaced with "" and the file extension properties, e.g. !GetDomesticPayment-200806-1-.properties, !GetCustomer-200806-01-.properties

<a name="Properties">
### Properties
Each test data request-response pair can optionally be configured with a property file Structure and Naming. Each property is optional. The following properties are supported:
#### delay
Delays the response with the specified ms, e.g. delay = 12000. Can be used for simulating for instance time out. Supported with all protocols.
#### responseCode
The response is returned with the specified responseCode, e.g. responseCode = 500. Supported with the http protocol only.

<a name="Service Versions">
### Service Versions
The rsimulator supports different versions of services.

Generally, service providers can differentiate service versions by

1. Specific URIs for different versions
2. Something in the content of the service requests and responses that specifies version

Since we can't know in advance the strategy of different service providers and want to handle versions in a consistent way, we always structure the test data of a service according to URIs in version subfolders. The naming of the subfolder should follow the version naming of the service provider if such exists. For example, if a service provider uses "1.0" and another provider uses "200806" as version specification, the subfolder names should be "1.0" and "200806" respectively. If no provider convention exists, use the convention "YearMonth" where Year and Month are target release year and month, e.g. "200806".

To give some concrete examples:

1. If a service is provided on the URI x/y/doIt with the specified version 1.2, the test data should be put in the folder x/y/doIt/1.2 (with UTV as root folder).
2. If a service is provided on the URI x/y/doIt without specified version, the test data should be put in the folder x/y/doIt/200806 (with UTV as root folder).

###Encoding
XML test data files should be UTF-8 encoded.
Plain text data files must be UTF-8 encoded.

###Request Matching
The Controller recursively searches for a test data request matching the incoming request in the basePath/path folder and its subfolders. The response paired with the _first_ matching request will be returned.

The rsimulator supports regular expressions in the test data request. e.g. an incoming request
```xml    
    <Request>
        <UserId>197903081029<UserId>
        <Name>Harald Ljungström<Name>
        <Timestamp>20080718102053123<Timestamp>
    </Request>
```

    matches

```xml
    <Request>
        <UserId>197903081029<UserId>
        <Name>H[a-z]+ Ljungström<Name>
        <Timestamp>.*<Timestamp>
   </Request>    
```

Except for regular expressions and non-relevant spaces in XML documents, the match must be exact.

*Use regular expression wildcard with some caution...*

###Response Replacement
The rsimulator support regular expression groups, e.g. an incoming request
```text
    Harald Ljungström says hello!    
```
that matches the request
```text
    ([a-zA-Z]{6}) ([^ ]+) says hello!    
```
paired with the response
```text
    Hello ${1} ${2} says rsimulator!    
```
will be returned
```text
    Hello Harald Ljungström says rsimulator!    
```

###Test data generation
Some tips for generating test data:

1. Use already existing request-responses of the same type as templates
2. If Web Services, generate from within soapUI
3. IF XML, generate from within Eclipse or similar
4. If text, e.g. XT, tooling needed
5. For all request, a log file

##Hot deploy
All changes of test data and configuration are hot deployed. That is, no restart of the server is needed.