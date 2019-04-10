# rsimulator-camel-direct #

The main purpose of rsimulator-camel-direct is to make the rsimulator-core functionality available through a Camel component.

It is typically used to test a http(s) camel integration without actually making the http call, i.e. the Camel message is the actual http message, but the http transport call is replaced with a direct java call. This purpose is to improve speed in a CI/CD pipeline by not having to start processes/servers and also eliminate the need of managing potential port conflicts when testing in parallell.

For example usages see the tests in the component, especially [DirectComponentTest](https://github.com/bjuvensjo/rsimulator/blob/master/rsimulator-camel-direct/src/test/java/com/github/bjuvensjo/rsimulator/camel/direct/DirectComponentTest.groovy)



