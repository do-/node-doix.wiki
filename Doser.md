`Doser` is an intermediary helper object designed for assembling series of incoming objects into arrays for following batch processing.

Those batches (portions, packs) can be limited:
* by size (with the `maxSize` option);
* by creation time (`interval`).

In general, each new batch contain data received during last `interval` ms, but no more than `maxSize` pieces.
