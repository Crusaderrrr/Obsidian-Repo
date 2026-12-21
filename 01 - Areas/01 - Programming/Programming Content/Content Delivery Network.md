**CDN** is an architecture feature that is used when we have many users that request the same thing, image for example. 

In order to **lower** the **response time** and the **load** on our server, we can set *Edges* in the countries from where we get most traffic. 
- Edges are caching the images 
- That way the response time becomes less, since it does not need to get to the server itself (only on a missing cache)
- if we have too many Edges, we add *Shield*, to which all edges redirect the response on a miss (when we update the image for example)
- we should **NEVER** cache pages that contain personal data (cart, profile, etc.)