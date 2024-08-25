`NamingConventions` is a class which instance is used to choose:
* a module from a [ModuleMap](https://github.com/do-/node-require-sliced/wiki/ModuleMap);
* then, a method from that module.
for a given object representing a business process instance.

It represents the naming conventions mapping properties of incoming request to pieces of application code used to process it.

The default implementation maps some parameters directly to identifiers. The rules used here reproduce the inherited logic of some real applications.

# Constructor
The argument is the bag of options, one configuration object by entity name. In this example, the `getDefaultOptions ()` result is shown, commented out. Uncommenting and altering any lines will lead to local modifications, as the whole configuration is [merge](https://github.com/do-/node-subclassable-object-merger/wiki#merge-a-b)d recursively.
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
## `getName (entity, rq)`
Returns the `entity` name calculated based on the `rq` value, according to the configuration set during the constructor call.

`entity` should be either '`module`' or '`method`', `rq` — the request parameters ([`Job`](Job)'s `.rq` field).

## `getDefaultOptions ()`
Returns the default bag of options, as shown in the constructor example.
