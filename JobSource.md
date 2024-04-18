`JobSource` is an ancestor to classes designed for producing [`Job`](`Job`)s:
* bound to a given [`Application`](`Application`) and 
* all having some common nature (e. g. SOAP HTTP requests coming to a given endpoint).

Basically, this is a collection of event handers:
* initially filled up from the `on` option;
* optionally extended with the `addHandler` method

that can be set to a `job` all at once.

`JobSource` have no special method to actually produce [`Job`](`Job`)s. `this.app.createJob ()` must be used for this. The naming is up to descendant implementations, but normally, the `process ()` name is preferred, for compatibility with [Router](Router). The `process ()` method, if implemented, is presumed to call `job.toComplete ()`.

Prior to calling `job.toComplete ()`, other than adding event handlers, `JobSource`s can set any `job`'s properties, manipulate its prototype and so on.

# Constructor
```js
const botchedJob = new JobSource (app, {
	on: {
		start: j => j.fail (Error ('OK')),
		error: [
			j => {/* handler code 1 */},
			j => {/* handler code 2 */},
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
| `globals` | an object of properties to be injected in each new job as is. For function valued properies, this works like using mixins.
| `generators` | an object of functions to calculate properties (called without any parameters) injected in each new job
| `on` | a bag of event handlers

# Properties
| Name      | Description
| --------- | -- |
| `app`     | the [Application](Application) received as the constructor's first parameter.
| `globals` | the `Map` generated from the `globals` constructor option (empty `Map` for missing option)
| `generators` | the `Map` generated from the `generators` constructor option (empty `Map` for missing option)
| `router`     | the [Router](Router) instance this JobSource is attached to.

# Methods
## `addHandler (event, handler)`
Adds an event handler to an internal collection.
### Parameters
| Name      | Description
| --------- | -- |
| `event`   | a String, one of [`Job`](`Job`)'s event names.
| `handler` | a `job => {...}` function to be set as handler

## `copyHandlersTo (job)`

Sets event handlers from the internal collection to the given `job`. Existing `job`'s handlers are left intact. New handlers are set in the order they were added to the `JobSource`.

Injects all `golbals` and properties calculated by `generators`.

## `setRouter (router)`

Sets `this.router` to the argument value. Called by [router.add](https://github.com/do-/node-doix/wiki/Router#add-process-test). May be overridden for some additional setup.