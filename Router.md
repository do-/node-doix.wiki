`Router` is a general purpose message processor that only forwards each incoming message to the first known child processor that is ready to accept it. 

Think Apache HTTP Server's [`<VirtualHost>`](https://httpd.apache.org/docs/current/mod/core.html#virtualhost) with multiple [`<Location>`](https://httpd.apache.org/docs/current/mod/core.html#location)s.

# Methods
## `add ({process, check})`
Registers a new child message processor. It must be an object with two methods:
* required `process (message)` — to actually process it;
* optional `check (message)` — to detect if the message is acceptable for this processor.

The argument are not required to inherit from any common ancestor. It may be an ad hoc object with two lambda valued properties. On the other hand, any `Router` instance fits too: routers can be nested.

## `process (message)`