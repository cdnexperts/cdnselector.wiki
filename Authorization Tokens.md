Inbound requests can be protected with an authentication token containing a cryptographic signature. CDN Selector uses this token to check that the link was followed from a trusted source. The inbound token should be one of the supported CDN token formats; currently that is Akamai, Velocix or Amazon Cloudfront.

Whenever CDN selector receives a request it looks to see whether it contains a token for any of the supported formats. If a token is found, the signature is checked and a new token is generated that will be understood by the target CDN. 

Note that if the source token is valid for the target CDN, the token will pass through unchanged. Otherwise the a new token will be created with the equivalent policies for expiry and URL path. 

Also note that CDN selector will not enforce policies such as expiry or URL paths - we expect the target CDN to do that. CDN selector will only check that the signature is valid in order to prevent the minting of a valid outbound token in exchange for an invalid inbound token.

##Which tokens are supported?
- Akamai Secure HD Authorization Tokens, as described in the documeny 'Akamai SecureHD Policy Editor (SPE) - User’s Guide'.
- Amazon Cloudfront Signed URLs, as described here: [http://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-signed-urls-overview.html]
- Velocix HMAC tokens

##Limitations on Token Policies
Currently CDN selector will only copy across the following policies when converting tokens:

- Expiry Date/Time
- URL Path restriction (only a single value. Velocix tokens must use PathURI rather than protohash)
- IP address

Any other policies set on the inbound token will be dropped in the event that token conversion is needed.

##Limitations on inbound tokens

* Must be in the Velocix HMAC format (other formats coming soon!)
* only one pathURI can be specified.
* c-ip must be a standard IPv4 CIDR format (for example, 10.52.176.0/24), or a single IPv4 address. IPv6 is not supported by Amazon Cloudfront.
* Tokens should ideally use a pathURI rather than a protohash. If a token is presented without a pathURI, the corresponding Amazon cloudfront URL will be vaild for that entire domain
