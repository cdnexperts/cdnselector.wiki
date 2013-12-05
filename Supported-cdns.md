For a CDN to work with CDN Selector it must support the following:

* Serves content using HTTP (more protocols such as RTMP could be added in future)
* Present content with a URL path that matches how the content is stored on the Origin.

For features such as token support and server side cache selection which have specific implementations for each CDN, a specialized 'driver' library must be developed.

CDN Selector knows about the following CDNs:

| CDN                 | Inbound token format | Outbound token format | Server Side Cache Selection | Notes |
|---------------------|----------------------|-----------------------|-----------------------------|-------|
| Akamai              |                      |                       |                             | Supported as a generic CDN, with work underway to add token support |
| Amazon Cloudfront   |                      | X                     |                             |       |
| Rackspace CloudFiles |                     |                       |                             | Supported as a Generic CDN.      |
| Velocix              | X                   | X                     | X                           |       |
