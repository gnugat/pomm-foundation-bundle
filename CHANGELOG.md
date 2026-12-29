# CHANGELOG

## v0.9.1: Symfony 8

* allowed Symfony 8 (Symfony 6 and 7 are still allowed)

## v0.9.0: PHP 8.4 & Pomm Foundation 5

* bumped requirement to PHP 8.4
* bumped requirement to `conserto/pomm-foundation` 5.0
* removed the `connection:persist` option, as Pomm 5 opens a new connection by default
* URL encoded the username and password given to Pomm, and allowed empty passwords
* converts `float` parameters to string, as Pomm 5 deprecates sending them without a type

> **BC break**: Pomm 5 is stricter with the values of typed parameters (e.g. `$*::int4`),
> see its [upgrade guide](https://github.com/Conserto/pomm-foundation/blob/master/UPGRADE-5.0.md)

## v0.8.1: Symfony 7

* allowed Symfony 7 (Symfony 6 is still allowed)

## v0.8.0: PHP 8.1 & Conserto's Pomm Foundation

* bumped requirement to PHP 8.1
* replaced `pomm-project/foundation`, which is abandoned,
  with its maintained fork `conserto/pomm-foundation` 3.2.4

> **Note**: the version is locked because the `connection:persist` option does
> the opposite of its documentation from 3.1 to 4.x, which was fixed in 5.0

`ConnectionQueryManager` has also been changed:

* converts `\DateTimeImmutable` parameters to string, as it does for `\DateTime`
* added type declarations to `query`

> **BC break**: classes that extend `ConnectionQueryManager` or implement
> `QueryManagerInterface` now need to have the same types in `query`:
> `query(string $sql, array $parameters = []): \Iterator`

## v0.7.0: PHP 8.0 & Symfony 6

* bumped requirement to PHP 8.0
* bumped requirements to Symfony 6

## v0.6.1: Fixed Symfony 5 TerminateEvent

* Properly changed from `PostResponseEvent` to `TerminateEvent`

## v0.6.0: PHP 7.3 & Symfony 5

* bumped requirement to PHP 7.3
* bumped requirements to Symfony 5

## v0.5.0: Using createdb and dropdb

Previously `psql` was internally used to create and drop the database,
now switched to `createdb` and `dropdb`.

New commands have been introduced (and some of them use `psql`):

* `gnugat-pomm-foundation:database:check-existence` (`g:p:ch`)
* `gnugat-pomm-foundation:database:close-connections` (`g:p:cl`)
* `gnugat-pomm-foundation:database:dump` (`g:p:du`)
* `gnugat-pomm-foundation:database:execute-file` (`g:p:ex`)
* `gnugat-pomm-foundation:database:launch-console` (`g:p:la`)
* `gnugat-pomm-foundation:database:query` (`g:p:qu`)

Finally, `ConnectionQueryManager` has been changed:

* converts `TRUE` and `FALSE` parameters to `'t'` and `'f'`
* converts `\DateTime` parameters to string following this format: `'Y-m-d H:i:s T'`

## v0.4.0: Symfony 4

* added Symfony 4 support
* removed Symfony 3 support

> **BC break**: the service alias `gnugat_pomm_foundation.query_manager` has been removed,
> use service ID `PommProject\Foundation\QueryManager\QueryManagerInterface` instead

## v0.3.1: Symfony 4 tree

* Used Symfony 4 directory tree structure

## v0.3.0: PHP 7.1

* bumped requirement to PHP 7.1
* removed addClassesToCompile for Symfony 4 compatibility
* created service `PommProject\Foundation\QueryManager\QueryManagerInterface`
  (`gnugat_pomm_foundation.query_manager` is now an alias of this service,
  to keep BC, but it will drop in future versions)

> **BC break**: void return type hints are used, making this bundle incompatible
> with applications running on PHP < 7.1

## v0.2.1: fixed CreateDatabae

Previously `CreateDatabase` would try to list databases (in order to check if it already exists)
without setting the database user, which could cause the following PostgreSQL error:

```
psql: FATAL:  role "<database_user>" does not exist
```

Now fixed!

## v0.2.0: terminate

This second version delays the closing of the database connection to the very last moment.

* fixed `gnugat-pomm-foundation:database:create` to work even if the database already exists
* fixed `gnugat-pomm-foundation:database:drop` to work even if the database doesn't exists
* added Symfony 3 support

> **BC break**: `ClosingConnectionListener` now listens to `kernel.terminate` instead of `kernel.response`.

## v0.1.1: Fixed Commands

* fixed condition to set database password
* fixed CommandTest by preventing auto exit

## v0.1.0

This first version provides a `QueryManagerInterface` implementation with the following features:

* it will open a new database connection the first time `query` is called (lazy database connection)
* it has a `shutdown` method that closes the database connection (called on `kernel.response` event by `ClosingConnectionListener`)

It also provides a command to create the database and one to close it.
