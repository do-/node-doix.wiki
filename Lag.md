`Lag` is a companion class to [JobSource](https://github.com/do-/node-doix/wiki/JobSource) for setting an extra delay before creating a new [Job](https://github.com/do-/node-doix/wiki/Job).

Basically, this is an array of possible (strictly increasing) delay `values`, in milliseconds, from which the one is fetched, depending on the (severity) `level`, increasing with each botched job and reset to zero after the first success.

# Constructor
```js
const lag = new Lag ([0, 10, 100, Infinity])
```
Normally, it's to be called by the [JobSource](https://github.com/do-/node-doix/wiki/JobSource) constructor.

The only parameter corresponds to the `values` property.`

# Properties
| Name | Type | Default | Description
| ---- | ---- | ------- | -----------
| `level` | `Number` | `0` | The current lag level
| `values` | `[Number]` | `[0]` | Possible lag values

# Methods
## `valueOf ()`
Overriding [Object.prototype.valueOf()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/valueOf), returns `values [level]`.