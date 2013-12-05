CDN Selector can work with almost any CDN that delivers content using HTTP.

The CDN must present content with a URL path that matches how the content is stored on the Origin. This is so that a request for http://cdnselector.com/path/to/content can easily be redirected to http://cdn1.com/path/to/content without any URL manipulation other than changing the hostname.

It is possible that path rewriting will be added in future if the need arises.

For 'specialized' features such as [[Authentication tokens|Tokens]] and [[server side cache selection|Server-side-cache-selection]] which have specific implementations for each CDN, a specialized 'driver' library must be developed.

CDN Selector has specialized support for the CDNs:

| CDN                 | Inbound token format | Outbound token format | Server Side Cache Selection | Notes |
|---------------------|:--------------------:|:---------------------:|:---------------------------:|-------|
| Akamai              | Under development    | Under Development     |                             | Supported today as a generic CDN, with work underway to add token support |
| Amazon Cloudfront   |                      | X                     |                             |       |
| Rackspace CloudFiles |                     |                       |                             | Supported as a Generic CDN.      |
| Velocix              | X                   | X                     | X                           |       |
