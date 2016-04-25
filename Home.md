# UnboundID SCIM 2 SDK for Java

SCIM 2.0 is an IETF standard that defines an extensible schema mechanism and REST API for managing users or other types of data. The UnboundID SCIM 2 SDK provides a simple yet powerful API for developing SCIM 2 applications with Java.

## Documentation

* [Making SCIM requests](../Making-SCIM-requests)
* [Working with SCIM resources]()
* [Working with SCIM Paths]()

## Prerequisites

The SCIM 2 SDK requires Java 6 or greater. 

## Downloads

The SCIM 2 SDK is available as a component in Maven Central.

If you are writing a SCIM 2 client, use the _scim2-sdk-client_ component:

```xml
<dependency>
  <groupId>com.unboundid.product.scim2</groupId>
  <artifactId>scim2-sdk-client</artifactId>
  <version>1.1.34</version>
</dependency>
```

If you are writing a SCIM 2 client for UnboundID servers, use the _scim2-ubid-extensions_ component:

```xml
<dependency>
  <groupId>com.unboundid.product.scim2</groupId>
  <artifactId>scim2-ubid-extensions</artifactId>
  <version>1.1.34</version>
</dependency>
```

You may also download SCIM 2 SDK builds from the [Releases](https://github.com/UnboundID/scim2/releases) page.

## License
The SCIM 2 SDK is LGPL-licensed. See the [LICENSE](https://github.com/UnboundID/scim2/blob/master/LICENSE) file for more info.

## References

* [RFC 7643, SCIM 2.0 Core Schema](https://tools.ietf.org/html/rfc7643)
* [RFC 7644, SCIM 2.0 Protocol](https://tools.ietf.org/html/rfc7644)