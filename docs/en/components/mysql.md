<p align="right">
  <strong>English</strong> | <a href="../../zh-CN/components/mysql.md">中文文档</a>
</p>

# SuperKernel MySQL

Package: [`super-kernel/mysql`](https://github.com/super-kernel/mysql) · [Packagist](https://packagist.org/packages/super-kernel/mysql) · [Documentation index](../../../README.md)

## Purpose

`super-kernel/mysql` connects SuperKernel applications to MySQL through PDO and pdo_mysql. The application declares one or more named connections; the package validates them, keeps one pool of `super-kernel/pool` per connection, and gives each coroutine one `Database` per connection name, whose connection returns to the pool when the coroutine ends. The server must be MySQL 8.0.19 or later.

Applications use it with SQL through `Database`, written with bound values or built by an immutable query builder; [`super-kernel/orm`](orm.md) maps entity classes to tables on the same connections and transactions. Transactions nest through savepoints and run callbacks after their commit or rollback, and a `RollbackScope` undoes everything that a test runs on a database. Read/write splitting and a static proxy are not provided; [`super-kernel/mysql-migration`](mysql-migration.md) applies schema migrations.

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
| `table($table, $alias)` | A query of the table through the [query builder](#query-builder). |
| `query()` | A query without a table, for `fromSub()` or a selection of expressions alone. |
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

### Query builder

`Database::table($table, $alias)` starts a `SuperKernel\Mysql\Query\QueryBuilder` on a table, and `Database::query()` starts one without a table. A query runs on the `Database` that started it, so it uses the coroutine's connection and takes part in its transaction. Rows come as arrays keyed by column name, as from `select()`.

A query is immutable. Every building method returns a new query and leaves the one it was called on unchanged, so one query can be the base of several others. Keep the result:

```php
$open = $database->table('orders')->where('amount', '>', '0');
$small = $open->where('amount', '<', '10.00');
$large = $open->where('amount', '>=', '100.00');

$open->where('customer_id', 7); // The result is dropped: $open is unchanged.
```

The builder quotes every name it takes and binds every value; it writes other SQL text only from an `Expression`:

| Where | Accepted |
| --- | --- |
| A column, as in `select()`, `where()`, `orderBy()`, `groupBy()`, `pluck()`, and `update()` | `name`, `table.name`, `table.*`, or `*`; each but the stars optionally followed by `AS alias`. |
| A table, as in `table()`, `from()`, and the joins | `name` or `schema.name`, optionally followed by `AS alias` or with the alias as the next argument. |
| An alias of `fromSub()` and `joinSub()`, and the columns of an insert or an upsert | A plain `name`. |
| A comparison operator | `=`, `<>`, `!=`, `<`, `<=`, `>`, `>=`, `<=>`, `LIKE`, and `NOT LIKE`, in any case. |
| An order direction | `ASC` or `DESC`, in any case. |

A name consists of letters, digits, `_`, `$`, and characters beyond ASCII. Any other SQL text, such as a function call or arithmetic, is a `SuperKernel\Mysql\Query\Expression`: `Expression::raw('COUNT(*) AS total')`, whose values are `?` placeholders with their bindings in a list. A method that takes a column also takes an `Expression`, and `selectRaw()`, `whereRaw()`, `havingRaw()`, and `orderByRaw()` take the text and its bindings directly. A value is bound as the table of [Run SQL](#run-sql) shows, an `Expression` is written as it is, and a query is written as a subquery in parentheses.

Conditions join with AND, and their `or` forms with OR:

| Method | Condition |
| --- | --- |
| `where($column, $value)`, `where($column, $operator, $value)` | A comparison with `=` or with the operator; the value may also be a query, compared as a subquery. |
| `where(fn (QueryBuilder $query) => $query->…)` | The conditions that the callback builds, in parentheses. |
| `whereNull($column)`, `whereNotNull($column)` | `IS NULL`, `IS NOT NULL`. |
| `whereIn($column, $values)`, `whereNotIn($column, $values)` | A list of values, or a query. An empty list matches no row, and an empty `whereNotIn()` every row. |
| `whereBetween($column, $minimum, $maximum)`, `whereNotBetween(…)` | `BETWEEN` the two values. |
| `whereColumn($first, $operator, $second)` | A comparison of two columns. |
| `whereExists($query)`, `whereNotExists($query)` | `EXISTS` with a subquery. |
| `whereRaw($sql, $bindings)` | SQL text with its bindings. |

A comparison with `null` matches no row in MySQL, and `null` in an IN list never matches, so both are refused with `InvalidArgumentException`: use `whereNull()` and `orWhereNull()`. `having()`, `orHaving()`, `havingRaw()`, and `orHavingRaw()` take the same forms as a comparison, without a callback; their column may be an alias of the selection.

The other building methods:

| Method | Effect |
| --- | --- |
| `select(...$columns)`, `addSelect(...$columns)`, `selectRaw($sql, $bindings)`, `distinct()` | The selection; without one, `*`. |
| `from($table, $alias)`, `fromSub($query, $alias)` | The table, or the rows of another query as a derived table. |
| `join()`, `leftJoin()`, `rightJoin()` | A join on two columns, `join('orders', 'orders.customer_id', '=', 'customers.id')`, or on the condition that a callback builds with `on()`, `orOn()`, `where()`, and `orWhere()` of the `SuperKernel\Mysql\Query\JoinClause` it receives. |
| `crossJoin($table)`, `joinSub($query, $alias, …)`, `leftJoinSub($query, $alias, …)` | A join without a condition, or a join of another query's rows. |
| `groupBy(...$columns)` | `GROUP BY`. |
| `orderBy($column, $direction)`, `orderByDesc($column)`, `orderByRaw($sql, $bindings)` | `ORDER BY`. |
| `limit($limit)`, `offset($offset)` | `LIMIT` and `OFFSET`, which MySQL accepts only with a limit. |
| `union($query)`, `unionAll($query)` | United rows. Each query keeps its own order and limit; order or limit the united rows through `fromSub()`. |
| `lockForUpdate()`, `sharedLock()` | `FOR UPDATE` or `FOR SHARE`, which lock the rows read until the transaction ends. |
| `skipLocked()`, `noWait()` | After a lock: leave out the rows that another transaction locked, or fail at once instead of waiting for them. |
| `all()` | Allows `update()`, `increment()`, `decrement()`, and `delete()` without a condition. |
| `timeout($seconds)` | The [statement timeout](#statement-timeouts) of each statement that the query runs, instead of the item's; `null` keeps the item's. |

The methods that run the query:

| Method | Result |
| --- | --- |
| `get()` | Every row. |
| `first()` | The first row, or `null`. |
| `value($column)` | The column of the first row, or `null`. |
| `pluck($column, $key)` | The column of every row, as a list, or keyed by the key column. |
| `exists()` | Whether a row matches. |
| `count()` | The number of rows that the query returns, counted over the query as a derived table when `distinct()`, `groupBy()`, `having()`, `union()`, `limit()`, or `offset()` shape them. |
| `max($column)`, `min($column)`, `sum($column)`, `avg($column)` | The value as MySQL returns it, such as a DECIMAL sum as a string, or `null` without rows. They refuse a query that the methods named for `count()` shape; aggregate a `fromSub()` query instead. |
| `paginate($perPage, $page)` | A `SuperKernel\Mysql\Query\Page` with the page's `items`, the `total` number of rows, `perPage`, `page`, and `lastPage()`, read by two statements. |
| `chunkById($size, $callback, $column, $key)` | Passes the rows to the callback in chunks ordered by a unique, increasing key column, each chunk read by its own statement after the last key of the one before, until the rows end or the callback returns `false`. Returns whether every chunk was passed. |
| `lazyById($size, $column, $key)` | The rows one by one, read in chunks as `chunkById()` reads them. |
| `insert($rows)`, `insertIgnore($rows)` | Inserts one row keyed by column, or a list of rows with the same columns; returns the number of rows inserted. `insertIgnore()` leaves out the rows that repeat a unique key. |
| `insertGetId($row)` | Inserts one row and returns the AUTO_INCREMENT value that MySQL generated for it, as a string. |
| `insertUsing($columns, $query)` | Inserts the rows of another query into the columns. |
| `upsert($rows, $update)` | Inserts the rows, and updates the row whose primary or unique key a row repeats, through `INSERT … ON DUPLICATE KEY UPDATE`. `$update` lists the columns that take the inserted values, or maps a column to a value or an `Expression`; `null` updates every inserted column. Returns the rows affected as MySQL counts them: 1 for each inserted row, 2 for each updated one, and 0 for one that already held the values. |
| `update($values)` | Sets values, `Expression`s, or subqueries keyed by column; returns the number of rows that changed. |
| `increment($column, $amount, $extra)`, `decrement(…)` | Adds or subtracts the amount, and sets the extra values keyed by column; returns the number of rows that changed. |
| `delete()` | Deletes the rows; returns the number deleted. |
| `toSql()`, `bindings()` | The SELECT that `get()` runs, with `?` placeholders, and its values. |

`update()`, `increment()`, `decrement()`, and `delete()` without a condition raise `LogicException` before any statement unless `all()` is called. MySQL checks every unique key of the table for `upsert()`, so it names none. `chunkById()` and `lazyById()` order and limit the query themselves; `$column` may name its table, such as `orders.id`, and `$key` names the key in a row when it differs from the column's name. `upsert()` needs MySQL 8.0.19 or later, as it refers to the inserted row by an alias. In an `Expression` of its update, an unqualified column is the row's current value, as in `update()`, and `new_<column>` is the value that the statement inserts for that column, each row its own, so `Expression::raw('total + new_total')` adds every row's inserted total. In a table that also has a column named `new_<column>`, MySQL refuses the ambiguous name; write `superkernel_row.new_<column>` there.

The examples below also use these tables:

```sql
CREATE TABLE customer_totals (customer_id INT PRIMARY KEY, total DECIMAL(10, 2) NOT NULL);
CREATE TABLE jobs (id INT AUTO_INCREMENT PRIMARY KEY, payload VARCHAR(200) NOT NULL, state VARCHAR(16) NOT NULL DEFAULT 'queued');
```

A service that reads orders, saved as `src/Shop/OrderQueries.php`:

```php
<?php

declare(strict_types=1);

namespace Src\Shop;

use DateTimeInterface;
use SuperKernel\Attribute\Provider;
use SuperKernel\Mysql\Factory\MysqlFactory;
use SuperKernel\Mysql\Query\JoinClause;
use SuperKernel\Mysql\Query\Page;
use SuperKernel\Mysql\Query\QueryBuilder;

#[Provider(OrderQueries::class)]
final readonly class OrderQueries
{
    public function __construct(private MysqlFactory $mysql)
    {
    }

    /** @return list<array<string, mixed>> The customer's latest orders */
    public function latest(int $customerId, int $count): array
    {
        return $this->mysql->get()->table('orders')
            ->select('id', 'amount')
            ->where('customer_id', $customerId)
            ->orderByDesc('id')
            ->limit($count)
            ->get();
    }

    /** @return list<string> The customers who joined since the date and either ordered nothing or carry the prefix */
    public function newcomers(DateTimeInterface $since, string $prefix): array
    {
        return $this->mysql->get()->table('customers')
            ->where('joined_at', '>=', $since)
            ->where(static fn (QueryBuilder $query): QueryBuilder => $query
                ->where('orders', 0)
                ->orWhere('name', 'LIKE', $prefix . '%'))
            ->orderBy('name')
            ->pluck('name');
    }

    /** @return list<array<string, mixed>> Every customer with each of their orders of at least the amount, or none */
    public function withLargeOrders(string $minimum): array
    {
        return $this->mysql->get()->table('customers', 'c')
            ->select('c.name', 'o.amount')
            ->leftJoin('orders AS o', static fn (JoinClause $join): JoinClause => $join
                ->on('o.customer_id', '=', 'c.id')
                ->where('o.amount', '>=', $minimum))
            ->orderBy('c.id')
            ->orderBy('o.id')
            ->get();
    }

    /** @return list<string> The customers who placed an order of at least the amount */
    public function bigSpenders(string $minimum): array
    {
        $database = $this->mysql->get();
        $buyers = $database->table('orders')->select('customer_id')->where('amount', '>=', $minimum);

        return $database->table('customers')->whereIn('id', $buyers)->orderBy('name')->pluck('name');
    }

    public function page(int $page): Page
    {
        return $this->mysql->get()->table('orders')->orderBy('id')->paginate(20, $page);
    }

    /** @param callable(non-empty-list<array<string, mixed>>): void $export */
    public function exportAll(callable $export): void
    {
        $this->mysql->get()->table('orders')->select('id', 'customer_id', 'amount')->chunkById(500, $export);
    }

    public function total(int $customerId): string
    {
        $total = $this->mysql->get()->table('orders')
            ->where('customer_id', $customerId)
            ->timeout(30.0)
            ->sum('amount');

        return (string) ($total ?? '0.00');
    }
}
```

A page carries what a response needs:

```php
$page = $orderQueries->page(2);

printf("%d orders, page %d of %d\n", $page->total, $page->page, $page->lastPage());
foreach ($page->items as $order) {
    printf("#%d %s\n", $order['id'], $order['amount']);
}
```

A service that writes, saved as `src/Shop/OrderWriter.php`:

```php
<?php

declare(strict_types=1);

namespace Src\Shop;

use SuperKernel\Attribute\Provider;
use SuperKernel\Mysql\Database;
use SuperKernel\Mysql\Factory\MysqlFactory;
use SuperKernel\Mysql\Query\Expression;

#[Provider(OrderWriter::class)]
final readonly class OrderWriter
{
    public function __construct(private MysqlFactory $mysql)
    {
    }

    public function place(int $customerId, string $amount): int
    {
        return $this->mysql->get()->transaction(static function (Database $database) use ($customerId, $amount): int {
            $orderId = (int) $database->table('orders')->insertGetId([
                'customer_id' => $customerId,
                'amount'      => $amount,
            ]);
            $database->table('customers')->where('id', $customerId)->increment('orders');
            $database->table('customer_totals')->upsert(
                [['customer_id' => $customerId, 'total' => $amount]],
                ['total' => Expression::raw('total + new_total')],
            );

            return $orderId;
        });
    }

    public function discount(int $orderId, string $factor): int
    {
        return $this->mysql->get()->table('orders')
            ->where('id', $orderId)
            ->update(['amount' => Expression::raw('ROUND(amount * ?, 2)', [$factor])]);
    }

    /** @param list<string> $payloads */
    public function enqueue(array $payloads): int
    {
        return $this->mysql->get()->table('jobs')->insert(
            array_map(static fn (string $payload): array => ['payload' => $payload], $payloads),
        );
    }

    /** @return list<array<string, mixed>> Queued jobs that no other worker holds, now marked as running */
    public function claim(int $count): array
    {
        return $this->mysql->get()->transaction(static function (Database $database) use ($count): array {
            $jobs = $database->table('jobs')
                ->where('state', 'queued')
                ->orderBy('id')
                ->limit($count)
                ->lockForUpdate()
                ->skipLocked()
                ->get();

            if ([] !== $jobs) {
                $database->table('jobs')->whereIn('id', array_column($jobs, 'id'))->update(['state' => 'running']);
            }

            return $jobs;
        });
    }
}
```

`place()` adds the amount to the customer's total, or inserts the total for the first order, in one statement. In `claim()`, the jobs that one worker locked are left out for the others until its transaction ends, so concurrent workers never claim the same job.

`toSql()` and `bindings()` show what a query sends:

```php
$query = $database->table('orders')->where('customer_id', 7)->orderByDesc('id')->limit(5);

echo $query->toSql(), PHP_EOL;
var_dump($query->bindings());
```

It prints:

```text
SELECT * FROM `orders` WHERE `customer_id` = ? ORDER BY `id` DESC LIMIT ?
array(2) {
  [0]=>
  int(7)
  [1]=>
  int(5)
}
```

### Transactions

`transaction(callable $callback)` runs the callback with the database, commits when it returns, rolls back when it throws, rethrows the failure, and returns the callback's result. Inside an active transaction it sets a savepoint instead, so a nested `transaction()` can fail on its own while the outer one continues. `beginTransaction()`, `commit()`, `rollBack()`, `inTransaction()`, and `transactionLevel()` control the same transactions by hand.

`afterCommit(callable $callback)` runs a callback once the transaction commits, and `afterRollBack(callable $callback)` runs one when it is rolled back. A callback joins the innermost open level. Releasing a savepoint, as a nested `transaction()` does when it returns, hands the level's callbacks to the enclosing level; rolling a level back runs its `afterRollBack` callbacks and drops its `afterCommit` callbacks; the commit of the outermost transaction runs the `afterCommit` callbacks once its rows are committed. Outside a transaction, an `afterCommit` callback runs at once and an `afterRollBack` callback is ignored. Callbacks run in the order they were added, and each one runs even after an earlier one failed.

`ConfirmationMailer` below stands for your own service that sends mail. A checkout that sends the confirmation only once the order is committed, and that refuses a second checkout of a customer while one runs in the process, saved as `src/Shop/Checkout.php`:

```php
<?php

declare(strict_types=1);

namespace Src\Shop;

use DomainException;
use SuperKernel\Attribute\Provider;
use SuperKernel\Mysql\Database;
use SuperKernel\Mysql\Factory\MysqlFactory;

#[Provider(Checkout::class)]
final class Checkout
{
    /** @var array<int, true> The customers whose checkout runs in this process */
    private array $running = [];

    public function __construct(private readonly MysqlFactory $mysql, private readonly ConfirmationMailer $mailer)
    {
    }

    public function place(int $customerId, string $amount): int
    {
        return $this->mysql->get()->transaction(function (Database $database) use ($customerId, $amount): int {
            if (isset($this->running[$customerId])) {
                throw new DomainException('A checkout of this customer is already running.');
            }

            $this->running[$customerId] = true;
            $finish = function () use ($customerId): void {
                unset($this->running[$customerId]);
            };
            $database->afterRollBack($finish);

            $orderId = (int) $database->table('orders')->insertGetId([
                'customer_id' => $customerId,
                'amount'      => $amount,
            ]);
            $database->table('customers')->where('id', $customerId)->increment('orders');

            $database->afterCommit($finish);
            $database->afterCommit(fn () => $this->mailer->sendConfirmation($orderId));

            return $orderId;
        });
    }
}
```

When the order fails, the rollback runs `$finish` and drops both `afterCommit` callbacks, so no mail goes out.

`afterRollBack` callbacks also run when the coroutine ends with their level open, after its connection is closed, innermost level first; a callback that runs then can no longer use the coroutine's database. A level is rolled back here also after the server ended the transaction, as on a deadlock or an implicit commit, and after a commit that took longer than its timeout. Its `afterRollBack` callbacks then run even when the server committed the rows, so they do not mean that nothing was written.

The failures of callbacks are raised together, once every callback ran, as one `SuperKernel\Mysql\Exception\TransactionCallbackException`. Its `committed` says whether the transaction committed: `true` for `afterCommit` callbacks and `false` for `afterRollBack` callbacks. Its `failures` lists every failure in the order the callbacks ran, and the first is also its previous exception. A commit stands either way. It is raised:

- by `commit()` and `transaction()`, after the outermost commit;
- by `afterCommit()`, when it runs the callback at once outside a transaction;
- by `rollBack()`, after its rollback, unless the rollback itself failed;
- by the pool's next borrow or by `MysqlPool::close()`, for the callbacks that ran when a coroutine ended.

When a `transaction()` callback fails, `transaction()` rethrows that failure, not the failures of the `afterRollBack` callbacks that its rollback ran.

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

A `TransactionCallbackException` is no `MysqlQueryException`, so the loop never catches it. With `committed` true, the transaction must not run again; handle or report the side effects that failed instead:

```php
try {
    $orderId = $checkout->place($customerId, $amount);
} catch (TransactionCallbackException $exception) {
    if (!$exception->committed) {
        throw $exception;
    }

    // The order is committed; only a callback after the commit failed.
    foreach ($exception->failures as $failure) {
        error_log('An order confirmation failed: ' . $failure->getMessage());
    }
}
```

### Rolling back tests

`SuperKernel\Mysql\Testing\RollbackScope` undoes everything that a test runs on a coroutine's database, the transactions that the code under test commits included, with PHPUnit, another test framework, or none. `RollbackScope::run($database, $callback)` opens a transaction outside any other, runs the callback with the database, rolls back whatever it ran however the callback ends, and returns the callback's result; when the callback fails, its failure is raised, also when the rollback fails as well. `RollbackScope::begin($database)` opens the same scope and returns it, and its `rollBack()` rolls it back.

A `Database` belongs to its coroutine, while PHPUnit runs `setUp()`, the test method, and `tearDown()` outside any coroutine. So a test opens and closes its scope inside the coroutine in which its body runs, such as the one of `Swoole\Coroutine\run()`, which also enables the socket hooks. An exception that leaves a coroutine ends the process with a fatal error, so the test keeps what failed and raises it once `run()` has returned, where PHPUnit reports it. A test of the checkout above, saved as `tests/Shop/CheckoutTest.php`. It passes a mock of `ConfirmationMailer`, which PHPUnit creates for an interface or a class that is not final, and the `customers` and `orders` tables exist before it runs, as the migrations of [`super-kernel/mysql-migration`](mysql-migration.md) create them:

```php
<?php

declare(strict_types=1);

namespace Src\Tests\Shop;

use Closure;
use DateTimeImmutable;
use PHPUnit\Framework\TestCase;
use Src\Shop\Checkout;
use Src\Shop\ConfirmationMailer;
use SuperKernel\Context\ApplicationContext;
use SuperKernel\Mysql\Database;
use SuperKernel\Mysql\Exception\MysqlQueryException;
use SuperKernel\Mysql\Factory\MysqlFactory;
use SuperKernel\Mysql\Testing\RollbackScope;
use Throwable;

use function Swoole\Coroutine\run;

final class CheckoutTest extends TestCase
{
    /** @throws Throwable When the test fails */
    public function testAnOrderIsCountedAndConfirmedOnceItCommits(): void
    {
        $sent = [];
        $mailer = $this->createMock(ConfirmationMailer::class);
        $mailer->expects(self::once())->method('sendConfirmation')->willReturnCallback(
            static function (int $orderId) use (&$sent): void {
                $sent[] = $orderId;
            },
        );

        self::inCoroutine(static function () use ($mailer, &$sent): void {
            $mysql = ApplicationContext::getContainer()->get(MysqlFactory::class);

            RollbackScope::run($mysql->get(), static function (Database $database) use ($mysql, $mailer, &$sent): void {
                $customerId = self::createCustomer($database);
                $orderId = new Checkout($mysql, $mailer)->place($customerId, '19.90');

                self::assertSame([$orderId], $sent);
                self::assertFalse($database->inTransaction());
                self::assertSame(1, $database->table('customers')->where('id', $customerId)->value('orders'));
            });
        });
    }

    /** @throws Throwable When the test fails */
    public function testAFailedOrderSendsNoConfirmation(): void
    {
        $mailer = $this->createMock(ConfirmationMailer::class);
        $mailer->expects(self::never())->method('sendConfirmation');

        self::inCoroutine(static function () use ($mailer): void {
            $mysql = ApplicationContext::getContainer()->get(MysqlFactory::class);
            $database = $mysql->get();
            $scope = RollbackScope::begin($database);

            try {
                $customerId = self::createCustomer($database);

                try {
                    new Checkout($mysql, $mailer)->place($customerId, 'nineteen');
                    self::fail('An amount that is no number must fail.');
                } catch (MysqlQueryException $exception) {
                    self::assertSame(1366, $exception->driverCode);
                }

                self::assertSame(0, $database->table('customers')->where('id', $customerId)->value('orders'));
            } finally {
                $scope->rollBack();
            }
        });
    }

    private static function createCustomer(Database $database): int
    {
        return (int) $database->table('customers')->insertGetId([
            'name'      => 'Ada',
            'joined_at' => new DateTimeImmutable(),
        ]);
    }

    /**
     * Run the body in a coroutine with Swoole's socket hooks, and raise what failed in it once the coroutine ended.
     *
     * @param Closure(): void $body
     *
     * @throws Throwable When the body fails
     */
    private static function inCoroutine(Closure $body): void
    {
        $failure = null;

        run(static function () use ($body, &$failure): void {
            try {
                $body();
            } catch (Throwable $exception) {
                $failure = $exception;
            }
        });

        if (null !== $failure) {
            throw $failure;
        }
    }
}
```

Run the test; `skernel test` builds the project first and runs PHPUnit on the managed PHP:

```bash
skernel test -- tests/Shop/CheckoutTest.php
```

It ends with:

```text
OK (2 tests, 7 assertions)
```

The first test runs the checkout in `RollbackScope::run()`. The checkout's `transaction()` commits as a transaction for the code, so its `afterCommit` callbacks run at that commit, before `place()` returns: the confirmation reaches the mock while the scope is still open. The second test opens the scope with `begin()` and rolls it back in `finally`, so that the scope ends however the test ends; the failed insert rolls the checkout's `transaction()` back, which drops its `afterCommit` callbacks, and the scope goes on. Each scope then rolls back the customer and the order, so the tables hold after the tests what they held before.

Code that gets the same item's database in the same coroutine, through `MysqlFactory::get()`, `MysqlPool`, or the entities of [`super-kernel/orm`](orm.md#rolling-back-tests), gets the scope's `Database` and runs inside the scope. It sees no transaction of the scope, so it behaves as in production:

- `inTransaction()` is `false` and `transactionLevel()` is `0`. `commit()` and `rollBack()` raise `LogicException` with `No MySQL transaction is active.`, as outside a transaction, so the code can neither commit nor end the scope.
- Its own transactions, from `transaction()` or `beginTransaction()`, are savepoints of the scope's transaction that behave as transactions: they nest, commit, and roll back with the levels and refusals of production, and `transactionLevel()` counts them from `1`.
- An `afterCommit` callback runs when the outermost of the code's transactions commits, or at once outside them, and a released inner level hands its callbacks to the enclosing one, as in production. What the code committed is then visible to the scope's connection only.
- A level that the code rolls back runs its `afterRollBack` callbacks at once and drops its `afterCommit` callbacks. The scope's rollback undoes the code's commits too, so it runs the `afterRollBack` callbacks that were added outside the code's transactions or kept by their commits, after those of the transactions still open, innermost level first.
- A coroutine that ends with a scope open rolls it back as an open transaction: its connection is discarded and the `afterRollBack` callbacks run, and the pool's next borrow raises their failure.

A scope refuses these calls with `LogicException` and stays as it was:

| Situation | Message |
| --- | --- |
| `begin()` or `run()` inside a transaction | `A rollback scope must begin outside a MySQL transaction.` |
| `begin()` or `run()` while a scope is open on the database | `A rollback scope is already open on this MySQL database.` |
| A second `rollBack()`, or the `rollBack()` of a scope after another scope began | `The rollback scope has already been rolled back.` |
| `commit()` or `rollBack()` of the database outside the code's transactions | `No MySQL transaction is active.` |
| `begin()` or `rollBack()` in another coroutine | `The MySQL database belongs to another coroutine; get one in this coroutine from MysqlFactory.` |
| `begin()` with a `Database` whose coroutine has ended | `The MySQL session has already finished.` |

A failed statement inside the scope raises as always, and the scope goes on. `rollBack()` rolls back the scope's transaction with every transaction of the code still open in it, in one `ROLLBACK`, runs the `afterRollBack` callbacks, and closes the scope, also when it fails, unless another coroutine called it. Then it raises:

- `MysqlQueryException` when MySQL refuses the `ROLLBACK` or takes longer than the item's timeout; the connection is then discarded when the coroutine ends, since the transaction may still be open at the server;
- `MysqlQueryException` with SQLSTATE `25000` and `The MySQL server ended the rollback scope's transaction, such as on a deadlock or with a statement that commits implicitly; what the scope ran before an implicit commit stays committed.` when the server ended the scope's transaction itself. After a statement that commits implicitly, such as `CREATE TABLE`, the scope's further statements already raise `The MySQL server ended the transaction, such as on a deadlock or an implicit commit; roll it back to where it began before running statements.` with SQLSTATE `25000`;
- `TransactionCallbackException` with `committed` false and every failure when `afterRollBack` callbacks fail, such as `The MySQL transaction ended without a commit here, and 2 afterRollBack callbacks failed; the first failed with: …`.

The first two take precedence over the failures of callbacks, which run either way. After a statement timeout, which closed the connection and so rolled everything back, `rollBack()` raises nothing of its own.

A scope has limits:

- Other coroutines and connections do not see what the scope writes, and it does not undo what they write. A child coroutine gets a database of its own.
- The locks that the scope takes stay held until it rolls back: another connection that writes the same rows waits, until `innodb_lock_wait_timeout` ends its statement with error `1205`.
- A statement that commits implicitly, such as `CREATE TABLE` or another DDL statement, commits what the scope ran before it, and that stays in the database. Create tables before the scope begins.

### Statement timeouts

Without a limit, a statement waits for MySQL up to PHP's `mysqlnd.net_read_timeout`, a day by default, so a silent server or an endless statement holds its coroutine that long. `statementTimeout` limits every statement of an item, including those of the query builder and of the entities of [`super-kernel/orm`](orm.md); `timeout:` replaces it for one call, and `timeout()` for one query of the builder:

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

Inject `MysqlPool` and call `close()` inside a coroutine during application shutdown. It closes every pool for good: later borrows raise `The MySQL pool is closed.` Connections that are still borrowed finish their work in their coroutine and are closed when it ends. A failure while a coroutine's connection is returned is kept and raised once by the next borrow or by `close()`. It can be a `TransactionCallbackException` of the `afterRollBack` callbacks of a transaction that the coroutine left open.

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
| An invalid pool wait timeout | `The MySQL pool wait timeout must be finite and non-negative.` |
| A configuration item of another type | `The MySQL configuration item must be a MysqlConfig.` |
| An unknown name | `No MySQL configuration item is named "<name>".` (`ConfigurationNotFoundException`) |
| Unnamed access without any MySQL configuration | `No default MySQL configuration item is declared.` (`ConfigurationNotFoundException`) |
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
| A rollback scope begun inside a transaction | `A rollback scope must begin outside a MySQL transaction.` (`LogicException`) |
| A rollback scope begun while one is open on the database | `A rollback scope is already open on this MySQL database.` (`LogicException`) |
| A rollback scope rolled back again, or after another scope began | `The rollback scope has already been rolled back.` (`LogicException`) |
| The rollback of a scope whose transaction the server ended, as after an implicit commit | `The MySQL server ended the rollback scope's transaction, such as on a deadlock or with a statement that commits implicitly; what the scope ran before an implicit commit stays committed.` (`MysqlQueryException`, SQLSTATE `25000`) |
| An `afterCommit` callback fails | `The MySQL transaction committed, but 1 afterCommit callback failed; the first failed with: …` (`TransactionCallbackException`, `committed` true) |
| An `afterRollBack` callback fails | `The MySQL transaction ended without a commit here, and 2 afterRollBack callbacks failed; the first failed with: …` (`TransactionCallbackException`, `committed` false) |
| A borrow after `close()` | `The MySQL pool is closed.` (`LogicException`) |
| A pool used from another process or thread | `A MySQL pool cannot be shared between processes or threads.` (`PoolException`) |

Messages without a class are `SuperKernel\Mysql\Exception\InvalidMysqlConfigurationException`, raised before a pool is created. The exceptions of `SuperKernel\Mysql\Exception` implement its `MysqlExceptionInterface`.

The query builder refuses what it cannot write safely. Its messages without a class are `InvalidArgumentException`:

| Situation | Message |
| --- | --- |
| Text that is no name the builder accepts | `The query builder takes "…" for no MySQL name; write such SQL as an Expression.`, for an alias or an insert's column `The query builder takes "…" for no MySQL name without a table; write such SQL as an Expression.`, and for a table such as `*` `The query builder takes "…" for no MySQL table.` |
| Another comparison operator | `A MySQL comparison operator must be one of =, <>, !=, <, <=, >, >=, <=>, LIKE, and NOT LIKE; "…" was given.` |
| A comparison with `null` | `A MySQL comparison with null matches no row; use whereNull() or whereNotNull() instead.` |
| A comparison with an array | `A MySQL comparison takes one value; use whereIn() for a list.` |
| `null` in an IN list | `A MySQL IN condition never matches null; add whereNull() or orWhereNull() for it.` |
| IN values that are not a list | `The values of a MySQL IN condition must be a list.` |
| A `null` bound of BETWEEN | `The bounds of a MySQL BETWEEN condition must not be null.` |
| A condition callback that adds no condition | `A group of MySQL conditions must add at least one condition.` |
| A condition callback that returns another value than its query | `A condition callback must return the query that it built.` |
| A join callback that returns another value, or a clause without a condition | `A join callback must return the JoinClause that it built, with at least one condition; use crossJoin() for a join without one.` |
| A join on a column without an operator and a second column | `A MySQL join on a column needs an operator and a second column, or a callback that builds its condition.` |
| Bindings of an `Expression` keyed by name | `The bindings of a MySQL expression must be a list for its ? placeholders.` |
| Another order direction | `A MySQL order direction must be ASC or DESC.` |
| A negative limit or offset | `A MySQL query limit must not be negative.` or `A MySQL query offset must not be negative.` |
| A chunk size below 1 | `A MySQL chunk size must be at least 1.` |
| A page size or number below 1 | `A page size and a page number must be at least 1.` |
| An insert without rows | `A MySQL insert needs at least one row.` |
| A row of an insert that holds no values keyed by column | `Each row of a MySQL insert must hold values keyed by column.` |
| Rows of an insert with different columns | `Every row of a MySQL insert must have the same columns.` |
| `insertGetId()` with a list | `insertGetId() inserts one row keyed by column.` |
| `insertUsing()` without columns | `A MySQL insert from a query needs the columns that it fills.` |
| `update()` without values keyed by column | `A MySQL update needs values keyed by column.` |
| `upsert()` with an empty update | `A MySQL upsert needs at least one column to update, or null for all.` |
| `upsert()` with a column to update that is no name | `A MySQL upsert lists the columns to update by name.` |
| An update or delete without a condition and without `all()` | `A MySQL update or delete without a condition needs ->all().` (`LogicException`) |
| A write through a query without a table, or from `fromSub()` | `A MySQL insert, update, or delete needs a table; a query from a derived table or from none writes nothing.` (`LogicException`) |
| An offset without a limit | `A MySQL query offset needs a limit.` (`LogicException`) |
| A join without a table to join | `A MySQL join needs a table in FROM to join.` (`LogicException`) |
| `skipLocked()` or `noWait()` without a lock | `skipLocked() and noWait() need lockForUpdate() or sharedLock() first.` (`LogicException`) |
| `paginate()` of a limited query | `paginate() limits the query itself; leave out limit() and offset().` (`LogicException`) |
| `chunkById()` or `lazyById()` of an ordered or limited query | `chunkById() and lazyById() order and limit the query themselves; leave out orderBy(), limit(), and offset().` (`LogicException`) |
| `chunkById()` or `lazyById()` without the key in the rows | `chunkById() and lazyById() need the key "id" in every row.` (`LogicException`) |
| `max()`, `min()`, `sum()`, or `avg()` of a shaped query | `max() needs a query without distinct(), groupBy(), having(), union(), limit(), and offset(); aggregate a fromSub() query instead.`, named after the method (`LogicException`) |

## Relation to other packages

- [`super-kernel/pool`](pool.md) provides the pools, `PoolOption`, the capacities, the health checks, and the maintenance policies of each item.
- [`super-kernel/config`](config.md) finds the `#[Configuration]` source, names and keeps the items, and selects the default.
- [`super-kernel/di`](di.md) provides `MysqlFactory`, `MysqlPool`, and `MysqlOptionLoader` to your services.
- [`super-kernel/server`](server.md), [`super-kernel/swoole`](swoole.md), and [`super-kernel/http-server`](http-server.md) run the coroutines in which databases are borrowed; the server's settings enable the socket hooks.
- [`super-kernel/mysql-migration`](mysql-migration.md) applies schema migrations through the items of this package.
- [`super-kernel/orm`](orm.md) maps entity classes to tables on the items, databases, and transactions of this package.

## What not to do

**Do not use a `Database` outside the coroutine that got it.** It refuses another coroutine, because two coroutines on one connection would interleave their statements and transactions. Call `MysqlFactory::get()` in every coroutine that needs MySQL.

**Do not leave session state on a connection.** User variables, `SET SESSION` values, temporary tables, and locks reach the next coroutine that borrows the connection. Undo them, or use `pdo()`, which retires the connection.

**Do not continue a transaction after catching a deadlock inside it.** The server has rolled it back; its further statements are refused until it is rolled back to where it began. Retry the whole transaction instead.

**Do not retry a transaction on any exception that leaves it.** Retry only a `MysqlQueryException` with SQLSTATE `40001`. A `TransactionCallbackException` reports the callbacks of a transaction that has already ended, and with `committed` true it has written its rows.

**Do not create tables inside a rollback scope.** `CREATE TABLE`, like every statement that commits implicitly, commits what the scope ran before it, which then stays in the database, and the scope's further statements and its rollback raise SQLSTATE `25000`. Create the tables before the scope begins, such as with the migrations of [`super-kernel/mysql-migration`](mysql-migration.md).

**Do not open a rollback scope in `setUp()` outside the test's coroutine.** A scope belongs to the `Database` of the coroutine that began it. One begun in a coroutine of its own, such as a `run()` in `setUp()`, is rolled back when that coroutine ends, and the test's coroutine gets another `Database`, outside any scope, whose writes commit; outside any coroutine, `MysqlFactory::get()` raises `MySQL connection acquisition requires an active Swoole coroutine.` Open and roll back the scope in the coroutine in which the test's body runs.

**Do not expect another coroutine's connection to see or undo the scope's rows.** A child coroutine, or a request that a server handles, gets a database of its own on another connection: it does not see what the scope wrote, its writes commit, and it waits for the rows that the scope locked. Run the code under test in the scope's coroutine.

**Do not take `pdo()` and commit natively inside a rollback scope.** The native commit commits the scope's transaction for good, and the scope cannot undo it: without a statement after it, `rollBack()` raises nothing and the rows stay; a later statement commits as well, and the statements after it and the rollback raise SQLSTATE `25000`. Use the transactions of `Database`, which become savepoints of the scope.

**Do not drop the result of a builder method.** `$query->where(...)` on its own changes nothing, and an update or a delete built that way is refused without `all()`. Keep the result: `$query = $query->where(...)`.

**Do not put input into SQL text.** Pass it as a value, or as a binding of an `Expression`, never inside the text of an `Expression` or a `...Raw()` method.

**Do not expect `upsert()` to aim at one unique key.** MySQL checks every primary and unique key of the table, and updates only one row even when the inserted row repeats keys of several rows. Give the table one unique key that the rows can repeat.

**Do not repeat a write that timed out without checking it.** Outside a transaction, or on a commit, it can have taken effect. Read the data first, or make the write safe to repeat, such as with a unique key.

**Do not set a statement timeout behind a proxy that shares server connections between its clients.** A timeout ends the connection whose id the server reported, which may serve another client of the proxy by then.

**Do not share a `PoolOption` or a `MysqlConnectionFactory` between items.** It is refused with `A pool option cannot be reused with another MySQL configuration item.` Create both inside each item method.

**Do not keep a coroutine alive with a borrowed connection.** A connection holds its pool slot until its coroutine ends, and a lost connection stays lost until then. Borrow in short-lived coroutines.
