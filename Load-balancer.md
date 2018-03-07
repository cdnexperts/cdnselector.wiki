CDN Selector's load balancer can be used to spread load across multiple CDNs. The operator can configure the percentage of requests that should be sent to each CDN.

An example use case would be that an operator wants to send 90% of their traffic to their main CDN provider, but keep 10% going to the backup CDN to ensure that the content remains fresh in the caches.


## Configuring Load Balancing
You can enable the load balancer feature on a per-distribution basis using the admin GUI. 

Edit a distribution, and set the _Selection Mode_ to 'Loadbalance':

[[loadbalancing-enable.png]]

Notice that the list of providers is now color coded, and a bar appears that allows you to partition load between each of the active CDN providers. You can drag the arrows to re-size the partitions and the list should update.

Dragging the order of the CDN providers is still possible, but its only use is to move them to and from the _Inactive CDN providers_ section.

[[loadbalancing-editor.png]]

## Treating on-net customers differently
ISP operators that have in-house CDNs might want to use the load balancer for all their off-net traffic, but have their on-net customers always use the in-house CDN (unless it is out of service).

Such an operator would have a CDN configured with a [[Client IP whitelist|Client-IP-Whitelists]] identifying which network ranges are considered on-net. For such CDNs, clicking the _Configure_ button reveals an option to _Override loadbalancer for whitelisted IPs_. 

[[loadbalancer-override.png]]

Selecting this option will ensure that if the client IP matches the whitelist then this CDN will have priority over all others. Unless the CDN is unavailable for some other reason (such as the Server-side cache selection failing) then this CDN will always be used for on-net customers.

If there are two or more CDNs configured with whitelists and the client's IP resides in more than one whitelist, then each of these CDNs will be given highest priority and the load balancer will apply the usual load balancing algorithms to this subset of CDNs to determine which should handle the request. This might be useful if an ISP had 2 or more in-house CDNs capable of delivering the content (perhaps a trial of a new CDN vendor).

## Handling outages
The load balancer does not have the final say in determining whether a request goes to a specific CDN. It simply recommends an order of priority of the CDNs based on targets set by the operator. The load balancer sits in the [[request flow|CDN-Selector-Request-Flow]] upstream of the CDN availability check, so there is always the chance that the first choice CDN will be rejected due to it being unavailable.

The load balancer monitors which CDN was actually used so that it can maintain a counters on how much load is sent to each CDN. If a CDN is not receiving traffic for some reason, then the load balancer will notice that the CDN is behind its target and will try to push more traffic towards it in order to re-balance. This means that when the CDN comes back into service there will be a short period where most requests are sent to it in order to rebalance the load.

If a CDN has been unavailable for several hours then it might take hours or days to re-balance. For this reason, the load balancer only tries to reach the target load over a short period (60 seconds by default), before resetting all counters to 0.

## Sticky Sessions
In most cases CDN selector has no need to be concerned with sessions, since with most clients the initial redirect causes all subsequent requests to be sent directly to the target CDN. 

However, some players (notably Flash player) continue to send subsequent links back to the original domain after following a relative link. This means that in the case of adaptive video playback, each video segment could potentially be served by a different CDN. This might be OK from the consumer's point of view, but for any CDN operator or Service Provider who performs log analysis it will make it very difficult to piece together the original session.

For this reason, CDN Selector load balancer is 'Sticky'. If several requests from the same client are received in a short period of time then the client will (usually) be sent to the same CDN. This is implemented as follows:
* When CDN selector sends a redirection, it sets a Cookie indicating which CDN should be used for subsequent requests
* The Cookie has a validity time of 30 seconds (configurable)
* The Cookie is restricted to the same path as the current request, such that if a different video (or other resource) is requested then this will be considered a separate session.
* The next request from the client will send the Cookie, which requests (but does not require) CDN selector to use a particular CDN.
* If the requested CDN is enabled an able to service the request (according to Server Side Cache selection, if enabled) then the same CDN is used. Otherwise the next highest choice CDN will be used instead.
 
## Load balancing algorithm 
Inputs to the load balancer are: 
* Target load percentages for each distribution, as configured in the Admin GUI.
* Actual load percentages for each distribution, which are received whenever the final choice of CDN is made at the end of the [[request flow|CDN-Selector-Request-Flow]].

When a request is received, a list of candidate CDNs is passed into the load balancer along with some context such as the distribution configuration. The following takes place:

* Check that load balancing is enabled for this distribution. If not then return the list of CDNs unaltered.
* For each candidate CDN:
    * Calculate the _loadDelta_, which is _percentTarget_ - _percentActual_. A positive result means that this CDN has not received enough traffic, whereas a negative means it has had too much. This value can be used for sorting the list of CDNs; but first...
    * If the _override load balancer for whitelisted clients_ setting is enabled, and the client IP resides within the whitelist for this CDN then add 200 to the _loadDelta_
* Sort the list of candidate CDNs based on numerically descending order of loadDelta.

Output:
A re-ordered list of CDNs, which is passed on to the next step in the [[request flow|CDN-Selector-Request-Flow]]. At the end of the request flow, the actual CDN that was used will be fed back into the Load Balancer so that it can update the Actual load percentages.

[[loadbalancing-request-flow.png]]