`Router` is a general purpose message processor that only forwards each incoming message to the first known child processor that is ready to accept it. 

Think Apache HTTP Server's [`<VirtualHost>`](https://httpd.apache.org/docs/current/mod/core.html#virtualhost) with multiple [`<Location>`](https://httpd.apache.org/docs/current/mod/core.html#location)s.

# Methods
## `add ({process, check})`
## `process (message)`