`Bottleneck` is an intermediary object acting as a queue of capacity 1 while creating [Job](https://github.com/do-/node-doix/wiki/Job)s by the means of an [Application](https://github.com/do-/node-doix/wiki/Application).

It prevents a new job from being created until the previous one has not finished.