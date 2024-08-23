`NamingConventions` is a class which instance is used to choose:
* a module from a [ModuleMap](https://github.com/do-/node-require-sliced/wiki/ModuleMap);
* then, a method from that module.
for a given object representing a business process instance.

It represents the naming conventions mapping properties of incoming request to pieces of application code used to process it.

The default implementation maps some parameters directly to identifiers. The rules used here reproduce the inherited logic of some real applications.

Descendants of this class used in new projects can completely override these rules, not only altering naming conventions, but also totally replacing direct concatenation by some sort of annotation based lookup an so on.

But, in general, a `NamingConventions` only calculates names (as Strings), which may or may not be present in reality. Any related validation is to be performed elsewhere.

# Methods
## `getModuleName (rq)`
Must return a String meaning a key in the corresponding [ModuleMap](https://github.com/do-/node-require-sliced/wiki/ModuleMap), or `null`.

In the default implementation, returns `rq.type` if it is defined, otherwise `null`.

## `getMethodName (o)`
Must return the name of a method, registered in the corresponding [ModuleMap](https://github.com/do-/node-require-sliced/wiki/ModuleMap) for the key named `getModuleName (o)`.

In the default implementation, returns `${prefix}_${o.rq.type}` where the `prefix` is:
* `do_${o.rq.action}` if `o.rq.action` is defined, or
* `get_${o.rq.part}_of` if `o.rq.part` is defined, or
* `select` otherwise.

If `o.rq.part` is not defined but `o.rq.id` is, `o.rq.part` is counted (but not stored) as `'item'`, so `get_item_of_${o.rq.type}` is finally returned in this case.