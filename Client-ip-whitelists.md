Each CDN may have a _client IP whitelist_ associated with it. This is a list of the network address ranges that are allowed to access the CDN.

If a CDN does not have a whitelist, or it is empty then it is assumed that any client IP is allowed to be directed to that CDN.

The IP address ranges that make up the whitelist are sourced from:
* The operator manually typing them into the Admin GUI
* [[Automatic discovery using ALTO|Client-network-location-based-CDN-selection-using-ALTO]]
...and other sources could be added in future.

When a request is received it follows the [[request flow|CDN-Selector-Request-Flow]] into _Whitelist check_, which will will perform the following operations:

[[whitelist-check.png]]

# Example use of Whitelists
Lets imagine that an ISP called TelCorp have built their own in-house CDN. They also run a TV service called TelCorpTV (www.telcorptv.com) that is accessible to anyone on the internet, regardless of whether they get their internet connection from TelCorp. However, to get the best experience for their ISP customers they would like it so that any requests emanating from their network are directed to their in-house CDN. Any subscribers from other ISPs can be better served using their global CDN service provided by Akamai.

## CDN Selector Configuration
How is this setup in CDN selector? The CDN selector is configured with 2 CDNs:

1. TelCorpCDN
2. Akamai

[[whitelistdemo-cdn-list.png]]

The TelCorpCDN has a Client IP Whitelist configured that contains all of the IP ranges belonging to the TelCorp ISP client access network. This could be one big network range, or more likely a list of many network ranges. IPv6 addresses can be used too. In this case we'll use:

* 171.12.0.0/16
* 175.19.128.0/17
* 212.13.128.0/17

[[whitelistdemo-cdn-whitelist.png]]

Next a distribution is created to represent the TV service with the following settings:
* Hostname: telcorptv.com
* CDN provider 1: TelCorpCDN
    * Hostname for TelCorpCDN: cdn.telcorptv.com 
* CDN provider 2: Akamai
    * Hostname for Akamai: 2485c7c5a705.cdn.akamai.com

[[whitelistdemo-distrib.png]]

Finally, the DNS entry for www.telcorptv.com is modified so that it resolves to the address of CDN selector.

Thats all the configuration necessary. So what happens when a request is received?

## Example request handling for a On-Net client
Peter is a TelCorp ISP subscriber with the IP address 171.12.7.231 and he uses his iPad to view the TV channel at http://telcorptv.com/channels/naturechannel.m3u8. Since this hostname now points at CDN selector, lets see how the Whitelist check in CDN selector handles the request:

* Lookup telcorptv.com in config. Found a distribution with 2 CDNs configured.
* The first choice CDN is TelCorpCDN - it has a whitelist configured so CDNSelector checks to see if 171.12.7.231 is in the whitelist. It is, so TelCorpCDN remains the first choice.
* The second choice CDN is Akamai, but it does not have a whitelist configured so it is assumed that anyone can access this CDN.
* All other checks pass OK (such as load balancing, tokens, availability, etc), so Peter's iPad is redirected to the TelCorpCDN to play out the content.

## Example request handling for a Off-Net client
Eric uses a different ISP, but also likes to watch the same channel from his iPad. Eric's IP address is 157.18.9.23. This time the request flow looks like:

* Lookup telcorptv.com in config. Found a distribution with 2 CDNs configured.
* The first choice CDN is TelCorpCDN - it has a whitelist configured so CDNSelector checks to see if 171.12.7.231 is in the whitelist. _It is not_, so remove TelCorpCDN from the list of candidate CDNs.
* The second choice CDN is Akamai is now the front-runner. It does not have a whitelist configured so it is assumed that anyone can access this CDN.
* All other checks pass OK (such as load balancing, tokens, availability, etc), so Eric's iPad is redirected to the Akamai CDN to play out the content.

#Managing Whitelists using ALTO
For large ISPs the list of network addresses could be quite large and subject to change regularly. In such cases the ISP might provide access to an ALTO service that will allow CDN selector to automatically discover and update the whitelist. 

See the page [[Client-network-location-based-CDN-selection-using-ALTO]] for more details.