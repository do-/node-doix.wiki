`RequestProcessor` is a trivial [JobSource](https://github.com/do-/node-doix/wiki/JobSource) which `process` method produces and launches [Job](https://github.com/do-/node-doix/wiki/Job) instances from plain `rq` objects.

# Methods
## `process (rq)`
This method:
* creates a new `Job` instance;
* sets the argument passed as its `rq` property;
* sets up event handlers;
* launches the execution.