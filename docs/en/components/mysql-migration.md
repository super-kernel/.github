<p align="right">
  <strong>English</strong> | <a href="../../zh-CN/components/mysql-migration.md">中文文档</a>
</p>

# SuperKernel MySQL Migration

Package: [`super-kernel/mysql-migration`](https://github.com/super-kernel/mysql-migration) · [Packagist](https://packagist.org/packages/super-kernel/mysql-migration) · [Documentation index](../../../README.md)

## Purpose

`super-kernel/mysql-migration` changes the schema of a MySQL database step by step, the same way in every environment. Each step is a SQL file with a version; the commands apply the files that a database has not seen yet, in the order of their versions, and record every statement they apply in a history table of that database.

The package serves MySQL 8.0.19 or later only, the server that [`super-kernel/mysql`](mysql.md) requires; from MySQL 8.0 on, InnoDB statements that change the schema take effect completely or not at all. It applies migrations through console commands, never when a service starts, and it has no down migrations: a mistake is corrected with a new migration.

## Capabilities

### Declare migrations

`SuperKernel\MysqlMigration\Config\MysqlMigrationConfig` is a final readonly class whose public properties describe one set of migrations:

| Property | Default | Meaning |
| --- | --- | --- |
| `connection` | required | The name of the `MysqlConfig` item of `super-kernel/mysql` that applies the migrations. Its `database` holds the history table, so it must name one. |
| `directory` | `'migrations'` | The directory of the migration files, relative to the project root or absolute. Inside a packaged binary the project root is the root of its PHAR. |
| `table` | `'super_kernel_migrations'` | The history table, 1 to 64 letters, digits, underscores, or dollar signs. |
| `lockWaitTimeout` | `10` | Seconds, from `1` to `31536000`, that a statement of a run may wait for a metadata lock; the run sets it as MySQL's `lock_wait_timeout` and restores it afterwards. |

Migrations run under the settings of the MySQL item they name: its user, its time zone, and its `statementTimeout`. Give them an item of their own, with a user that may change the schema and no statement timeout, while the service keeps a user that may only read and write data. One connection is enough:

```php
<?php

declare(strict_types=1);

namespace Src\Config;

use SuperKernel\Attribute\Configuration;
use SuperKernel\Contract\MultipleConfigInterface;
use SuperKernel\Mysql\Config\MysqlConfig;
use SuperKernel\Mysql\Factory\MysqlConnectionFactory;
use SuperKernel\Pool\Capacity\CoroutineCapacity;
use SuperKernel\Pool\Config\PoolOption;

#[Configuration(MysqlConfig::class)]
final class MysqlConfigurations implements MultipleConfigInterface
{
    #[Configuration]
    public function migration(): MysqlConfig
    {
        return new MysqlConfig(
            poolOption: new PoolOption(
                factory: new MysqlConnectionFactory(),
                capacity: new CoroutineCapacity(1),
            ),
            host: '127.0.0.1',
            port: 3306,
            database: 'app',
            username: 'app_migrator',
            password: 'secret',
        );
    }
}
```

Declare the migrations in a class marked with `#[Configuration(MysqlMigrationConfig::class)]` that implements `MultipleConfigInterface`; each method marked with `#[Configuration]` returns one item, named after the method:

```php
<?php

declare(strict_types=1);

namespace Src\Config;

use SuperKernel\Attribute\Configuration;
use SuperKernel\Contract\MultipleConfigInterface;
use SuperKernel\MysqlMigration\Config\MysqlMigrationConfig;

#[Configuration(MysqlMigrationConfig::class)]
final class MysqlMigrationConfigurations implements MultipleConfigInterface
{
    #[Configuration]
    public function primary(): MysqlMigrationConfig
    {
        return new MysqlMigrationConfig(connection: 'migration');
    }
}
```

A sole item is the default. An application with several databases declares one item per database and marks the default with `default: true`; the commands take the name of another item as their argument, such as `mysql:migration:run reporting`:

```php
<?php

declare(strict_types=1);

namespace Src\Config;

use SuperKernel\Attribute\Configuration;
use SuperKernel\Contract\MultipleConfigInterface;
use SuperKernel\MysqlMigration\Config\MysqlMigrationConfig;

#[Configuration(MysqlMigrationConfig::class)]
final class MysqlMigrationConfigurations implements MultipleConfigInterface
{
    #[Configuration(default: true)]
    public function primary(): MysqlMigrationConfig
    {
        return new MysqlMigrationConfig(connection: 'migration');
    }

    #[Configuration]
    public function reporting(): MysqlMigrationConfig
    {
        return new MysqlMigrationConfig(
            connection: 'reporting_migration',
            directory: 'migrations/reporting',
            lockWaitTimeout: 30,
        );
    }
}
```

Config finds the items in the build metadata, so run `skernel build` again after adding, removing, or changing them, or use `skernel run`, which builds first.

### Write migration files

A migration is a file named `<version>_<description>.sql` in the directory of its item. The version is a positive integer, compared as a number, so `1`, `0001`, and a timestamp such as `20261219083000` are all versions, and `01` and `1` are the same one. The description has letters, digits, `_`, and `-`. Files whose names start with a dot and files of other types, such as a `README.md`, are ignored; a `.sql` file with another name, and a subdirectory, are problems that keep `run` from starting.

A file holds several statements. They are split by the rules of the `mysql` command-line client:

- a `;` ends a statement, except inside `'…'`, `"…"`, or `` `…` `` and inside comments; a backslash or a doubled quote escapes a quote;
- a line `DELIMITER //` between statements changes the delimiter, so that the `;` inside the body of a trigger, procedure, function, or event stays in it, and `DELIMITER ;` restores it;
- `-- `, `#`, and `/* */` comments are not sent, while `/*! */` and `/*+ */` are, because MySQL reads them;
- the last statement needs no delimiter, and text that holds only whitespace and comments is no statement.

```sql
-- Count how often a note changes.
ALTER TABLE notes ADD COLUMN revisions INT UNSIGNED NOT NULL DEFAULT 0;

DELIMITER //
CREATE TRIGGER notes_revise BEFORE UPDATE ON notes FOR EACH ROW
BEGIN
    SET NEW.revisions = OLD.revisions + 1;
END//
DELIMITER ;
```

Files are read as UTF-8; a byte order mark is dropped, and Windows or old Mac line endings become `\n` before the split, so a checkout with other line endings changes nothing.

Each statement must stand on its own, because a file that stopped resumes at a later statement in a new session. Statements that change the session or its transaction are refused before anything runs: `SET` of a session or user variable, `SET NAMES`, `USE`, `START TRANSACTION`, `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `RELEASE SAVEPOINT`, `XA`, `LOCK` and `UNLOCK`, `PREPARE`, `EXECUTE`, `DEALLOCATE PREPARE`, `HANDLER`, and `CREATE` or `DROP TEMPORARY TABLE`. `SET GLOBAL`, `SET PERSIST`, `SET PASSWORD`, and `SET DEFAULT ROLE` change the server or an account and are allowed. Each statement commits on its own.

### Apply and inspect

`mysql:migration:run` takes the lock of the history table, creates the table when it is missing, compares the files with their records, and applies the files that are pending, each statement once:

```text
Migrating database app: 1 file pending.
 1_create_notes.sql  2 statements  done in 0.03 s
Database app is at version 1.
```

With nothing to do, it prints `Database app is at version 1; nothing to migrate.`, or `Database app has no migrations to apply.` when no file was ever applied.

`mysql:migration:status` shows how the files and the records compare, and writes nothing, not even the history table:

```text
MySQL migrations of database app (table super_kernel_migrations)

Version Description   State          Finished at
1       create_notes  applied        2026-12-19 08:59:47
2       add_revisions failed at 2 of 2
3       add_tags      pending

2_add_revisions.sql failed at statement 2: SQLSTATE[42000]: Syntax error or access violation: 1064 ...
```

A file is `applied`, `pending`, `failed at` or `stopped at` a statement that the next run resumes with, `interrupted at` a statement whose outcome is unknown, `running at` a statement while another run holds the lock, `changed`, `missing`, or `invalid` when it cannot be split or holds a refused statement. `status` exits with status 1 when `run` would refuse to start, and with 0 otherwise, pending files included, so a deployment can check it before starting the new version.

Before any statement runs, `run` refuses to start, prints every problem, and exits with status 1 when:

- an applied statement of a file changed; comments and blank lines between statements may change;
- a recorded file is missing, or its description changed;
- a pending file has a version below the highest applied one, as when a branch with an older version is merged after a newer one was applied;
- two files share a version, a `.sql` file is misnamed, the directory holds a subdirectory, or a file cannot be read, is not UTF-8, cannot be split, holds no statement, or holds a refused statement;
- a file stopped during a statement whose outcome is unknown.

### Failures and repairs

A statement that fails stops the run with status 1. The file is recorded as failed at that statement, with the error:

```text
Migrating database app: 2 files pending.
 2_add_revisions.sql  2 statements
2_add_revisions.sql failed at statement 2 of 2, line 5: SQLSTATE[42000]: Syntax error or access violation: 1064 ...
Statement 1 of it is applied. Correct statement 2 or a later one and run the migrations again; statement 1 must stay as it is.
```

Statements before it took effect and stay applied; MySQL 8.0 undoes the one that failed completely. Correct that statement or a later one and run again: the run checks that the applied statements are unchanged and resumes at the failed one.

```text
Migrating database app: 2 files pending.
 2_add_revisions.sql  resumed at statement 2 of 2  done in 0.02 s
 3_add_tags.sql       1 statement                  done in 0.03 s
Database app is at version 3.
```

When the connection is lost or a statement takes longer than the item's `statementTimeout`, whether the statement took effect is unknown. The run stops, the file stays `interrupted`, and later runs refuse it until you look at the database and record what you find:

```text
The MySQL item migration ends statements after 30 s; a longer one leaves its file waiting for mysql:migration:repair.
Migrating database app: 1 file pending.
 4_backfill_tags.sql  3 statements
4_backfill_tags.sql stopped during statement 2 of 3, line 4: A MySQL statement took longer than its timeout of 30 s; its connection is closed.
Whether statement 2 took effect is unknown. Check the database, then record it with mysql:migration:repair --applied or --not-applied.
```

```text
$ skernel run mysql:migration:repair --applied
4_backfill_tags.sql: statement 2 recorded as applied; the next run continues at statement 3.

$ skernel run mysql:migration:repair --not-applied
4_backfill_tags.sql: statement 2 recorded as not applied; the next run continues with it.
```

`repair` refuses while a run holds the lock, when no file is interrupted, and when the file is missing or changed since the statement started. When the recorded statement is the last one, the file becomes applied.

### Concurrent runs and metadata locks

A run holds a named lock, `GET_LOCK` on `mysql-migration:<database>.<table>`, so that a second run of the same migrations, from another container of a deployment for example, prints `Another migration run holds the lock of app; waiting.` and waits without a limit; it then finds the files applied. The server releases the lock when the session that holds it ends. Put a limit on the waiting in the deployment, such as `timeout`, if it needs one.

A statement that changes a table needs a metadata lock on it, which waits for every open transaction that used the table. MySQL waits a year by default, and every later query on the table queues behind the waiting statement. During a run, `lock_wait_timeout` is the item's `lockWaitTimeout`, so such a statement fails after that many seconds; the file is recorded as failed, and the next run retries the statement.

### Packaged binaries

`skernel package` copies the project, its `migrations/` directory included, into the binary, and the commands read the files from there: `./target/app mysql:migration:run` applies the migrations that the binary was built with, wherever it runs. A package leaves out what `export-ignore` in the root `.gitattributes` and `archive.exclude` in `composer.json` exclude, so keep the migration directory out of both. The binary must reach MySQL with the settings of its items.

The commands run in a coroutine scheduler of their own that hooks only the TCP and Unix sockets that MySQL needs; Swoole's file hooks would make a packaged binary read wrong bytes from its own PHAR.

## Errors

Problems with the files and the history are printed, and `run` and `status` exit with status 1:

| Situation | Message |
| --- | --- |
| A `.sql` file with another name | `add_tags.sql is not named <version>_<description>.sql.` |
| A version of 0 or above the largest integer | `0_init.sql needs a version between 1 and 9223372036854775807.` |
| A subdirectory | `The migration directory holds a subdirectory, 2026/; migrations are not read from subdirectories.` |
| Two files of one version | `01_b.sql and 1_a.sql share version 1.` |
| A file that cannot be split | `3_add_flags.sql, line 9: a quoted string is not closed.`, or a quoted identifier or a comment, or `DELIMITER comes before the statement above it ends.`, or `DELIMITER needs a delimiter without a backslash.` |
| A refused statement | `3_add_flags.sql, statement 2 at line 5: SET changes the session, which a resumed file would lose; each statement must stand on its own.` |
| A file without statements, unreadable, or not UTF-8 | `5_empty.sql holds no statement.`, `5_empty.sql cannot be read.`, or `5_empty.sql is not UTF-8.` |
| A changed applied file | `1_a.sql changed after its statements took effect; restore it, and change the schema with a new migration instead.` |
| A renamed recorded file | `3_d.sql was recorded as c; restore its name.` |
| A missing recorded file | `Version 3 (c) is recorded, but its file is missing; restore it.` |
| A pending file below the applied versions | `2_b.sql is pending, but version 3 is already applied; give it a version above 3.` |
| An interrupted file | `1_slow.sql stopped during statement 2 of 3; whether it took effect is unknown. Check the database, then record it with mysql:migration:repair --applied or --not-applied.` |

Failures before the comparison raise an exception that the console renders:

| Situation | Exception and message |
| --- | --- |
| No `MysqlMigrationConfig` item | `SuperKernel\Config\Exception\ConfigurationNotFoundException`: `No MySQL migration item is declared; declare a MysqlMigrationConfig with #[Configuration].` |
| An unknown item name | `ConfigurationNotFoundException`: `No MySQL migration item is named reporting.` |
| Several items and no default, without a name | `ConfigurationNotFoundException`: `Configuration contract SuperKernel\MysqlMigration\Config\MysqlMigrationConfig has multiple items but no default item is declared.` |
| An invalid setting | `SuperKernel\MysqlMigration\Exception\InvalidMysqlMigrationConfigurationException`, such as `The MySQL migration table must be 1 to 64 letters, digits, underscores, or dollar signs.` or `The MySQL migration lock wait timeout must be between 1 and 31536000 seconds.` |
| A MySQL item that is not declared | `InvalidMysqlMigrationConfigurationException`: `The MySQL migration item names the MySQL item migration, which is not declared.` |
| A MySQL item without a database | `InvalidMysqlMigrationConfigurationException`: `The MySQL item migration names no database, which MySQL migrations need for their history table.` |
| A missing directory | `SuperKernel\MysqlMigration\Exception\MysqlMigrationException`: `The migration directory /srv/app/migrations does not exist.` |
| MySQL older than 8.0.19, or MariaDB | `MysqlMigrationException`: `MySQL migrations need MySQL 8.0.19 or later; the server reports 8.0.18.` |
| A command run inside a coroutine | `MysqlMigrationException`: `The MySQL migration commands need a coroutine scheduler of their own and cannot run in a coroutine.` |

## Relation to other packages

- [`super-kernel/mysql`](mysql.md) provides the `MysqlConfig` items, the connections, and the statement timeouts that the migrations run under.
- [`super-kernel/config`](config.md) finds the `#[Configuration]` sources of both packages, names and keeps their items, and selects the defaults.
- [`super-kernel/command`](command.md) registers the three commands, which [`super-kernel/framework`](framework.md) runs.
- SKERNEL builds the metadata in which the items and commands are found, runs the commands with `skernel run`, and packages the migrations into a binary with `skernel package`.

## What not to do

**Do not change an applied migration.** Every environment that applied it keeps its old statements, and `run` refuses the changed file. Write a new migration that changes the schema further.

**Do not renumber or delete applied files.** The history refers to them by version and description. Keep every applied file in the directory for as long as the history exists.

**Do not apply migrations when the service starts.** Several instances would wait for each other, and a failure would stop the service instead of the deployment. Run `mysql:migration:run` as a step of the deployment, and `mysql:migration:status` to check it.

**Do not run migrations as the service's user, or under its statement timeout.** A user that may change the schema is more than the service needs, and a statement that outlives a timeout leaves its file waiting for a repair. Declare an item of their own.

**Do not repair a statement without looking at the database.** `--applied` and `--not-applied` record what you say. Check whether the table, column, index, or rows that the statement changes exist before choosing.

**Do not rely on the session in a migration.** `SET` and `USE` are refused, and a value that a statement stores in a user variable is gone when the file resumes. Write each statement so that it works alone, such as by naming the database in it.

**Do not change MyISAM or other non-InnoDB tables in a migration that must not stop halfway.** Their statements that change the schema are not atomic, so a failed one can leave a partial change that the file cannot simply resume from.
