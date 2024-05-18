`Bottleneck` is an intermediary object acting as a queue of capacity 1 while creating [Job](https://github.com/do-/node-doix/wiki/Job)s.

At any moment the `Bottleneck` instance is either _free_ or _busy_:

* when _free_, it lets create a new [Job](https://github.com/do-/node-doix/wiki/Job)s by the means of the corresponding [Application](https://github.com/do-/node-doix/wiki/Application);

* when _busy_, it prevents new jobs from being created.

# Methods
## `tryCreateJob (rq = {})`
This synchronous method returns 
a new [Job](Job) instance bound to this `Application`. 