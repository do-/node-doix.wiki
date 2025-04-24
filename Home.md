`doix` is (yet another) node.js middleware framework.

# tl;dr

For a kick start, you may build a simple Web service with [doix-http](https://github.com/do-/node-doix-http/wiki).

Probably, at some point you'll need database connectivity: then use [doix-db](https://github.com/do-/node-doix-db/wiki).

# Description

Unlike many similar pieces of software, `doix` is not at all Web centric. The point here is to build systems that process incoming requests (not just HTTP ones, but anything considered a request) using [pooled](https://github.com/do-/node-doix/wiki/ResourcePool) resources, in a manageable and observable way, using a fixed, though very configurable, workflow.

## The workflow

Each `request` is handled by a one-off object called [job](https://github.com/do-/node-doix/wiki/Job) which asynchronous [`job.outcome ()`](https://github.com/do-/node-doix/wiki/Job#outcome-) method implements the whole process: it
* initializes the job (injects resources, adjusts the request details);
* selects the right business method from the [application](https://github.com/do-/node-doix/wiki/Application)'s [modules](https://github.com/do-/node-require-sliced/wiki/ModuleMap) according to its [naming conventions](https://github.com/do-/node-doix/wiki/NamingConventions);
* executes it in the context of the job;
* frees the resources used and signals the completion.

## Logging

The whole data processing is [transparently logged](https://github.com/do-/node-events-to-winston): each meaningful event related to a `request` is communicated to [winston](https://github.com/winstonjs/winston), tagged for later analysis. Related events have related tags (e. g. messages from jobs coming from the same source have IDs with a common prefix).

## Throttling

The number of jobs executed simultaneously can be limited at the level of [JobSource](https://github.com/do-/node-doix/wiki/JobSource) (e. g. a [WebService](https://github.com/do-/node-doix-http/wiki/WebService)).

The job's time to live can also be limited, and both ways. First, the maximum latency can be configured for any [JobSource](https://github.com/do-/node-doix/wiki/JobSource), to cause errors on expiration. On the other hand, the special source class, [`Queue`](https://github.com/do-/node-doix/wiki/Queue), 
 lets implement a sequential single threaded request processing with a controlled throughput.

Although `doix` is designed to work with HTTP as the prime source of incoming messages, its core is mostly abstract and protocol agnostic, but there is a series of specific companion modules, e. g. [`doix-http`](https://github.com/do-/node-doix-http) featuring the [WebService](https://github.com/do-/node-doix-http/wiki/WebService) class: a source of [jobs](https://github.com/do-/node-doix/wiki/Job) bound to an HTTP listener.

Similarly, the base library contains no example of the aforementioned [resource pools](https://github.com/do-/node-doix/wiki/ResourcePool). They are basically supposed to be wrappers around database drivers, so, to avoid adding unnecessary dependencies, such pieces of code are maintained separately: for example, [`doix-db-postgresql`](https://github.com/do-/node-doix-db-postgresql).