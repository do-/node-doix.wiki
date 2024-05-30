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
| `maxLatency` | the maximum time between since the job creation to the `end` or `error` event (if limited at all)

# Properties
| Name      | Description
| --------- | -- |
| `app`     | the [Application](Application) received as the constructor's first parameter.
| `globals` | the `Map` generated from the `globals` constructor option (empty `Map` for missing option)
| `generators` | the `Map` generated from the `generators` constructor option (empty `Map` for missing option)
| `router`     | the [Router](Router) instance this JobSource is attached to.
| `pending`    | the `Set` of [`Job`](`Job`)s created, but not yet `finished`.

# Methods
## `addHandler (event, handler)`
Adds an event handler to an internal collection.
### Parameters
| Name      | Description
| --------- | -- |
| `event`   | a String, one of [`Job`](`Job`)'s event names.
| `handler` | a `job => {...}` function to be set as handler

## `createJob (rq = {})`
Creates a new [Job](https://github.com/do-/node-doix/wiki/Job) by the means of `this.app`, applys all the local options and returns it as a result.

## `setRouter (router)`

Sets `this.router` to the argument value. Called by [router.add](https://github.com/do-/node-doix/wiki/Router#add-process-test). May be overridden for some additional setup.