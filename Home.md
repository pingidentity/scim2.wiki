# UnboundID SCIM 2 SDK for Java

SCIM 2.0 is a cross-vendor RESTful API standard with an extensible schema specifically for handling users (people, customers) and their related identity data. The standard is flexible; it is also used to handle passwords, credentials, device profiles, shipping addresses, hardware devices, vehicles… whatever you need to store and retrieve.

The standard itself is overseen by the IETF (see [RFC 7643, SCIM 2.0 Core Schema](https://tools.ietf.org/html/rfc7643)
and [RFC 7644, SCIM 2.0 Protocol](https://tools.ietf.org/html/rfc7644)).  UnboundID is proud to be a founding and ongoing contributor to the development of SCIM, and we're pleased to make this SDK available to everyone. There is a growing list of other participating companies and their implementations at [simplecloud.info](http://simplecloud.info). 

## Why use the UnboundID SCIM 2 SDK?

Reason #1: If you are creating applications that interact with the UnboundID Authentication Server or Data Governance Broker, this is the SDK you should use.  
 
Reason #2: If your application creates, provisions, stores or retrieves user data — consider using this SDK with one of the SCIM-compatible service providers instead of building your own separate user database.   
 
Need more reasons?
* Don’t waste your coding time — the SDK handles the details of the SCIM HTTP requests, including the intricate PATCH operation.  Instead, use our SDK classes and methods.
 
* Share users, their attributes, and related objects between applications. With SCIM, there is no need for any application team to have to deal with a set of user data that’s disconnected from the rest. 

* The SDK can be used with [JVM languages](https://en.wikipedia.org/wiki/List_of_JVM_languages) other than Java, like Groovy, Scala, JRuby, and Jython.

* Your application will be able to interact with SCIM implementations from other vendors with minimal changes.  UnboundID is known for having the most spec-compliant and most complete implementation.

## Documentation
A SCIM client developer will be concerned with three topics: requests, responses, and attribute paths. These are discussed in the following articles:

* [Making SCIM requests](Making-SCIM-requests)
* [Working with SCIM resources](Working-with-SCIM-resources)
* [Working with SCIM Paths](Working-with-SCIM-paths)

See the [SCIM 2 SDK Javadocs](http://www.javadoc.io/doc/com.unboundid.product.scim2/scim2-parent) for a detailed class reference.

If you're writing client applications for the UnboundID Data Governance Broker, you can find further documentation and examples at [developer.unboundid.com](https://developer.unboundid.com/). 

## Prerequisites

The SCIM 2 SDK requires Java 7 or greater. 

## Downloads

The SCIM 2 SDK is available as a component in Maven Central.

If you are writing a SCIM 2 client, use the _scim2-sdk-client_ component. This will include the _scim2-sdk-common_ component as a transitive dependency.

```xml
<dependency>
  <groupId>com.unboundid.product.scim2</groupId>
  <artifactId>scim2-sdk-client</artifactId>
  <version>VERSION</version>
</dependency>
```

If you are writing a SCIM 2 client for UnboundID servers, use the _scim2-ubid-extensions_ component. This will include the _scim2-sdk-client_ and _scim2-sdk-common_ components as transitive dependencies. Note that _scim2-ubid-extensions_ is considered **experimental** and is subject to change.

```xml
<dependency>
  <groupId>com.unboundid.product.scim2</groupId>
  <artifactId>scim2-ubid-extensions</artifactId>
  <version>VERSION</version>
</dependency>
```

See [Maven Central](http://search.maven.org/#search%7Cga%7C1%7Cscim2-parent) for the latest VERSION.

You may also download SCIM 2 SDK builds from the [Releases](https://github.com/pingidentity/scim2/releases) page.