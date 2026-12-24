<p align="right">
  <strong>English</strong> | <a href="../../zh-CN/components/mysql.md">中文文档</a>
</p>

# SuperKernel MySQL

Package: [`super-kernel/mysql`](https://github.com/super-kernel/mysql) · [Packagist](https://packagist.org/packages/super-kernel/mysql) · [Documentation index](../../../README.md)

## Purpose

`super-kernel/mysql` connects SuperKernel applications to MySQL through PDO and pdo_mysql. The application declares one or more named connections; the package validates them, keeps one pool of `super-kernel/pool` per connection, and gives each coroutine one `Database` per connection name, whose connection returns to the pool when the coroutine ends. The server must be MySQL 8.0 or later.

Applications use it in two ways that share connections and transactions: SQL with bound values through `Database`, and entity classes that attributes map to tables through `EntityManager`. A query builder, relations between entities, lazy loading, composite keys, read/write splitting, and a static proxy are not provided; [`super-kernel/mysql-migration`](mysql-migration.md) applies schema migrations.

## Capabilities

### Declare connections

`SuperKernel\Mysql\Config\MysqlConfig` is a final readonly class whose public properties hold one server's settings:

| Property | Default | Meaning |
| --- | --- | --- |
| `poolOption` | required | The `PoolOption` of `super-kernel/pool` that this connection's pool uses, with a `MysqlConnectionFactory` as its factory. |
| `host` | `'127.0.0.1'` | The server's host name or address; `localhost` connects through the default Unix socket. |
| `port` | `3306` | The TCP port, from `1` to `65535`. |
| `database` | `null` | The default schema, or none. |
| `username` | `'root'` | The user name. |
| `password` | `null` | The password, which stack traces never show. |
| `charset` | `'utf8mb4'` | The character set of the connection. |
| `collation` | `null` | A collation for the character set; `null` keeps the character set's default. |
| `timezone` | `null` | The session time zone, an offset such as `+08:00` or a zone name such as `UTC` that PHP also knows. Dates are exchanged in it; `null` keeps the server's zone and exchanges dates in PHP's default zone. |
| `connectTimeout` | `1` | Whole seconds allowed to establish a connection, from the TCP connection through the server's handshake to the session settings. |
| `statementTimeout` | `null` | Seconds, at least `0.001`, that a statement or a transaction command may take before it is ended and its connection closed; `null` sets no limit. |

Declare the items in a class marked with `#[Configuration(MysqlConfig::class)]` that implements `SuperKernel\Contract\MultipleConfigInterface`. Each public method without parameters that is marked with `#[Configuration]` returns one item, named by the method name. With one item, it is the default; with several, `#[Configuration(default: true)]` marks the default. An unknown name never falls back to another item. `super-kernel/config` finds the class, creates each item when it is first needed, and keeps that object.

`SuperKernel\Mysql\Config\MysqlOptionLoader::get($name)` returns an item after checking its settings, on every request, without opening a connection. Give every item its own `PoolOption` and its own `MysqlConnectionFactory`; a pool option that serves two items is refused.

A configuration with a default connection and an archive connection, saved as `src/Config/MysqlConfigurations.php`:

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
    #[Configuration(default: true)]
    public function primary(): MysqlConfig
    {
        return new MysqlConfig(
            poolOption: new PoolOption(
                factory: new MysqlConnectionFactory(),
                capacity: new CoroutineCapacity(16),
                maxConnections: 16,
                waitTimeout: 0.5,
            ),
            host: '127.0.0.1',
            port: 3306,
            database: 'shop',
            username: 'shop',
            password: 'secret',
            timezone: '+00:00',
        );
    }

    #[Configuration]
    public function archive(): MysqlConfig
    {
        return new MysqlConfig(
            poolOption: new PoolOption(
                factory: new MysqlConnectionFactory(),
                capacity: new CoroutineCapacity(4),
                maxConnections: 4,
            ),
            database: 'shop_archive',
            username: 'shop',
            password: 'secret',
            timezone: '+00:00',
        );
    }
}
```

The examples below use these tables:

```sql
CREATE TABLE customers (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(80) NOT NULL, orders INT NOT NULL DEFAULT 0, joined_at DATETIME(6) NOT NULL);
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, customer_id INT NOT NULL, amount DECIMAL(10, 2) NOT NULL);
```

### Run SQL

`SuperKernel\Mysql\Factory\MysqlFactory::get(?string $name = null): Database` returns the current coroutine's `Database` for an item; `null` selects the default. Receive the factory through constructor injection, and call `get()` where the database is used.

| Method of `Database` | Result |
| --- | --- |
| `select($sql, $bindings, $timeout)` | Every row, as arrays keyed by column name. |
| `selectOne($sql, $bindings, $timeout)` | The first row, or `null`. |
| `scalar($sql, $bindings, $timeout)` | The first column of the first row, or `null`. |
| `execute($sql, $bindings, $timeout)` | The number of rows that changed; a row that already held the values does not count. |
| `lastInsertId()` | The AUTO_INCREMENT value that the latest statement generated, or `'0'`. |
| `timeZone()` | The zone in which dates are exchanged. |
| `pdo()` | The native `Pdo\Mysql` handle; the connection is then closed instead of reused when the coroutine ends. |

The server prepares every statement, one per call; several statements in one string are refused. Bindings are a list for `?` placeholders or a map for `:name` placeholders:

| PHP value | MySQL receives |
| --- | --- |
| `null` | `NULL` |
| `int`, `string` | The value. |
| `bool` | `1` or `0`. |
| `float` | An exact binary DOUBLE; INF and NAN are refused. |
| `DateTimeInterface` | Its date and time in the zone that `timeZone()` returns, with microseconds when it has any. |
| `BackedEnum` | The case's value. |

Rows hold integers as `int`, and FLOAT and DOUBLE columns as `float`; DECIMAL, date and time, and JSON columns come as strings. A failed statement raises `SuperKernel\Mysql\Exception\MysqlQueryException`, whose `sqlState` and `driverCode` hold the SQLSTATE and the MySQL error number, such as `23000` and `1062` for a duplicate key.

A service that records orders, saved as `src/Shop/OrderBook.php`:

```php
<?php

declare(strict_types=1);

namespace Src\Shop;

use SuperKernel\Attribute\Provider;
use SuperKernel\Mysql\Database;
use SuperKernel\Mysql\Factory\MysqlFactory;

#[Provider(OrderBook::class)]
final readonly class OrderBook
{
    public function __construct(private MysqlFactory $mysql)
    {
    }

    public function place(int $customerId, string $amount): int
    {
        return $this->mysql->get()->transaction(static function (Database $database) use ($customerId, $amount): int {
            $database->execute('INSERT INTO orders (customer_id, amount) VALUES (?, ?)', [$customerId, $amount]);
            $orderId = (int) $database->lastInsertId();
            $database->execute('UPDATE customers SET orders = orders + 1 WHERE id = ?', [$customerId]);

            return $orderId;
        });
    }

    /** @return list<array<string, mixed>> */
    public function of(int $customerId): array
    {
        return $this->mysql->get()->select(
            'SELECT id, amount FROM orders WHERE customer_id = :customer ORDER BY id',
            ['customer' => $customerId],
        );
    }
}
```

### Transactions

`transaction(callable $callback)` runs the callback with the database, commits when it returns, rolls back when it throws, rethrows the failure, and returns the callback's result. Inside an active transaction it sets a savepoint instead, so a nested `transaction()` can fail on its own while the outer one continues. `beginTransaction()`, `commit()`, `rollBack()`, `inTransaction()`, and `transactionLevel()` control the same transactions by hand.

A `transaction()` callback must commit or roll back only the transactions it begins. When it ends the transaction it runs in, or leaves one open, `transaction()` raises `LogicException`, rolls back what the callback left open, and never commits a transaction that it did not begin.

When the server ends a transaction itself, as on a deadlock (SQLSTATE `40001`, error `1213`) or with a statement that commits implicitly, such as DDL, the database refuses every further statement, savepoint, and commit of that transaction with SQLSTATE `25000` until it is rolled back to where it began. Writes that follow a caught deadlock therefore never commit on their own. Retry a deadlocked transaction as a whole, from its outermost `transaction()`:

```php
for ($attempt = 1; ; ++$attempt) {
    try {
        return $orders->place($customerId, $amount);
    } catch (MysqlQueryException $exception) {
        if ('40001' !== $exception->sqlState || 3 === $attempt) {
            throw $exception;
        }
    }
}
```

### Statement timeouts

Without a limit, a statement waits for MySQL up to PHP's `mysqlnd.net_read_timeout`, a day by default, so a silent server or an endless statement holds its coroutine that long. `statementTimeout` limits every statement of an item, including those of `EntityManager`, and `timeout:` replaces it for one call:

```php
$config = new MysqlConfig(poolOption: $poolOption, database: 'shop', statementTimeout: 5.0);

$orders = $database->select('SELECT id, amount FROM orders WHERE customer_id = ?', [$customerId]);
$totals = $database->select('SELECT customer_id, SUM(amount) FROM orders GROUP BY customer_id', timeout: 300.0);
```

The first statement may take 5 seconds and the second 5 minutes, each from its preparation to its last row. The item's timeout also covers beginning, committing, and rolling back a transaction, and the pool's health checks. A statement that takes longer raises `MysqlQueryException` with SQLSTATE `HYT00` and no `driverCode`, and leaves this behind:

- Its connection is closed, and the coroutine gets no new one: further statements raise `MysqlConnectionException`. Continue in another coroutine.
- Its transaction is rolled back. As after a deadlock, further statements, savepoints, and the commit are refused with SQLSTATE `25000` until it is rolled back to where it began; `transaction()` does so itself and rethrows the timeout.
- The server would still run the statement to its end and hold its locks, so a short-lived connection outside the pool, with the item's own credentials, ends it there with `KILL`. MySQL lets every user end its own connections. Nothing is ended when that connection reaches another server, as after a failover.

When a write outside a transaction, or a commit, times out, the server may have finished it just before, or may not have received the `KILL`, so whether it took effect is unknown.

A connection's first statement with a timeout follows a query that asks for the connection's id. Pass a timeout to the earlier statement as well when SQL such as `SELECT ROW_COUNT()` or `SHOW WARNINGS` asks about it.

### Entities

Entities are plain classes that three attributes map:

| Attribute | Target | Meaning |
| --- | --- | --- |
| `#[Table('name', connection: 'item')]` | Class | The table, and the item whose database holds it; without `connection`, the default item. |
| `#[Column('name')]` | Property | A mapped column, named after the property unless a name is given. |
| `#[Id(generated: true)]` | Property | The id column, which also needs `#[Column]`; `generated: false` declares an id that MySQL does not generate. |

A column property has one declared type: `int`, `float`, `string`, `bool`, `array` for a JSON column, `DateTimeImmutable` or `DateTimeInterface`, or a backed enum, each optionally nullable. A generated id is an `int` or a `string` that defaults to `null` or has no default. The mapping is read and checked when the class is first used, and an invalid one raises `SuperKernel\Mysql\Exception\EntityMappingException`.

| Method of `EntityManager` | Effect |
| --- | --- |
| `find($class, $id)` | The entity with the id, or `null`. |
| `findOneBy($class, $criteria, $orderBy)` | The first matching entity, or `null`. |
| `findBy($class, $criteria, $orderBy, $limit, $offset)` | Every matching entity. |
| `count($class, $criteria)` | The number of matching rows. |
| `query($class, $sql, $bindings)` | Entities from the rows of any SQL. |
| `insert($entity)` | Inserts the row; a generated id that is `null` or not initialized receives MySQL's AUTO_INCREMENT value. |
| `update($entity)` | Updates every column of the row that has the entity's id. |
| `save($entity)` | Inserts an entity whose generated id is `null` or not initialized, and updates any other. |
| `delete($entity)` | Deletes the row that has the entity's id. |

Criteria are values keyed by property name: a value matches with `=`, `null` with `IS NULL`, and a list with `IN`, in which a `null` matches `NULL` as well. Each value must suit its column, so that MySQL compares without converting: an `int` or its digits for an integer column, a `string` or an `int` for a text column, a `bool`, a `DateTimeInterface`, or a case or a value of the property's enum; anything else raises `InvalidArgumentException`. Orders are `ASC` or `DESC` keyed by property name. JSON columns cannot be criteria.

Entities are created without their constructor, and only the properties whose columns the row holds are set. Dates are read in the database's time zone, and only exact `DATE`, `DATETIME`, and `TIMESTAMP` text is accepted. An entity that `query()` read from a row without all of its columns cannot be updated, because that would overwrite the columns it lacks. A JSON column maps to an array: objects become associative arrays and lists become lists, so an empty object, or one whose keys are consecutive integers from `0`, reads as a list, and an integer beyond PHP's range is refused.

Entity operations use the coroutine's database of their item, so they take part in its transaction.

An entity and a service that uses it, saved as `src/Shop/Customer.php` and `src/Shop/CustomerDirectory.php`:

```php
<?php

declare(strict_types=1);

namespace Src\Shop;

use DateTimeImmutable;
use SuperKernel\Mysql\Attribute\Column;
use SuperKernel\Mysql\Attribute\Id;
use SuperKernel\Mysql\Attribute\Table;

#[Table('customers')]
final class Customer
{
    #[Id]
    #[Column]
    public ?int $id = null;

    #[Column]
    public string $name;

    #[Column]
    public int $orders = 0;

    #[Column('joined_at')]
    public DateTimeImmutable $joinedAt;
}
```

```php
<?php

declare(strict_types=1);

namespace Src\Shop;

use DateTimeImmutable;
use DomainException;
use SuperKernel\Attribute\Provider;
use SuperKernel\Mysql\EntityManager;

#[Provider(CustomerDirectory::class)]
final readonly class CustomerDirectory
{
    public function __construct(private EntityManager $entities)
    {
    }

    public function register(string $name): Customer
    {
        $customer = new Customer();
        $customer->name = $name;
        $customer->joinedAt = new DateTimeImmutable();
        $this->entities->save($customer);

        return $customer;
    }

    /** @return list<Customer> */
    public function busiest(int $limit): array
    {
        return $this->entities->findBy(Customer::class, [], ['orders' => 'DESC', 'id' => 'ASC'], $limit);
    }

    public function rename(int $id, string $name): void
    {
        $customer = $this->entities->find(Customer::class, $id) ?? throw new DomainException('No such customer.');
        $customer->name = $name;
        $this->entities->save($customer);
    }
}
```

### Connections per coroutine

A coroutine holds one `Database`, and so one connection, per item until it ends. A clean connection then returns to the pool for the next coroutine, while one with a transaction left open, which closing rolls back, one that lost its link, and one whose `pdo()` was taken are closed. A lost connection is replaced only in a later coroutine, so a long-running coroutine, such as a consumer loop, should borrow in short-lived child coroutines.

A `Database` belongs to its coroutine: another coroutine that uses it gets a `LogicException`, and so does any use after its coroutine ends. Call `MysqlFactory::get()` in every coroutine that needs MySQL.

What SQL leaves in a session, such as user variables, `SET SESSION` values, temporary tables, and locks, stays with the connection for the coroutines that borrow it next, because PDO cannot reset a session. Undo such state before the coroutine ends, or change the session through `pdo()`, which retires the connection.

### Swoole's socket hooks

PDO waits for MySQL without blocking its thread only through Swoole's socket hooks: the TCP hook, or the Unix socket hook for `localhost`. `Swoole\Coroutine\run()` enables them, but a Swoole server starts its workers without them unless its settings say otherwise, so add the hook flags to the `settings()` of your `SwooleServerConfigInterface`:

```php
public function settings(): array
{
    return [
        Constant::OPTION_ENABLE_COROUTINE => true,
        Constant::OPTION_HOOK_FLAGS       => SWOOLE_HOOK_ALL,
    ];
}
```

Without the hook, connecting or borrowing in a coroutine raises `MysqlConnectionException` instead of blocking every coroutine of the thread.

### Shut down

Inject `MysqlPool` and call `close()` inside a coroutine during application shutdown. It closes every pool for good: later borrows raise `The MySQL pool is closed.` Connections that are still borrowed finish their work in their coroutine and are closed when it ends. A failure while a coroutine's connection is returned is kept and raised once by the next borrow or by `close()`.

### Processes and threads

A pool belongs to the process and the thread that created it; using it from another raises `A MySQL pool cannot be shared between processes or threads.`

## Errors

| Situation | Message |
| --- | --- |
| An empty host, or one with a NUL byte or a semicolon | `The MySQL host must be non-empty and contain no NUL bytes or semicolons.` |
| A port outside `1` to `65535` | `The MySQL TCP port must be between 1 and 65535.` |
| An empty database, or one with a NUL byte or a semicolon | `The MySQL database must be non-empty and contain no NUL bytes or semicolons when it is given.` |
| An empty user name, or one with a NUL byte | `The MySQL username must be non-empty and contain no NUL bytes.` |
| A password with a NUL byte | `The MySQL password must contain no NUL bytes.` |
| A charset or collation with other characters than letters, digits, and underscores | `The MySQL charset must consist of letters, digits, and underscores.` or `The MySQL collation must consist of letters, digits, and underscores.` |
| A time zone that is no offset or zone name that PHP knows | `The MySQL time zone must be an offset such as +08:00 or a zone name such as UTC.` |
| A connect timeout below one second | `The MySQL connect timeout must be at least one second.` |
| A statement timeout of an item that is not finite or below a millisecond | `The MySQL statement timeout must be finite and at least 0.001 seconds when it is given.` |
| Invalid pool limits | `The MySQL pool must allow at least one connection.`, `The MySQL pool wait timeout must be finite and non-negative.`, or `The MySQL pool capacity must match its connection limit.` |
| A configuration item of another type | `The MySQL configuration item must be a MysqlConfig.` |
| An unknown name | `No MySQL configuration item is registered for this name.` (`ConfigurationNotFoundException`) |
| One `PoolOption` in two items | `A pool option cannot be reused with another MySQL configuration item.` (`InvalidArgumentException`) |
| A borrow outside a coroutine | `MySQL connection acquisition requires an active Swoole coroutine.` (`PoolException`) |
| A coroutine without the socket hook of its host | `A coroutine can use MySQL only with Swoole's socket hooks, or each query blocks its thread; enable them with the server setting hook_flags or Swoole\Runtime::enableCoroutine(), such as SWOOLE_HOOK_ALL.` (`MysqlConnectionException`) |
| Connecting fails | `Connecting to MySQL failed with MySQL error 1045.`, with the driver's message in the cause (`MysqlConnectionException`) |
| Connecting in a coroutine takes longer than `connectTimeout`, as with a server that accepts the connection and never answers | `Connecting to MySQL took longer than its connect timeout of 1 s.`, with the driver's message in the cause (`MysqlConnectionException`) |
| A `Database` used by another coroutine | `The MySQL database belongs to another coroutine; get one in this coroutine from MysqlFactory.` (`LogicException`) |
| A `Database` used after its coroutine ended | `The MySQL session has already finished.` (`LogicException`) |
| A binding of another type, or INF or NAN | `A MySQL binding must be null, a scalar, a DateTimeInterface, or a BackedEnum; stdClass was given.` or `A MySQL binding must be a finite float; MySQL stores no INF or NAN.` (`InvalidArgumentException`) |
| Bindings that mix positions and names | `MySQL bindings must be a list for ? placeholders or a map for :name placeholders.` (`InvalidArgumentException`) |
| A failed statement | The driver's message, with `sqlState` and `driverCode` (`MysqlQueryException`) |
| A statement that takes longer than its timeout | `A MySQL statement took longer than its timeout of 5 s; its connection is closed.`, with the driver's message in the cause (`MysqlQueryException`, SQLSTATE `HYT00`) |
| Use of a `Database` after a timeout closed its connection | `The MySQL connection was closed when a statement took longer than its timeout; another coroutine gets a new one.` (`MysqlConnectionException`) |
| A `timeout:` argument that is not finite or below a millisecond | `A MySQL statement timeout must be a finite number of seconds and at least 0.001.` (`InvalidArgumentException`) |
| Work in a transaction that the server ended | `The MySQL server ended the transaction, such as on a deadlock or an implicit commit; roll it back to where it began before running statements.` (`MysqlQueryException`, SQLSTATE `25000`) |
| A commit or rollback without a transaction | `No MySQL transaction is active.` (`LogicException`) |
| An unbalanced `transaction()` callback | `A transaction() callback must commit or roll back the transactions it begins, and no other.` (`LogicException`) |
| A borrow after `close()` | `The MySQL pool is closed.` (`LogicException`) |
| A pool used from another process or thread | `A MySQL pool cannot be shared between processes or threads.` (`PoolException`) |
| An invalid entity mapping | Such as `… marks no column as its id.` (`EntityMappingException`) |
| A criterion that does not suit its column | Such as `The criterion for …::$id must be an int or its digits; string was given.` (`InvalidArgumentException`) |
| A row value that its property cannot take | `The value of column … cannot be assigned to …` (`EntityMappingException`) |
| An update of an entity read without all of its columns | `The … was read without all of its columns, so updating it would overwrite the ones it lacks; read it with find() or findBy() first.` (`EntityMappingException`) |

Messages without a class are `SuperKernel\Mysql\Exception\InvalidMysqlConfigurationException`, raised before a pool is created. The exceptions of `SuperKernel\Mysql\Exception` implement its `MysqlExceptionInterface`.

## Relation to other packages

- [`super-kernel/pool`](pool.md) provides the pools, `PoolOption`, the capacities, the health checks, and the maintenance policies of each item.
- [`super-kernel/config`](config.md) finds the `#[Configuration]` source, names and keeps the items, and selects the default.
- [`super-kernel/di`](di.md) provides `MysqlFactory`, `EntityManager`, `MysqlPool`, and `MysqlOptionLoader` to your services.
- [`super-kernel/server`](server.md), [`super-kernel/swoole`](swoole.md), and [`super-kernel/http-server`](http-server.md) run the coroutines in which databases are borrowed; the server's settings enable the socket hooks.
- [`super-kernel/mysql-migration`](mysql-migration.md) applies schema migrations through the items of this package.

## What not to do

**Do not use a `Database` outside the coroutine that got it.** It refuses another coroutine, because two coroutines on one connection would interleave their statements and transactions. Call `MysqlFactory::get()` in every coroutine that needs MySQL.

**Do not leave session state on a connection.** User variables, `SET SESSION` values, temporary tables, and locks reach the next coroutine that borrows the connection. Undo them, or use `pdo()`, which retires the connection.

**Do not continue a transaction after catching a deadlock inside it.** The server has rolled it back; its further statements are refused until it is rolled back to where it began. Retry the whole transaction instead.

**Do not repeat a write that timed out without checking it.** Outside a transaction, or on a commit, it can have taken effect. Read the data first, or make the write safe to repeat, such as with a unique key.

**Do not set a statement timeout behind a proxy that shares server connections between its clients.** A timeout ends the connection whose id the server reported, which may serve another client of the proxy by then.

**Do not update an entity that partial SQL read.** `query()` with a column list that leaves out mapped columns gives entities that cannot be updated. Read the entity with `find()` or `findBy()` first.

**Do not share a `PoolOption` or a `MysqlConnectionFactory` between items.** It is refused with `A pool option cannot be reused with another MySQL configuration item.` Create both inside each item method.

**Do not keep a coroutine alive with a borrowed connection.** A connection holds its pool slot until its coroutine ends, and a lost connection stays lost until then. Borrow in short-lived coroutines.

**Do not rely on the shape of JSON objects.** A JSON column maps to an array, so an empty object or one with keys `0`, `1`, … reads as a list. Map the column to a `string` property and decode it yourself when the shape matters.
