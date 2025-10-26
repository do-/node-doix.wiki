`Doser` is an intermediary helper object designed for assembling series of incoming objects into arrays for following batch processing.

Those batches (portions, packs) can be limited:
* by size (with the `maxSize` option);
* by creation time (`interval`);

plus, explicit calls to `.flush ()` let you implement any additional slicing modes. Normally, both options are set, so each batch published contains at least one but no more than `maxSize` data items, all of them not older than `interval` ms. 

However, the total number of items received during this `interval` may be much larger than `maxSize`, leading to multiple batches created. `Doser` doesn't try to limit the rate here. To control the bandwidth, it is presumed to feed batches to a [LinkedQueue](https://github.com/do-/node-doix/wiki/LinkedQueue) instance: the `.pipe ()` method is provided to facilitate this.

Though, in general, `Doser` is completely unaware of its output destination(s). Being an [EventEmitter](https://nodejs.org/docs/latest/api/events.html), it just publishes `{data:[...]}` objects as payload for `'data'` events, so you can pass it for further processing with, say, IPC or whatever. In this case, it's up to API users to care about proper error routing and to avoid hanging event handlers.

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
app.myDoser.push ({id: 2})

app.myDoser.flush () // not needed with `maxSize` and/or `interval` set

// {type: 'batch', action: 'process', data: [{id: 1}, {id: 2}]} will be processed

// App Stop:
app.myDoser.stop ()
```