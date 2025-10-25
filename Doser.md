`Doser` is an intermediary helper object designed for assembling series of incoming objects into arrays for following batch processing.

Those batches (portions, packs) can be limited:
* by size (with the `maxSize` option);
* by creation time (`interval`).

In general, each new batch contain data received no more than `maxSize` pieces, all not older than `interval` ms. However, the total number of elements received during that `interval` may by much larger than `maxSize`, leading to multiple batches created. `Doser` doesn't try to limit the rate here. To control the bandwidth, it is presumed to supply batches to a [LinkedQueue](https://github.com/do-/node-doix/wiki/LinkedQueue) instance: the `.pipe ()` method is provided to facilitate this.

But, in general, `Doser` is completely unaware of its output destination(s). Being an [EventEmitter](https://nodejs.org/docs/latest/api/events.html), it just publishes `{data:[...]}` objects as payload for `'data'` events.

# Usage

```js
// App Init:
const {Doser, LinkedQueue} = require ('doix')

app.myDoser = new Doser (app, {
    name: 'myDoser',
//  maxSize:  ... ,
//  interval: ... // ms
})

myDoser.pipe (new LinkedQueue (app, {
  name: 'q',
  request: {type: 'batch', action: 'process'},
}))

// Some Request Handler:

app.myDoser.push ({id: 1})

// {type: 'batch', action: 'process', data: [...{id: 1}, ...]} will be processed

```