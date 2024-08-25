`NamingConventions` is a class which instance is used to choose:
* a module from a [ModuleMap](https://github.com/do-/node-require-sliced/wiki/ModuleMap);
* then, a method from that module.
for a given object representing a business process instance.

It represents the naming conventions mapping properties of incoming request to pieces of application code used to process it.

The default implementation maps some parameters directly to identifiers. The rules used here reproduce the inherited logic of some real applications.

# Constructor
The argument is the bag of options, one configuration object by entity name. In this example, all default options are shown, commented out.
```js
const {NamingConventions} = require ('doix')

const namingConventions = new NamingConventions (
//{
//  module: {
//    name: rq => rq.type ?? null,
//    case: 'pascal',			
//  },
//  method: {
//    name: ({action, part, id}) => 
//      action ? 'do_' + action : 
//      'get_' + (
//         part ?? (
//           id ? 'item' : 'list'
//         )
//       ),
//    case: 'camel',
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
## `getModuleName (rq)`
Must return a String meaning a key in the corresponding [ModuleMap](https://github.com/do-/node-require-sliced/wiki/ModuleMap), or `null`.

In the default implementation, returns `rq.type` if it is defined, otherwise `null`.

## `getMethodName (rq)`
Must return the name of a method, registered in the corresponding [ModuleMap](https://github.com/do-/node-require-sliced/wiki/ModuleMap) for the key named `getModuleName (rq)`.

In the default implementation, returns `${prefix}_${rq.type}` where the `prefix` is:
* `do_${rq.action}` if `rq.action` is defined, or
* `get_${rq.part}_of` if `rq.part` is defined, or
* `select` otherwise.

If `rq.part` is not defined but `rq.id` is, `rq.part` is counted (but not stored) as `'item'`, so `get_item_of_${rq.type}` is finally returned in this case.