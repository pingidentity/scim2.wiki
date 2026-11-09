# UnboundID SCIM 2 SDK for Java

SCIM 2.0 is a cross-vendor RESTful API standard with an extensible schema specifically for handling users (people, customers) and their related identity data. The standard is flexible; it is also used to handle passwords, credentials, device profiles, shipping addresses, hardware devices, vehicles… whatever you need to store and retrieve.

The standard itself is overseen by the IETF (primarily in [RFC 7643, SCIM 2.0 Core Schema](https://datatracker.ietf.org/doc/html/rfc7643)
and [RFC 7644, SCIM 2.0 Protocol](https://datatracker.ietf.org/doc/html/rfc7644)).
UnboundID (now Ping Identity) is proud to be a founding and ongoing contributor to the development of SCIM, and we're pleased to make this SDK available to everyone. There is a growing list of other participating companies and their implementations at [simplecloud.info](https://simplecloud.info).

## Why use the UnboundID SCIM SDK?

Reason #1: If you are creating applications that interact with the Ping Identity SCIM services such as the 
[Ping Identity Directory Server](https://www.pingidentity.com/en/platform/capabilities/directory/pingdirectory.html)
or the [PingOne SCIM API](https://apidocs.pingidentity.com/pingone/platform/v1/api/#scim),
this is the SDK you should use.

Reason #2: If your application creates, provisions, stores or retrieves user data — consider using this SDK with one of the SCIM-compatible service providers instead of building your own separate user database.

Need more reasons?
* Don’t waste your coding time — the SDK handles the details of the SCIM HTTP requests, including the intricate PATCH operation.  Instead, use our SDK classes and methods.

* Share users, their attributes, and related objects between applications. With SCIM, there is no need for any application team to have to deal with a set of user data that’s disconnected from the rest.

* Thorough documentation on usage of SCIM concepts such as [batch processing](https://javadoc.io/doc/com.unboundid.product.scim2/scim2-parent/latest/com/unboundid/scim2/common/bulk/BulkRequest.html), [filter handling](https://javadoc.io/doc/com.unboundid.product.scim2/scim2-parent/latest/com/unboundid/scim2/common/filters/Filter.html), [search responses](https://javadoc.io/doc/com.unboundid.product.scim2/scim2-parent/latest/com/unboundid/scim2/common/messages/ListResponse.html), and more.

* The SDK can be used with [JVM languages](https://en.wikipedia.org/wiki/List_of_JVM_languages) other than Java, like Kotlin, Groovy, and Scala.

* Your application will be able to interact with SCIM implementations from other vendors with minimal changes. While Ping Identity is known for having the most spec-compliant and most complete implementation, this SDK also supports non-standard workflows for ease of use with popular SCIM services. One example is group membership PATCH updates that use [a value instead of a filter](https://javadoc.io/static/com.unboundid.product.scim2/scim2-parent/6.1.0/com/unboundid/scim2/common/messages/PatchOperation.html#setRemoveOpValue(tools.jackson.databind.JsonNode)). Support for these workflows results in less manual work in your application code.

## Documentation
A SCIM client developer will be concerned with three topics: requests, responses, and attribute paths. These are discussed in the following articles:

* [Making SCIM requests](Making-SCIM-requests)
* [Working with SCIM resources](Working-with-SCIM-resources)
* [Working with SCIM Paths](Working-with-SCIM-paths)

See the [SCIM SDK Javadocs](http://www.javadoc.io/doc/com.unboundid.product.scim2/scim2-parent) for a detailed class reference.

## Prerequisites

The SCIM SDK requires Java 17 or greater.

## Downloads

The SCIM SDK is available as a component in [Maven Central](https://mvnrepository.com/artifact/com.unboundid.product.scim2).

If you are writing a SCIM 2 client, use the _scim2-sdk-client_ component. This will include the _scim2-sdk-common_ component as a transitive dependency.

```xml
<dependency>
  <groupId>com.unboundid.product.scim2</groupId>
  <artifactId>scim2-sdk-client</artifactId>
  <version>VERSION</version>
</dependency>
```

If you are writing a SCIM 2 client for Ping Identity servers, use the _scim2-ubid-extensions_ component. This will include the _scim2-sdk-client_ and _scim2-sdk-common_ components as transitive dependencies. Note that _scim2-ubid-extensions_ is considered **experimental** and is subject to change.

```xml
<dependency>
  <groupId>com.unboundid.product.scim2</groupId>
  <artifactId>scim2-ubid-extensions</artifactId>
  <version>VERSION</version>
</dependency>
```

See [Maven Central](https://mvnrepository.com/artifact/com.unboundid.product.scim2/scim2-parent) for the latest VERSION.

You may also download SCIM SDK builds from the [Releases](https://github.com/pingidentity/scim2/releases) page.
