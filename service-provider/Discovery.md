# Service Provider Discovery

The URLs to access these APIs and sockets may be different for every service provider.  There is one URL that provides a description of that service provider's API, returning JSON suitable for a client to use.  By convention, this description is located at a well-known location relative to the root of the service provider's domain:  /channel-elements.json.  For example, if the service provider's domain is example.org, then a client can fetch:

    GET https://example.org/channel-elements.json


