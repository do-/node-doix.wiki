`Queue` is an abstract [JobSource](JobSource) descendant representing a [Job](Job) factory bound to a request data source represented by the `peek` method.

When called, that method must return either `null` (the queue is empty) or an Object to be used as the `rq` property for the next [Job](Job) created.