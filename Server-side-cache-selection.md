Some CDNs provide access to a server-side cache selection (SSCS) interface. This allows an application such as CDN selector to ask for the details of the best cache to serve a particular request, and send its URL to the client.

Without this step, the client would have to interact with the request router itself, which typically involves a DNS request or HTTP redirection.

The advantages of using server-side cache selection are:
* Quicker access to content in many cases
    The client doesn't have to make a separate HTTP and/or DNS request to the CDN for routing.

* The CDN selector gets visibility of the health of the CDN
    The response from the routing service will indicate whether a particular request can be handled or not. If the routing request fails due to heavy load, or is denied due to misconfiguration, then CDN selector can react by failing over to an alternative CDN.  
    The CDN selector can also assume that if the interface is non-responsive then the CDN is in bad health, and an alternative should be used.

##Feature Availability
Currently CDN selector supports this feature for the following CDNs:
* Velocix (SSCSv2 interface)
    you must activate this feature in the Velocix Admin Console and add the IP address(es) of CDN selector frontends.
