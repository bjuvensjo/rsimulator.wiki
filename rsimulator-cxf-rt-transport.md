# rsimulator-cxf-rt-direct #

The main purpose of rsimulator-cxf-rt-direct is to make the simulate a CXF integration without making the http call, i.e. the http message is the actual http message, but the http transport call is replaced with a direct java call. This purpose is to improve speed in a CI/CD pipeline by not having to start processes/servers and also eliminate the need of managing potential port conflicts when testing in parallell.

For example usages see the tests in the component, especially [ExampleIT](https://github.com/bjuvensjo/rsimulator/blob/master/rsimulator-cxf-rt-transport/src/test/java/com/github/bjuvensjo/rsimulator/cxf/transport/ExampleIT.groovy)

