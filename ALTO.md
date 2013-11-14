Each CDN can be configured with a Client IP whitelist. This contains the list of all the networks that are allowed to be directed to the CDN. 

A typical use of this for network operators is to direct On-Net customers to their own in-house CDN, while directing off-net customers to a global CDN such as Akamai. The whitelist defines which networks are allowed to use the CDN, and all client IPs outside of these ranges are directed to an alternative CDN.

The Client IP whitelist can be managed through the Admin GUI, but in the case of large operators with many networks this could quickly become complicated. An alternative is to provide access to an Application Layer Traffic Optimization (ALTO) service, which CDN selector will use to automatically discover a list of IP ranges.

CDN Selector looks only at the network map resource, an example of which can be found at http://tools.ietf.org/html/draft-ietf-alto-protocol-17#page-41. 

The network map is fetched at startup, and then at regular intervals. All addresses, regardless of PID, are added to the whitelist. The only exception is any PIDs specified in the ‘altoIgnorePids’ config item.

You can use a standard web server serving static files as a test ALTO service. However, please take note of the following:
•	The web server must return the correct Content-type headers. These are ‘application/alto-networkmap+json’ for network maps and ‘application/alto-directory+json’ for information resource directories.
•	The application uses the version tag to notice changes to the network map. Ensure that the value of the tag changes whenever you update the document:
    "map-vtag": {
          "resource-id": "default-network-map",
          "tag": "1266506148"
     }
