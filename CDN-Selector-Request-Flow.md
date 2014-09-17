This page explains how CDN Selector chooses which CDN to use for a given request.

Below the diagram are links to more detailed information about each stage.

Terminology:
* a _distribution_ is the name of the configuration object that knows which CDNs can be used to deliver content for a particular hostname.
* a _[[whitelist|Client-ip-whitelists]]_ stores a list of IP ranges that are allowed to access a given CDN.
* _[[server side cache selection|Server-Side-Request-Routing]]_ is an API provided by some CDNs to the answer the question "which is the best cache for this request?". It can also tell us whether the CDN has capacity to handle the request.

[[requestflow0.4.0.png]]


The following pages contain more detail on each stage of the request flow:
* [[Client IP Whitelists]]
* [[Load Balancer]]
* [[Server Side Cache Selection]]
* [[Protecting requests with Tokens|Authorization Tokens]]

###Detailed diagrams

[[whitelist-check.png]]

[[loadbalancing-request-flow.png]]

[[sscs.png]]