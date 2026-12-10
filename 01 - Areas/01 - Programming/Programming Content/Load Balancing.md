**Load Balancer** - is a component that sits in front of a group of servers and spreads incoming requests across them. No single server gets overloaded, and if one server fails, traffic goes to the healthy ones.

*How does the LB choose?* 
The simplest rule is **round robin**: A, then B, then C, then A again. Watch the requests go out in turn.

*What if LB dies?*
For such cases there is a **standby**, which is a same LB, that shares a virtual IP with a working LB, but it is passive and works only when the primary LB does not respond. 

*What happens on a deploy?*
LB stops forwarding to one specific server, which is updating, after it is up and healthy it starts forwarding again.

*Stateless Services*
- **Sticky Session** - We can ask LB to remember where a user first landed and always send them there (usually with a cookie)
- **Session Store** - if a server where user was landing dies, he loses his session. To avoid that often session stores like **Redis** are used where every server has access.
- **JWT** - this is also an option to make user store the authentication token and make requests with it. 

- LB can balance requests by their IP addresses and ports (L4) and by the HTTP request's paths (L7)
- LB tracks how many requests each server is busy with and sends the next one to the least busy.
- LB makes health check requests and does not forward any request to an unhealthy server
