## TODO - missing & desired features

* PyPy support (use psycopg2ct?)
* Verify & document supported PostgreSQL versions
* More tests for error recovery
* Simpler support for command line switches -- allow them anywhere on the line, instead of the current split between "generic arguments" and command arguments.
* reindex: Support for PRIMARY KEY/UNIQUE constraints
* cp: Allow copying between servers (pg_dump+pg_restore)?
* cp & reindex: Add progress bar
* kill: New mode to kill all "idle in transaction" connections, optionally by age?
* kill: ??? Also query pg_locks to find backends touching databases?
