`JobSource` is an ancestor to classes designed for producing [`Job`](`Job`)s bound to a given [`Application`](`Application`) and having a common nature: e. g. bound to a specific network protocol.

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

# Methods
## `addHandler (event, handler)`
## `copyHandlersTo (job)`