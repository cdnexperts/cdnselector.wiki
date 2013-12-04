This page explains how CDN Selector chooses which CDN to use for a given request.

Below the diagram are links to more detailed information about each stage.

Terminology:
* a _distribution_ is the name of the configuration object that knows which CDNs can be used to deliver content for a particular hostname.

[[requestflow0.4.0.png]]

The following pages contain more detail on each stage of the request flow:
* [[Service Configuration]]
* [[Inactive CDN filter]]
* [[Client IP Whitelists]]
* [[Load Balancer]]
* [[Server Side Request Routing]]
