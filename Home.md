`doix` is a node.js based framework for building middleware applications. 

The core module is pretty dependency free, so it contains only general purpose, mostly abstract classes. Their bindings to specific protocols and external libraries are implemented in multiple sibling projects:

* [doix-http](https://github.com/do-/node-doix-http) — for building Web applications
  * cookie based session providers:
    * [doix-http-cookie-jwt](https://github.com/do-/node-doix-http-cookie-jwt) — using [JSON Web tokens](https://jwt.io/)
    * [doix-http-cookie-redis](https://github.com/do-/node-doix-http-cookie-redis) — using [Redis](https://redis.io/) cache
  * bindings to Web frameworks:
    * [doix-devextreme](https://github.com/do-/node-doix-devextreme) — [DevExtreme](https://js.devexpress.com) AJAX request parser 
    * [doix-w2ui](https://github.com/do-/node-doix-w2ui) — [w2ui](https://w2ui.com/) AJAX request parser 
* [doix-db](https://github.com/do-/node-doix-db) — the common part for database drivers
  * [doix-db-postgresql](https://github.com/do-/node-doix-db-postgresql) — [PostgreSQL DBMS](https://www.postgresql.org/) adapter
  * [doix-db-clickhouse](https://github.com/do-/node-doix-db-clickhouse) — [ClickHouse DBMS](https://clickhouse.com/) adapter
* [node-doix-legacy](https://github.com/do-/node-doix-legacy) — a compatibility layer for some existing projects

In this package:

* Base
  * [`Application`](Application)
    * [`MethodSelector`](MethodSelector)
    * [`ModuleMap`](ModuleMap)
      * [`ObjectMerger`](ObjectMerger)
      * [`ModuleLoader`](ModuleLoader)
        * [`DirList`](DirList)
        * [`FilePaths`](FilePaths)
  * [`Job`](Job)
  * [`JobSource`](JobSource)
    * [`RequestProcessor`](RequestProcessor)
    * [`Bottleneck`](Bottleneck)
  * [`LifeCycleTracker`](LifeCycleTracker)
    * [`JobLifeCycleTracker`](JobLifeCycleTracker)
  * [`ResourcePool`](ResourcePool)
* Miscellaneous
  * [`Router`](Router)
  * [`ConsoleLogger`](ConsoleLogger)
  * [`PasswordShaker`](PasswordShaker) 