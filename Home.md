`doix` is (yet another) node.js middleware framework.

# tl;dr

For a kick start, build a simple Web service with [doix-http](https://github.com/do-/node-doix-http/wiki).

Probably, at some point you'll need database connectivity: then use [doix-db](https://github.com/do-/node-doix-db/wiki).

# Description

Unlike many similar pieces of software, `doix` is not at all Web centric. The point here is to build systems that process incoming requests (not just HTTP ones, but anything considered a request) using [pooled](https://github.com/do-/node-doix/wiki/ResourcePool) resources, in a manageable and observable way, using a fixed, though very configurable, workflow: from fetching request details to cleaning things up.

## More on the workflow

Each request is handled by a one-off object called [job](https://github.com/do-/node-doix/wiki/Job) which asynchronous [`job.outcome ()`](https://github.com/do-/node-doix/wiki/Job#outcome-) method implements the whole process: it
* initializes the job (injects resources, adjusts the request details);
* selects the right business method from the [application](https://github.com/do-/node-doix/wiki/Application)'s [modules](https://github.com/do-/node-require-sliced/wiki/ModuleMap) according to its [naming conventions](https://github.com/do-/node-doix/wiki/NamingConventions);
* executes it in the context of the job;
* frees the resources used and signals the completion.

The main step is invoking a business method: one per job. All methods possibly called by a job belong to [modules](https://github.com/do-/node-require-sliced/wiki/ModuleMap) of the hosting [application](https://github.com/do-/node-doix/wiki/Application). The exact method to call is determined by applying the [application](https://github.com/do-/node-doix/wiki/Application)'s [naming conventions](https://github.com/do-/node-doix/wiki/NamingConventions) to the request content.

Other than that, the job's lifecycle includes adjusting the request, validating / sanitating it, reporting the result obtained or the error caught, disposing all resources possibly used. As one [Job](https://github.com/do-/node-doix/wiki/Job) class serves all kinds of requests, all these tasks are subject to per instance configuration: it's set up by each specific job [source](https://github.com/do-/node-doix/wiki/JobSource). The point here is to isolate routine work: the application developer mostly implements the pure business logic as [modules](https://github.com/do-/node-require-sliced/wiki/ModuleMap) code, all the rest being provided by the framework and its global configuration.

For instance, in `doix`, the whole data processing is [transparently logged](https://github.com/do-/node-events-to-winston): each meaningful event related to a request is communicated to [winston](https://github.com/winstonjs/winston), tagged for later analysis. Related events have related tags (e. g. messages from jobs coming from the same source have IDs with a common prefix).

The job's time to live can be limited, and both ways. First, the maximum latency can be configured for any [job source](https://github.com/do-/node-doix/wiki/JobSource), to cause errors on expiration. On the other hand, the special source class, [`Queue`](https://github.com/do-/node-doix/wiki/Queue), 
 lets implement a sequential single threaded request processing with a controlled throughput.

Although `doix` is designed to work with HTTP as the prime source of incoming messages, its core is mostly abstract and protocol agnostic, but there is a series of specific companion modules, e. g. [`doix-http`](https://github.com/do-/node-doix-http) featuring the [WebService](https://github.com/do-/node-doix-http/wiki/WebService) class: a source of [jobs](https://github.com/do-/node-doix/wiki/Job) bound to an HTTP listener.

Similarly, the base library contains no example of the aforementioned [resource pools](https://github.com/do-/node-doix/wiki/ResourcePool). They are basically supposed to be wrappers around database drivers, so, to avoid adding unnecessary dependencies, such pieces of code are maintained separately: for example, [`doix-db-postgresql`](https://github.com/do-/node-doix-db-postgresql).