Inbound requests can be protected with an authentication token containing a cryptographic signature, either in the URL query string or as a Cookie. CDN Selector uses this token to check that the link was followed from a trusted source. The inbound token should be in the Velocix HMAC format (support for other inbound token formats is in progress).

If the request is routed to a Velocix CDN the token will be passed through unchecked in the redirection as a querystring parameter. No validation takes place because it is assumed that the target CDN will validate the token and enforce any policies.

If the request is routed to any other type of CDN, then the signature is validated before a new token is minted specific to that particular CDN. 

Note that when checking the validity of a token the CDN selector will only validate that the signature is correct. It will not enforce any policy within the token (such as expiry, reuse, c-ip). However, as far as possible these fields will be copied into the corresponding OTT CDN token so that the target CDN can enforce such policies.

This currently only works for Amazon Cloudfront signed URLs, but further token schemes will be supported in future.

## More detailed info
If a Velocix HMAC token is present on the inbound request to CDN selector, the app should ensure that a valid token is present in the redirection URL. This can happen in one of the following ways:

**Case 1)** If the target CDN is Velocix, then the token is passed through into the redirect unmodified. There are a couple of ways this could happen:
- If the token is present in the inbound URL query string or path based parameters, it should be present in the redirection URL in the same format.
- If the token is present as a Cookie, then the token is added as a parameter to the redirection URL (i.e, Cookie to Querystring rewriting). This is more useful than passing through the cookie and getting caught up in Same-Origin policy restrictions. This is can be used in conjunction with the 'Rewrite Querystring parameters to Cookie' feature in order to ensure that all subsequent requests also contain the token.
(see example cases in comments)

**Case 2)** if the target CDN is Amazon Cloudfront, then the inbound token should be parsed, the signature checked, and the parameters used to create a 'signed URL' with equivalent parameters wherever possible (such as expiry time).

**Assumptions:**
- The CDN Selector will not check the validity of the token if the target CDN is Velocix. The DA will still be responsible for performing this task. However, it will check that the signature is valid before minting an equivalent Amazon signed URL.
- 'Legacy' velocix tokens are not supported



##Limitations on inbound tokens

* Must be in the Velocix HMAC format (other formats coming soon!)
* only one pathURI can be specified.
* c-ip must be a standard IPv4 CIDR format (for example, 10.52.176.0/24), or a single IPv4 address. IPv6 is not supported by Amazon Cloudfront.
* Tokens should ideally use a pathURI rather than a protohash. If a token is presented without a pathURI, the corresponding Amazon cloudfront URL will be vaild for that entire domain


## HTTP Adaptive Streaming with Amazon CloudFront
Amazon's signed URLs make no provision for adaptive streaming. To serve HLS with signed URLs you must dynamically create a m3u8 containing session-specific URLs.

However, we can still demonstrate signed URLs for a single file using Progressive download

##Example cases for Velocix
Here are some examples of how to handle Tokens for on-net clients being served by a Velocix CDN. Rules:

1. All URL based tokens are passed straight-thru without modification.
2. All Cookie based tokens are written to query-string parameters in order to survive the redirection. If necessary, the token can be put back into a Cookie by the Velocix DA using the 'rewrite auth params to cookie' feature (necessary for adaptive streaming).

Examples:

####Scenario 1) Token in querystring (pass-thru)
Input: 
http://vod.example.com/movies/chunk1.ts?authtoken=<base-64-HMAC-token>

Redirection: 
HTTP/1.1 302 Moved
Location: http://198.51.100.1/wp/vod.example.com/movies/chunk1.ts?authtoken=<base-64-HMAC-token>

####Scenario 2) Token in path with ; or , (pass-thru)
Does this token need removing from the path before passing to SSCSv2? Probably not, but needs checking

Input: http://vod.example.com/movies,authtoken=<base-64-HMAC-token>/chunk1.ts

Redirection: HTTP/1.1 302 Moved
Location: http://198.51.100.1/wp/vod.example.com/movies,authtoken=<base-64-HMAC-token>/chunk1.ts

####Scenario 3) Token in cookie (rewrite to URL parameters)

This requires the WP object to have 'rewrite authorization parameters to cookie' enabled.

Input: GET /movies/index.m3u8 HTTP/1.1
Cookie: vxtoken=<token>

Redirection: HTTP/1.1 302 Moved
Location: http://198.51.100.1/wp/vod.example.com/movies/index.m3u8?authtoken=<base-64-HMAC-token>

Velocix cache will then set a cookie on the 198.51.100.1 domain that will be valid for all subsequent requests.