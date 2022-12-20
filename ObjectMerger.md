`ObjectMerger` is a helper class with one main method called `merge` doing basically the same as [`Object.assign ()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign), but in a recursive manner and with array concatenation:

```js
const {ObjectMerger} = require ('doix')
const om = new ObjectMerger ()

const t1 = {
	name: 'users',
	label: 'System users',
	columns: {
		id: {TYPE: 'int'},
	},
	data: [
		{id: 1, label: 'admin'}
	],
	triggers: null,
}

const t2 = {
	name: 'users',
	label: undefined,
	columns: {
		id: {AUTO_INCREMENT: true},
		label: {TYPE: 'text'},
	},
	pk: 'id',
	data: [
		{id: 2, label: 'employee'}
	],
	triggers: {before_insert: 'RETURN;'},
}

om.merge (t1, t2) /* will be
{
	name: 'users',
	label: 'System users',
	pk: 'id',
	columns: {
		id:    {TYPE: 'int', AUTO_INCREMENT: true},
		label: {TYPE: 'text'},
	},
	data: [
		{id: 1, label: 'admin'},
		{id: 2, label: 'employee'}
	],
	triggers: {before_insert: 'RETURN;'},
})
*/
```
The main purpose of this class is to assemble pieces of application code stored in separate files subject to `require`.
# Instance properties
# Constructor
# Methods
## getType (a)
For a given non-null `a`, returns:
* `'array'` if `Array.isArray (a)`
* `'object'` if `typeof a === 'object'` ([`is-plain-obj`](https://github.com/sindresorhus/is-plain-obj#is-plain-obj) is not used here nor is [`is-plain-object`](https://github.com/jonschlinkert/is-plain-object))
* `'scalar'` otherwise (e. g. for functions)
## add (a, b, k)
## merge (a, b)
