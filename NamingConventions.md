`NamingConventions` is a class which instance is used by Application's [getMethod (rq)](https://github.com/do-/node-doix/wiki/Application#getmethod-rq) to choose:
* a module from a [ModuleMap](https://github.com/do-/node-require-sliced/wiki/ModuleMap);
* then, a method from that module.

for given request parameters.

# Constructor
The argument is the bag of options, one configuration object by entity name. In this example, the `getDefaultOptions ()` result is shown, commented out. Uncommenting and altering any lines will lead to local modifications, as the whole configuration is [merge](https://github.com/do-/node-subclassable-object-merger/wiki#merge-a-b)d recursively.
```js
const {NamingConventions} = require ('doix')

const namingConventions = new NamingConventions (
//{
//  types: {
//    module: {
//      name: rq => rq.type ?? null,
//      case: 'pascal',			
//    },
//    method: {
//      name: ({action, part, id}) => 
//        action ? 'do_' + action : 
//        'get_' + (
//           part ?? (
//             id ? 'item' : 'list'
//           )
//         ),
//      case: 'camel',
//    },
//  },
//}
)
```
## Options
| Name | Type | Description |
| - | - | - |
| `name` | `Object => String` | The function returning the entity name calculated based on the object (request parameters, [`Job`](Job)'s `.rq` field), in `snake_case` |
| `case` | `String` | The case the generated name is to be translated into |

### `case` values
| Name | Description |
| - | - |
| `'camel'` | The name is translated into `theCamelCase` |
| `'pascal'` | The name is translated into `ThePascalCase` |
| `'snake'` | The name is left intact, presumed to be in `the_snake_case` |

# Methods
## `getName (entity, rq)`
Returns the `entity` name calculated based on the `rq` value, according to the configuration set during the constructor call.

`entity` should be either '`module`' or '`method`', `rq` — the request parameters ([`Job`](Job)'s `.rq` field).

## `getDefaultOptions ()`
Returns the default bag of options, as shown in the constructor example.

# Static functions
## `snakeToCamel (name, ucFirst)`
Translates the given `name` from `the_snake_case` into either `theCamelCase` (with [falsy](https://developer.mozilla.org/en-US/docs/Glossary/Falsy) `ucFirst`) or  `ThePascalCase` (otherwise).

The `name` must be a string or `null`, in the latter case the result is null.

The string must contain only lowercase Latin letters (from `'a'` to `'z'`) and underscore characters (`'_'`), but, for the sake of productivity, <u>this is not verified</u>.

All (sequences of) underscore characters (`'_'`) are stripped off.

Each character following an underscore (and the first one for a [truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy) `ucFirst`) is transposed to the upper case.