`JobSource` is an ancestor to classes designed for producing [`Job`](`Job`)s bound to a given [`Application`](`Application`) and having a common nature: e. g. bound to a specific network protocol.

Basically, this is a collection of event handers:
* initially filled up from the `on` option;
* optionally extended with the `addHandler` method

that can be set to a `job` all at once.

`JobSource` have no special method to actually produce [`Job`](`Job`)s. `this.app.createJob ()` must be used for this. The naming is up to descendant implementations, but normally, the `process ()` name is preferred, for compatibility with [Router](Router).

# Constructor
```js
const botchedJob = new JobSource (app, {
	on: {
		start: j => j.fail (Error ('OK')),
		error: [
			j => {/* hander code 1 */},
			j => {/* hander code 2 */},
		]
	},
})
```
## Parameters
| Name      | Description
| --------- | -- |
| `app`     | an [Application](Application) instance.
| `options` | a bag of options (see below)

### Options
| Name | Description
| ---- | -- |
| `on` | a bag of event handlers

# Properties
| Name      | Description
| --------- | -- |
| `app`     | the [Application](Application) received as the constructor's first parameter.

# Methods
## `addHandler (event, handler)`
Adds an event handler to an internal collection.
### Parameters
| Name      | Description
| --------- | -- |
| `event`   | a String, one of [`Job`](`Job`)'s event names.
| `handler` | a `job => {...}` function to be set as handler

## `copyHandlersTo (job)`

Sets event handlers from the internal collection to the given `job`. Existing `job`'s handlers are left intact. New handlers are set in the order they were added to the `JobSource`. Existing `job`'s handlers are left intact.