`doix` is a node.js based framework for building middleware applications. 

The core module is pretty dependency free, so it contains only general purpose, mostly abstract classes. Their bindings to specific protocols and external libraries are implemented in multiple sibling projects:

* [doix-db](https://github.com/do-/node-doix-db) — the common part for database drivers
  * [doix-db-postgresql](https://github.com/do-/node-doix-db-postgresql) — [PostgreSQL DBMS](https://www.postgresql.org/) adapter
  * [doix-db-clickhouse](https://github.com/do-/node-doix-db-clickhouse) — [ClickHouse DBMS](https://clickhouse.com/) adapter
* [doix-http](https://github.com/do-/node-doix-http) — for building Web applications

In this package:

* Base
  * [`Application`](Application)
    * [`MethodSelector`](MethodSelector)
  * [`Job`](Job)
  * [`JobSource`](JobSource)
    * [`Queue`](Queue)
    * [`Lag`](Lag)
  * [`LifeCycleTracker`](LifeCycleTracker)
    * [`JobLifeCycleTracker`](JobLifeCycleTracker)
  * [`ResourcePool`](ResourcePool)
* Miscellaneous
  * [`Router`](Router)
  * [`ConsoleLogger`](ConsoleLogger)