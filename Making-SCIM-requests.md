# Making SCIM requests
Requests to a SCIM service provider are made through a `ScimService` instance. The `ScimService` class wraps a [JAX-RS `Client`](https://jersey.java.net/documentation/latest/client.html) instance, providing methods for building and making SCIM requests. Responses are deserialized to instances of `GenericScimResource` or instances derived from `BaseScimResource`. See [working with resources]() for more information.
## ScimService
A new `ScimService` instance requires a JAX-RS `WebTarget` that specifies the base URI of a SCIM service provider. A `WebTarget` instance is obtained through a JAX-RS `Client` instance. 

```java
Client restClient = ClientBuilder.newClient();
WebTarget target =
    restClient.target(new URI("https://example.com/scim/v2"));
ScimService scimClient = new ScimService(target);
```

Note that the details of creating a JAX-RS `Client` will vary depending on your needs. Here's an example that creates a JAX-RS `Client` that is backed by Apache HttpClient and sends a bearer token header with each request:

```java
final String bearerToken = "…";
ClientConfig config = new ClientConfig();
ApacheConnectorProvider connectorProvider = new ApacheConnectorProvider();
config.connectorProvider(connectorProvider);
config.register(
    new ClientRequestFilter()
    {
      public void filter(ClientRequestContext requestContext)
          throws IOException
      {
        requestContext.getHeaders().add(
            "Authorization", String.format("Bearer %s", bearerToken));
      }
    }
);

Client restClient = ClientBuilder.newClient(config);
WebTarget target =
    restClient.target(new URI("https://example.com/scim/v2"));
ScimService scimClient = new ScimService(target);
```

## Retrieving
## Updating with PUT
## Updating with PATCH
## Deleting
## Searching
### Search filters
### Paging search results
## Specifying attributes to include