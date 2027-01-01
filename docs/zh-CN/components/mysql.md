<p align="right">
  <a href="../../en/components/mysql.md">English</a> | <strong>中文文档</strong>
</p>

# SuperKernel MySQL

包：[`super-kernel/mysql`](https://github.com/super-kernel/mysql) · [Packagist](https://packagist.org/packages/super-kernel/mysql) · [文档索引](../../../README.zh-CN.md)

## 用途

`super-kernel/mysql` 通过 PDO 和 pdo_mysql 把 SuperKernel 应用连接到 MySQL。应用声明一个或多个命名连接；本包校验它们，为每个连接维护一个 `super-kernel/pool` 连接池，并让每个协程针对每个连接名称持有一个 `Database`，其连接在协程结束时归还给连接池。服务器必须是 MySQL 8.0.19 或更高版本。

应用通过 `Database` 使用 SQL，可以手写带绑定值的 SQL，也可以由不可变的查询构造器构建；[`super-kernel/orm`](orm.md) 在同样的连接和事务之上把实体类映射到数据表。事务通过保存点嵌套，并能在提交或回滚之后运行回调；`RollbackScope` 会撤销测试在数据库上运行的一切。本包不提供读写分离或静态代理；数据库结构迁移由 [`super-kernel/mysql-migration`](mysql-migration.md) 执行。

## 能力

### 声明连接

`SuperKernel\Mysql\Config\MysqlConfig` 是一个 final readonly 类，其公开属性保存一台服务器的设置：

| 属性 | 默认值 | 含义 |
| --- | --- | --- |
| `poolOption` | 必填 | 该连接的连接池所用的 `super-kernel/pool` 的 `PoolOption`，以 `MysqlConnectionFactory` 作为工厂。 |
| `host` | `'127.0.0.1'` | 服务器的主机名或地址；`localhost` 通过默认的 Unix 套接字连接。 |
| `port` | `3306` | TCP 端口，从 `1` 到 `65535`。 |
| `database` | `null` | 默认数据库，或者不指定。 |
| `username` | `'root'` | 用户名。 |
| `password` | `null` | 密码，调用栈中不会出现它。 |
| `charset` | `'utf8mb4'` | 连接的字符集。 |
| `collation` | `null` | 字符集的排序规则；`null` 保留字符集的默认排序规则。 |
| `timezone` | `null` | 会话时区，可以是 `+08:00` 这样的偏移量，或者 PHP 也认识的 `UTC` 这样的时区名。日期按它交换；`null` 保留服务器的时区，并按 PHP 的默认时区交换日期。 |
| `connectTimeout` | `1` | 建立连接允许耗费的整秒数，涵盖从 TCP 连接、服务器握手到会话设置的全过程。 |
| `statementTimeout` | `null` | 一条语句或事务命令允许耗费的秒数，至少为 `0.001`；超过后它会被终止，连接会被关闭。`null` 表示不设限制。 |

在一个标有 `#[Configuration(MysqlConfig::class)]` 并实现 `SuperKernel\Contract\MultipleConfigInterface` 的类中声明这些条目。每个标有 `#[Configuration]` 的无参数公开方法返回一个条目，以方法名命名。只有一个条目时它就是默认条目；有多个条目时，用 `#[Configuration(default: true)]` 标记默认条目。未知名称绝不会退回到其他条目。`super-kernel/config` 找到该类，在首次需要时创建每个条目，并保留该对象。

`SuperKernel\Mysql\Config\MysqlOptionLoader::get($name)` 在每次请求时先校验条目的设置再返回它，不会打开连接。请为每个条目提供它自己的 `PoolOption` 和 `MysqlConnectionFactory`；一个连接池选项服务两个条目会被拒绝。

一个带有默认连接和归档连接的配置，保存为 `src/Config/MysqlConfigurations.php`：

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

下面的示例使用这些数据表：

```sql
CREATE TABLE customers (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(80) NOT NULL, orders INT NOT NULL DEFAULT 0, joined_at DATETIME(6) NOT NULL);
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, customer_id INT NOT NULL, amount DECIMAL(10, 2) NOT NULL);
```

### 执行 SQL

`SuperKernel\Mysql\Factory\MysqlFactory::get(?string $name = null): Database` 返回当前协程针对某个条目的 `Database`；`null` 选择默认条目。请通过构造函数注入获得工厂，并在使用数据库的地方调用 `get()`。

| `Database` 的方法 | 结果 |
| --- | --- |
| `select($sql, $bindings, $timeout)` | 所有行，每行是以列名为键的数组。 |
| `selectOne($sql, $bindings, $timeout)` | 第一行，或者 `null`。 |
| `scalar($sql, $bindings, $timeout)` | 第一行的第一列，或者 `null`。 |
| `execute($sql, $bindings, $timeout)` | 发生变化的行数；本来就持有这些值的行不计在内。 |
| `lastInsertId()` | 最近一条语句生成的 AUTO_INCREMENT 值，或者 `'0'`。 |
| `timeZone()` | 交换日期所用的时区。 |
| `table($table, $alias)` | 通过[查询构造器](#查询构造器)查询该数据表。 |
| `query()` | 不带数据表的查询，用于 `fromSub()` 或只选择表达式。 |
| `pdo()` | 原生的 `Pdo\Mysql` 句柄；之后该连接会在协程结束时被关闭，而不是复用。 |

服务器会预处理每一条语句，每次调用执行一条；一个字符串中的多条语句会被拒绝。绑定值是对应 `?` 占位符的列表，或对应 `:name` 占位符的映射：

| PHP 值 | MySQL 收到的值 |
| --- | --- |
| `null` | `NULL` |
| `int`、`string` | 原值。 |
| `bool` | `1` 或 `0`。 |
| `float` | 精确的二进制 DOUBLE；INF 和 NAN 会被拒绝。 |
| `DateTimeInterface` | 它在 `timeZone()` 所返回时区中的日期和时间，有微秒时带上微秒。 |
| `BackedEnum` | 该成员的值。 |

结果行中的整数是 `int`，FLOAT 和 DOUBLE 列是 `float`；DECIMAL、日期时间和 JSON 列是字符串。语句失败时会抛出 `SuperKernel\Mysql\Exception\MysqlQueryException`，其 `sqlState` 和 `driverCode` 保存 SQLSTATE 和 MySQL 错误号，例如重复键为 `23000` 和 `1062`。

一个记录订单的服务，保存为 `src/Shop/OrderBook.php`：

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

### 查询构造器

`Database::table($table, $alias)` 在一个数据表上开始一个 `SuperKernel\Mysql\Query\QueryBuilder`，`Database::query()` 则开始一个不带数据表的查询。查询在开始它的那个 `Database` 上运行，因此使用该协程的连接，并参与它的事务。结果行与 `select()` 一样，是以列名为键的数组。

查询是不可变的。每个构建方法都返回一个新的查询，并保持调用它的那个查询不变，因此一个查询可以作为多个其他查询的基础。请保留返回值：

```php
$open = $database->table('orders')->where('amount', '>', '0');
$small = $open->where('amount', '<', '10.00');
$large = $open->where('amount', '>=', '100.00');

$open->where('customer_id', 7); // The result is dropped: $open is unchanged.
```

查询构造器会给它接受的每个名称加上引号，并绑定每个值；其他 SQL 文本只能来自 `Expression`：

| 位置 | 接受的形式 |
| --- | --- |
| 列，例如 `select()`、`where()`、`orderBy()`、`groupBy()`、`pluck()` 和 `update()` 中的列 | `name`、`table.name`、`table.*` 或 `*`；除星号形式外，后面都可以跟 `AS alias`。 |
| 数据表，例如 `table()`、`from()` 和各种连接中的数据表 | `name` 或 `schema.name`，后面可以跟 `AS alias`，也可以把别名作为下一个参数。 |
| `fromSub()` 和 `joinSub()` 的别名，以及插入或 upsert 的列 | 一个普通的 `name`。 |
| 比较运算符 | `=`、`<>`、`!=`、`<`、`<=`、`>`、`>=`、`<=>`、`LIKE` 和 `NOT LIKE`，大小写不限。 |
| 排序方向 | `ASC` 或 `DESC`，大小写不限。 |

名称由字母、数字、`_`、`$` 和 ASCII 以外的字符组成。其他任何 SQL 文本，例如函数调用或算术运算，都是一个 `SuperKernel\Mysql\Query\Expression`：`Expression::raw('COUNT(*) AS total')`，其中的值是 `?` 占位符，对应的绑定值放在一个列表中。接受列的方法也接受 `Expression`，而 `selectRaw()`、`whereRaw()`、`havingRaw()` 和 `orderByRaw()` 直接接受文本及其绑定值。值按照[执行 SQL](#执行-sql) 中的表格绑定，`Expression` 原样写入，查询则写成括号中的子查询。

条件之间用 AND 连接，它们的 `or` 形式用 OR 连接：

| 方法 | 条件 |
| --- | --- |
| `where($column, $value)`、`where($column, $operator, $value)` | 用 `=` 或给定运算符进行比较；值也可以是一个查询，作为子查询比较。 |
| `where(fn (QueryBuilder $query) => $query->…)` | 回调构建的条件，放在括号中。 |
| `whereNull($column)`、`whereNotNull($column)` | `IS NULL`、`IS NOT NULL`。 |
| `whereIn($column, $values)`、`whereNotIn($column, $values)` | 一个值列表，或一个查询。空列表不匹配任何行，空的 `whereNotIn()` 匹配所有行。 |
| `whereBetween($column, $minimum, $maximum)`、`whereNotBetween(…)` | 在两个值之间（`BETWEEN`）。 |
| `whereColumn($first, $operator, $second)` | 比较两列。 |
| `whereExists($query)`、`whereNotExists($query)` | 带子查询的 `EXISTS`。 |
| `whereRaw($sql, $bindings)` | SQL 文本及其绑定值。 |

在 MySQL 中，与 `null` 的比较不匹配任何行，IN 列表中的 `null` 也永远不会匹配，因此两者都会以 `InvalidArgumentException` 被拒绝：请使用 `whereNull()` 和 `orWhereNull()`。`having()`、`orHaving()`、`havingRaw()` 和 `orHavingRaw()` 接受与比较相同的形式，但不接受回调；它们的列可以是选择列表中的别名。

其他构建方法：

| 方法 | 作用 |
| --- | --- |
| `select(...$columns)`、`addSelect(...$columns)`、`selectRaw($sql, $bindings)`、`distinct()` | 选择列表；没有时为 `*`。 |
| `from($table, $alias)`、`fromSub($query, $alias)` | 数据表，或作为派生表的另一个查询的结果行。 |
| `join()`、`leftJoin()`、`rightJoin()` | 按两列连接，`join('orders', 'orders.customer_id', '=', 'customers.id')`，或按回调构建的条件连接：回调用收到的 `SuperKernel\Mysql\Query\JoinClause` 的 `on()`、`orOn()`、`where()` 和 `orWhere()` 构建条件。 |
| `crossJoin($table)`、`joinSub($query, $alias, …)`、`leftJoinSub($query, $alias, …)` | 不带条件的连接，或连接另一个查询的结果行。 |
| `groupBy(...$columns)` | `GROUP BY`。 |
| `orderBy($column, $direction)`、`orderByDesc($column)`、`orderByRaw($sql, $bindings)` | `ORDER BY`。 |
| `limit($limit)`、`offset($offset)` | `LIMIT` 和 `OFFSET`，MySQL 只在有限制时接受偏移。 |
| `union($query)`、`unionAll($query)` | 合并结果行。每个查询保留自己的排序和限制；要对合并后的行排序或限制，请通过 `fromSub()`。 |
| `lockForUpdate()`、`sharedLock()` | `FOR UPDATE` 或 `FOR SHARE`，在事务结束之前锁定读到的行。 |
| `skipLocked()`、`noWait()` | 在加锁之后使用：跳过其他事务锁定的行，或者立即失败而不是等待这些行。 |
| `all()` | 允许不带条件的 `update()`、`increment()`、`decrement()` 和 `delete()`。 |
| `timeout($seconds)` | 该查询运行的每条语句的[语句超时](#语句超时)，替代条目的超时；`null` 保留条目的超时。 |

运行查询的方法：

| 方法 | 结果 |
| --- | --- |
| `get()` | 所有行。 |
| `first()` | 第一行，或者 `null`。 |
| `value($column)` | 第一行的该列，或者 `null`。 |
| `pluck($column, $key)` | 每一行的该列，组成列表，或以键列为键。 |
| `exists()` | 是否有行匹配。 |
| `count()` | 查询返回的行数；当 `distinct()`、`groupBy()`、`having()`、`union()`、`limit()` 或 `offset()` 决定了这些行时，把查询作为派生表来计数。 |
| `max($column)`、`min($column)`、`sum($column)`、`avg($column)` | MySQL 返回的值，例如 DECIMAL 的和是字符串；没有行时为 `null`。它们拒绝被 `count()` 中列出的方法决定了结果行的查询；请改为对 `fromSub()` 查询做聚合。 |
| `paginate($perPage, $page)` | 一个 `SuperKernel\Mysql\Query\Page`，包含该页的 `items`、总行数 `total`、`perPage`、`page` 和 `lastPage()`，由两条语句读取。 |
| `chunkById($size, $callback, $column, $key)` | 按唯一且递增的键列排序，把结果行分块传给回调；每块由一条单独的语句读取，从上一块的最后一个键之后开始，直到行读完或回调返回 `false`。返回是否传递了所有块。 |
| `lazyById($size, $column, $key)` | 逐行返回结果，按 `chunkById()` 的方式分块读取。 |
| `insert($rows)`、`insertIgnore($rows)` | 插入一个以列为键的行，或一个列相同的行列表；返回插入的行数。`insertIgnore()` 跳过重复唯一键的行。 |
| `insertGetId($row)` | 插入一行，并以字符串形式返回 MySQL 为它生成的 AUTO_INCREMENT 值。 |
| `insertUsing($columns, $query)` | 把另一个查询的结果行插入这些列。 |
| `upsert($rows, $update)` | 插入这些行，并通过 `INSERT … ON DUPLICATE KEY UPDATE` 更新与某行主键或唯一键重复的行。`$update` 列出取插入值的列，或把列映射到一个值或一个 `Expression`；`null` 更新每个插入的列。返回 MySQL 计算的受影响行数：每插入一行计 1，每更新一行计 2，本来就持有这些值的行计 0。 |
| `update($values)` | 设置以列为键的值、`Expression` 或子查询；返回发生变化的行数。 |
| `increment($column, $amount, $extra)`、`decrement(…)` | 加上或减去该数量，并设置以列为键的额外值；返回发生变化的行数。 |
| `delete()` | 删除这些行；返回删除的行数。 |
| `toSql()`、`bindings()` | `get()` 运行的 SELECT（带 `?` 占位符）及其值。 |

不带条件的 `update()`、`increment()`、`decrement()` 和 `delete()` 会在执行任何语句之前抛出 `LogicException`，除非调用了 `all()`。对于 `upsert()`，MySQL 会检查数据表的每个唯一键，因此它不指定任何键。`chunkById()` 和 `lazyById()` 会自行对查询排序和限制；`$column` 可以带上数据表，例如 `orders.id`，当行中键的名称与列名不同时，由 `$key` 指定。`upsert()` 需要 MySQL 8.0.19 或更高版本，因为它通过别名引用插入的行。在其更新的 `Expression` 中，不加限定的列是该行的当前值，与 `update()` 中相同；`new_<column>` 是语句为该列插入的值，每一行各用自己的值，因此 `Expression::raw('total + new_total')` 会加上每一行插入的 total。如果表中也有名为 `new_<column>` 的列，MySQL 会拒绝这个有歧义的名称；此时请写成 `superkernel_row.new_<column>`。

下面的示例还会用到这些数据表：

```sql
CREATE TABLE customer_totals (customer_id INT PRIMARY KEY, total DECIMAL(10, 2) NOT NULL);
CREATE TABLE jobs (id INT AUTO_INCREMENT PRIMARY KEY, payload VARCHAR(200) NOT NULL, state VARCHAR(16) NOT NULL DEFAULT 'queued');
```

一个读取订单的服务，保存为 `src/Shop/OrderQueries.php`：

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

一页包含响应所需的内容：

```php
$page = $orderQueries->page(2);

printf("%d orders, page %d of %d\n", $page->total, $page->page, $page->lastPage());
foreach ($page->items as $order) {
    printf("#%d %s\n", $order['id'], $order['amount']);
}
```

一个写入数据的服务，保存为 `src/Shop/OrderWriter.php`：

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

`place()` 用一条语句把金额加到客户的总额上，或者在第一笔订单时插入总额。在 `claim()` 中，一个工作进程锁定的任务在它的事务结束之前会被其他工作进程跳过，因此并发的工作进程绝不会认领同一个任务。

`toSql()` 和 `bindings()` 显示查询发送的内容：

```php
$query = $database->table('orders')->where('customer_id', 7)->orderByDesc('id')->limit(5);

echo $query->toSql(), PHP_EOL;
var_dump($query->bindings());
```

它会输出：

```text
SELECT * FROM `orders` WHERE `customer_id` = ? ORDER BY `id` DESC LIMIT ?
array(2) {
  [0]=>
  int(7)
  [1]=>
  int(5)
}
```

### 事务

`transaction(callable $callback)` 以数据库为参数运行回调：回调返回时提交，抛出异常时回滚并重新抛出该异常，并返回回调的结果。在已有事务中，它改为设置一个保存点，因此嵌套的 `transaction()` 可以单独失败，而外层事务继续。`beginTransaction()`、`commit()`、`rollBack()`、`inTransaction()` 和 `transactionLevel()` 可以手动控制同样的事务。

`afterCommit(callable $callback)` 在事务提交后运行回调，`afterRollBack(callable $callback)` 在事务回滚时运行回调。回调加入最内层的未结束层级。释放保存点时（嵌套的 `transaction()` 返回时就会这样做），该层级的回调交给外层层级；回滚一个层级会运行它的 `afterRollBack` 回调并丢弃它的 `afterCommit` 回调；最外层事务的提交会在其数据行提交之后运行 `afterCommit` 回调。在事务之外，`afterCommit` 回调会立即运行，`afterRollBack` 回调会被忽略。回调按添加的顺序运行，即使前面的回调失败，后面的每个回调也都会运行。

下面的 `ConfirmationMailer` 代表你自己的发送邮件的服务。一个只在订单提交后才发送确认邮件、并在进程中某个客户的结账运行期间拒绝该客户第二次结账的结账服务，保存为 `src/Shop/Checkout.php`：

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

订单失败时，回滚会运行 `$finish` 并丢弃两个 `afterCommit` 回调，因此不会发出邮件。

协程结束时如果回调所在的层级仍未结束，`afterRollBack` 回调也会在其连接关闭之后运行，最内层的层级最先运行；此时运行的回调不能再使用该协程的数据库。在服务器结束了事务之后（例如发生死锁或隐式提交），以及在提交超过时限之后，层级也会在这里回滚。这时即使服务器已经提交了数据行，它的 `afterRollBack` 回调也会运行，因此这些回调并不意味着什么都没有写入。

回调的失败会在每个回调都运行之后，作为一个 `SuperKernel\Mysql\Exception\TransactionCallbackException` 一起抛出。它的 `committed` 表示事务是否已提交：`afterCommit` 回调为 `true`，`afterRollBack` 回调为 `false`。它的 `failures` 按回调运行的顺序列出每个失败，第一个失败同时也是它的前一个异常。无论如何，提交都保持有效。抛出它的位置是：

- `commit()` 和 `transaction()`，在最外层提交之后；
- `afterCommit()`，当它在事务之外立即运行回调时；
- `rollBack()`，在回滚之后，除非回滚本身失败；
- 连接池的下一次借用或 `MysqlPool::close()`，针对协程结束时运行的回调。

当 `transaction()` 的回调失败时，`transaction()` 重新抛出的是该失败，而不是其回滚所运行的 `afterRollBack` 回调的失败。

`transaction()` 的回调只能提交或回滚它自己开始的事务。回调结束了它所在的事务，或者遗留了未结束的事务时，`transaction()` 会抛出 `LogicException`，回滚回调遗留的事务，并且绝不提交并非由它开始的事务。

当服务器自行结束事务时，例如发生死锁（SQLSTATE `40001`，错误 `1213`）或执行了会隐式提交的语句（例如 DDL），数据库会以 SQLSTATE `25000` 拒绝该事务之后的每一条语句、保存点和提交，直到它回滚到开始之处。因此，捕获死锁之后的写入绝不会各自提交。请从最外层的 `transaction()` 开始，整体重试发生死锁的事务：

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

`TransactionCallbackException` 不是 `MysqlQueryException`，因此这个循环绝不会捕获它。`committed` 为 true 时，事务绝不能再次运行；请改为处理或报告失败的副作用：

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

### 回滚测试

`SuperKernel\Mysql\Testing\RollbackScope` 撤销测试在协程数据库上运行的一切，包括被测代码提交的事务，可配合 PHPUnit、其他测试框架使用，也可不用测试框架。`RollbackScope::run($database, $callback)` 在任何其他事务之外开启一个事务，以数据库为参数运行回调，无论回调如何结束都回滚它运行过的一切，并返回回调的结果；回调失败时抛出的是回调的失败，即使回滚也失败了也是如此。`RollbackScope::begin($database)` 开启同样的作用域并返回它，它的 `rollBack()` 把它回滚。

`Database` 属于它的协程，而 PHPUnit 在任何协程之外运行 `setUp()`、测试方法和 `tearDown()`。因此测试要在运行其主体的协程中开启和关闭作用域，例如 `Swoole\Coroutine\run()` 的协程，它同时也会启用套接字钩子。离开协程的异常会以致命错误结束进程，所以测试要保留失败，等 `run()` 返回之后再抛出，由 PHPUnit 报告。下面是对上文结账服务的测试，保存为 `tests/Shop/CheckoutTest.php`。它传入 `ConfirmationMailer` 的 mock，PHPUnit 可以为接口或非 final 的类创建 mock；`customers` 和 `orders` 数据表在测试运行之前已经存在，例如由 [`super-kernel/mysql-migration`](mysql-migration.md) 的迁移创建：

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

运行测试；`skernel test` 会先构建项目，再在受管 PHP 上运行 PHPUnit：

```bash
skernel test -- tests/Shop/CheckoutTest.php
```

最后会打印：

```text
OK (2 tests, 7 assertions)
```

第一个测试在 `RollbackScope::run()` 中运行结账。对代码而言，结账的 `transaction()` 作为事务提交，因此它的 `afterCommit` 回调在这次提交时、在 `place()` 返回之前运行：确认邮件在作用域仍未结束时到达 mock。第二个测试用 `begin()` 开启作用域，并在 `finally` 中把它回滚，这样无论测试如何结束，作用域都会结束；失败的插入会回滚结账的 `transaction()`，这会丢弃它的 `afterCommit` 回调，而作用域继续。随后每个作用域都回滚客户和订单，因此测试之后数据表的内容与测试之前相同。

在同一协程中通过 `MysqlFactory::get()`、`MysqlPool` 或 [`super-kernel/orm`](orm.md#回滚测试) 的实体获取同一条目数据库的代码，得到的是该作用域的 `Database`，并运行在作用域之内。它看不到作用域的事务，因此行为与生产环境中相同：

- `inTransaction()` 为 `false`，`transactionLevel()` 为 `0`。`commit()` 和 `rollBack()` 会抛出 `LogicException`，消息为 `No MySQL transaction is active.`，与在事务之外相同，因此代码既不能提交也不能结束作用域。
- 代码自己由 `transaction()` 或 `beginTransaction()` 开启的事务，是作用域事务中行为与事务一致的保存点：它们按生产环境中的层级和拒绝规则嵌套、提交和回滚，`transactionLevel()` 从 `1` 开始计数。
- `afterCommit` 回调在代码最外层的事务提交时运行，在代码的事务之外则立即运行；释放内层层级时会把它的回调交给外层层级，与生产环境中相同。代码提交的内容此后只有作用域的连接看得到。
- 代码回滚的层级会立即运行它的 `afterRollBack` 回调，并丢弃它的 `afterCommit` 回调。作用域的回滚也会撤销代码的提交，因此它会在仍未结束的事务的回调之后，运行在代码事务之外添加的、以及由其提交保留下来的 `afterRollBack` 回调，最内层的层级最先运行。
- 协程结束时如果作用域仍未结束，它会像未结束的事务一样被回滚：连接被丢弃，`afterRollBack` 回调运行，它们的失败由连接池的下一次借用抛出。

作用域以 `LogicException` 拒绝下列调用，并保持原样：

| 情形 | 消息 |
| --- | --- |
| 在事务中调用 `begin()` 或 `run()` | `A rollback scope must begin outside a MySQL transaction.` |
| 数据库上已有作用域时调用 `begin()` 或 `run()` | `A rollback scope is already open on this MySQL database.` |
| 第二次调用 `rollBack()`，或在另一个作用域开始之后调用旧作用域的 `rollBack()` | `The rollback scope has already been rolled back.` |
| 在代码的事务之外调用数据库的 `commit()` 或 `rollBack()` | `No MySQL transaction is active.` |
| 在其他协程中调用 `begin()` 或 `rollBack()` | `The MySQL database belongs to another coroutine; get one in this coroutine from MysqlFactory.` |
| 以协程已结束的 `Database` 调用 `begin()` | `The MySQL session has already finished.` |

作用域中失败的语句照常抛出异常，作用域继续。`rollBack()` 用一条 `ROLLBACK` 回滚作用域的事务及其中代码仍未结束的每个事务，运行 `afterRollBack` 回调，并关闭作用域，即使它失败也是如此，除非调用它的是其他协程。然后它会抛出：

- `MysqlQueryException`，当 MySQL 拒绝 `ROLLBACK` 或超过条目的时限时；此时协程结束时连接会被丢弃，因为事务在服务器上可能仍未结束；
- SQLSTATE 为 `25000` 的 `MysqlQueryException`，消息为 `The MySQL server ended the rollback scope's transaction, such as on a deadlock or with a statement that commits implicitly; what the scope ran before an implicit commit stays committed.`，当服务器自己结束了作用域的事务时。在会隐式提交的语句（例如 `CREATE TABLE`）之后，作用域之后的语句就已经会抛出 SQLSTATE 为 `25000` 的 `The MySQL server ended the transaction, such as on a deadlock or an implicit commit; roll it back to where it began before running statements.`；
- `committed` 为 false 并包含每个失败的 `TransactionCallbackException`，当 `afterRollBack` 回调失败时，例如 `The MySQL transaction ended without a commit here, and 2 afterRollBack callbacks failed; the first failed with: …`。

前两种优先于回调的失败，回调无论如何都会运行。语句超时关闭了连接、从而回滚了一切之后，`rollBack()` 不会抛出它自己的异常。

作用域有以下限制：

- 其他协程和连接看不到作用域写入的内容，作用域也不会撤销它们写入的内容。子协程会得到它自己的数据库。
- 作用域获取的锁会一直保持到它回滚为止：写入相同数据行的其他连接会等待，直到 `innodb_lock_wait_timeout` 以错误 `1205` 结束它的语句。
- 会隐式提交的语句（例如 `CREATE TABLE` 或其他 DDL 语句）会提交作用域在它之前运行的内容，这些内容会留在数据库中。请在作用域开始之前创建数据表。

### 语句超时

不设限制时，语句等待 MySQL 的时间最长可达 PHP 的 `mysqlnd.net_read_timeout`，默认为一天，因此静默的服务器或永不结束的语句会让协程等待同样久。`statementTimeout` 限制一个条目的每条语句，包括查询构造器和 [`super-kernel/orm`](orm.md) 实体的语句；`timeout:` 为单次调用替换它，`timeout()` 则为查询构造器的单个查询替换它：

```php
$config = new MysqlConfig(poolOption: $poolOption, database: 'shop', statementTimeout: 5.0);

$orders = $database->select('SELECT id, amount FROM orders WHERE customer_id = ?', [$customerId]);
$totals = $database->select('SELECT customer_id, SUM(amount) FROM orders GROUP BY customer_id', timeout: 300.0);
```

第一条语句最多可以耗费 5 秒，第二条最多 5 分钟，都从预处理算到收到最后一行为止。条目的超时也适用于开始、提交和回滚事务，以及连接池的健康检查。超过时限的语句会抛出 SQLSTATE 为 `HYT00`、没有 `driverCode` 的 `MysqlQueryException`，并留下以下状态：

- 它的连接被关闭，该协程不会得到新的连接：之后的语句会抛出 `MysqlConnectionException`。请在另一个协程中继续。
- 它的事务被回滚。与死锁之后一样，之后的语句、保存点和提交都会以 SQLSTATE `25000` 被拒绝，直到该事务回滚到开始之处；`transaction()` 会自行完成回滚，并重新抛出该超时。
- 服务器本来仍会把该语句执行完并一直持有它的锁，因此会有一个连接池之外的短暂连接，以条目自己的凭据用 `KILL` 在服务器上终止它。MySQL 允许每个用户终止自己的连接。如果该连接到达的是另一台服务器，例如在故障转移之后，则不会终止任何语句。

当事务之外的写入或提交超时时，服务器可能刚好在此之前完成了它，也可能没有收到 `KILL`，因此无法确定它是否已经生效。

连接上第一条带超时的语句之前，会先执行一条查询连接 ID 的语句。如果要用 `SELECT ROW_COUNT()` 或 `SHOW WARNINGS` 之类的 SQL 查询前一条语句的情况，请给前一条语句也加上超时。

### 每个协程的连接

协程对每个条目持有一个 `Database`，也就是一个连接，直到协程结束。之后干净的连接会归还给连接池供下一个协程使用，而仍有未结束事务的连接（关闭时会回滚该事务）、链路已断开的连接和调用过 `pdo()` 的连接都会被关闭。断开的连接要到之后的协程才会被替换，因此长时间运行的协程（例如消费循环）应当在短命的子协程中借用。

`Database` 属于它的协程：其他协程使用它会得到 `LogicException`，它的协程结束之后的任何使用也是如此。请在每个需要 MySQL 的协程中调用 `MysqlFactory::get()`。

SQL 留在会话中的状态，例如用户变量、`SET SESSION` 的值、临时表和锁，会随连接留给之后借用它的协程，因为 PDO 无法重置会话。请在协程结束之前撤销这些状态，或者通过 `pdo()` 修改会话，这样连接会被废弃。

### Swoole 的套接字钩子

只有借助 Swoole 的套接字钩子，PDO 等待 MySQL 时才不会阻塞所在线程：TCP 钩子，对 `localhost` 而言是 Unix 套接字钩子。`Swoole\Coroutine\run()` 会启用这些钩子，但除非设置另有指定，Swoole 服务器启动的工作进程不带钩子，因此请在你的 `SwooleServerConfigInterface` 的 `settings()` 中加入钩子标志：

```php
public function settings(): array
{
    return [
        Constant::OPTION_ENABLE_COROUTINE => true,
        Constant::OPTION_HOOK_FLAGS       => SWOOLE_HOOK_ALL,
    ];
}
```

缺少钩子时，在协程中连接或借用会抛出 `MysqlConnectionException`，而不是阻塞该线程的所有协程。

### 关闭

在应用关闭期间注入 `MysqlPool`，并在协程中调用 `close()`。它会永久关闭所有连接池：之后的借用会抛出 `The MySQL pool is closed.` 仍被借用的连接会在它们的协程中完成工作，并在协程结束时被关闭。归还某个协程的连接时发生的失败会被保留，并由下一次借用或 `close()` 抛出一次。它可能是该协程遗留的未结束事务的 `afterRollBack` 回调所引起的 `TransactionCallbackException`。

### 进程与线程

连接池属于创建它的进程和线程；在其他进程或线程中使用它会抛出 `A MySQL pool cannot be shared between processes or threads.`

## 错误

| 情形 | 消息 |
| --- | --- |
| 主机为空，或者含有 NUL 字节或分号 | `The MySQL host must be non-empty and contain no NUL bytes or semicolons.` |
| 端口不在 `1` 到 `65535` 之间 | `The MySQL TCP port must be between 1 and 65535.` |
| 数据库为空，或者含有 NUL 字节或分号 | `The MySQL database must be non-empty and contain no NUL bytes or semicolons when it is given.` |
| 用户名为空，或者含有 NUL 字节 | `The MySQL username must be non-empty and contain no NUL bytes.` |
| 密码含有 NUL 字节 | `The MySQL password must contain no NUL bytes.` |
| 字符集或排序规则含有字母、数字和下划线以外的字符 | `The MySQL charset must consist of letters, digits, and underscores.` 或 `The MySQL collation must consist of letters, digits, and underscores.` |
| 时区不是 PHP 认识的偏移量或时区名 | `The MySQL time zone must be an offset such as +08:00 or a zone name such as UTC.` |
| 连接超时小于一秒 | `The MySQL connect timeout must be at least one second.` |
| 条目的语句超时不是有限值或小于一毫秒 | `The MySQL statement timeout must be finite and at least 0.001 seconds when it is given.` |
| 无效的连接池等待超时 | `The MySQL pool wait timeout must be finite and non-negative.` |
| 其他类型的配置条目 | `The MySQL configuration item must be a MysqlConfig.` |
| 未知名称 | `No MySQL configuration item is named "<name>".`（`ConfigurationNotFoundException`） |
| 没有任何 MySQL 配置时不带名称的访问 | `No default MySQL configuration item is declared.`（`ConfigurationNotFoundException`） |
| 一个 `PoolOption` 用于两个条目 | `A pool option cannot be reused with another MySQL configuration item.`（`InvalidArgumentException`） |
| 在协程之外借用 | `MySQL connection acquisition requires an active Swoole coroutine.`（`PoolException`） |
| 协程缺少其主机所需的套接字钩子 | `A coroutine can use MySQL only with Swoole's socket hooks, or each query blocks its thread; enable them with the server setting hook_flags or Swoole\Runtime::enableCoroutine(), such as SWOOLE_HOOK_ALL.`（`MysqlConnectionException`） |
| 连接失败 | `Connecting to MySQL failed with MySQL error 1045.`，驱动的消息在异常的原因中（`MysqlConnectionException`） |
| 在协程中建立连接的耗时超过 `connectTimeout`，例如服务器接受连接后一直不应答 | `Connecting to MySQL took longer than its connect timeout of 1 s.`，驱动的消息在异常的原因中（`MysqlConnectionException`） |
| `Database` 被其他协程使用 | `The MySQL database belongs to another coroutine; get one in this coroutine from MysqlFactory.`（`LogicException`） |
| 协程结束之后使用 `Database` | `The MySQL session has already finished.`（`LogicException`） |
| 其他类型的绑定值，或者 INF 或 NAN | `A MySQL binding must be null, a scalar, a DateTimeInterface, or a BackedEnum; stdClass was given.` 或 `A MySQL binding must be a finite float; MySQL stores no INF or NAN.`（`InvalidArgumentException`） |
| 混用位置与名称的绑定值 | `MySQL bindings must be a list for ? placeholders or a map for :name placeholders.`（`InvalidArgumentException`） |
| 语句失败 | 驱动的消息，附带 `sqlState` 和 `driverCode`（`MysqlQueryException`） |
| 语句的耗时超过其超时 | `A MySQL statement took longer than its timeout of 5 s; its connection is closed.`，驱动的消息在异常的原因中（`MysqlQueryException`，SQLSTATE `HYT00`） |
| 超时关闭了连接之后继续使用 `Database` | `The MySQL connection was closed when a statement took longer than its timeout; another coroutine gets a new one.`（`MysqlConnectionException`） |
| `timeout:` 参数不是有限值或小于一毫秒 | `A MySQL statement timeout must be a finite number of seconds and at least 0.001.`（`InvalidArgumentException`） |
| 在服务器已结束的事务中继续工作 | `The MySQL server ended the transaction, such as on a deadlock or an implicit commit; roll it back to where it began before running statements.`（`MysqlQueryException`，SQLSTATE `25000`） |
| 没有事务时提交或回滚 | `No MySQL transaction is active.`（`LogicException`） |
| 不平衡的 `transaction()` 回调 | `A transaction() callback must commit or roll back the transactions it begins, and no other.`（`LogicException`） |
| 在事务中开启回滚作用域 | `A rollback scope must begin outside a MySQL transaction.`（`LogicException`） |
| 数据库上已有回滚作用域时再开启一个 | `A rollback scope is already open on this MySQL database.`（`LogicException`） |
| 再次回滚回滚作用域，或在另一个作用域开始之后回滚它 | `The rollback scope has already been rolled back.`（`LogicException`） |
| 回滚一个其事务已被服务器结束的作用域，例如在隐式提交之后 | `The MySQL server ended the rollback scope's transaction, such as on a deadlock or with a statement that commits implicitly; what the scope ran before an implicit commit stays committed.`（`MysqlQueryException`，SQLSTATE `25000`） |
| `afterCommit` 回调失败 | `The MySQL transaction committed, but 1 afterCommit callback failed; the first failed with: …`（`TransactionCallbackException`，`committed` 为 true） |
| `afterRollBack` 回调失败 | `The MySQL transaction ended without a commit here, and 2 afterRollBack callbacks failed; the first failed with: …`（`TransactionCallbackException`，`committed` 为 false） |
| `close()` 之后借用 | `The MySQL pool is closed.`（`LogicException`） |
| 在其他进程或线程中使用连接池 | `A MySQL pool cannot be shared between processes or threads.`（`PoolException`） |

未标明类的消息属于 `SuperKernel\Mysql\Exception\InvalidMysqlConfigurationException`，会在创建连接池之前抛出。`SuperKernel\Mysql\Exception` 中的异常都实现了它的 `MysqlExceptionInterface`。

查询构造器会拒绝它无法安全写出的内容。其中未标明类的消息属于 `InvalidArgumentException`：

| 情形 | 消息 |
| --- | --- |
| 不是查询构造器接受的名称的文本 | `The query builder takes "…" for no MySQL name; write such SQL as an Expression.`，别名或插入的列为 `The query builder takes "…" for no MySQL name without a table; write such SQL as an Expression.`，`*` 之类的数据表为 `The query builder takes "…" for no MySQL table.` |
| 其他比较运算符 | `A MySQL comparison operator must be one of =, <>, !=, <, <=, >, >=, <=>, LIKE, and NOT LIKE; "…" was given.` |
| 与 `null` 比较 | `A MySQL comparison with null matches no row; use whereNull() or whereNotNull() instead.` |
| 与数组比较 | `A MySQL comparison takes one value; use whereIn() for a list.` |
| IN 列表中的 `null` | `A MySQL IN condition never matches null; add whereNull() or orWhereNull() for it.` |
| 不是列表的 IN 值 | `The values of a MySQL IN condition must be a list.` |
| BETWEEN 的边界为 `null` | `The bounds of a MySQL BETWEEN condition must not be null.` |
| 没有添加任何条件的条件回调 | `A group of MySQL conditions must add at least one condition.` |
| 返回值不是其查询的条件回调 | `A condition callback must return the query that it built.` |
| 返回其他值的连接回调，或没有条件的连接子句 | `A join callback must return the JoinClause that it built, with at least one condition; use crossJoin() for a join without one.` |
| 按列连接时缺少运算符和第二列 | `A MySQL join on a column needs an operator and a second column, or a callback that builds its condition.` |
| `Expression` 的绑定值以名称为键 | `The bindings of a MySQL expression must be a list for its ? placeholders.` |
| 其他排序方向 | `A MySQL order direction must be ASC or DESC.` |
| 负数的限制或偏移 | `A MySQL query limit must not be negative.` 或 `A MySQL query offset must not be negative.` |
| 小于 1 的块大小 | `A MySQL chunk size must be at least 1.` |
| 小于 1 的页大小或页码 | `A page size and a page number must be at least 1.` |
| 没有行的插入 | `A MySQL insert needs at least one row.` |
| 插入中某行没有以列为键的值 | `Each row of a MySQL insert must hold values keyed by column.` |
| 插入中各行的列不同 | `Every row of a MySQL insert must have the same columns.` |
| 用列表调用 `insertGetId()` | `insertGetId() inserts one row keyed by column.` |
| 没有列的 `insertUsing()` | `A MySQL insert from a query needs the columns that it fills.` |
| 没有以列为键的值的 `update()` | `A MySQL update needs values keyed by column.` |
| 更新为空的 `upsert()` | `A MySQL upsert needs at least one column to update, or null for all.` |
| 要更新的列不是名称的 `upsert()` | `A MySQL upsert lists the columns to update by name.` |
| 不带条件也没有 `all()` 的更新或删除 | `A MySQL update or delete without a condition needs ->all().`（`LogicException`） |
| 通过没有数据表的查询或 `fromSub()` 写入 | `A MySQL insert, update, or delete needs a table; a query from a derived table or from none writes nothing.`（`LogicException`） |
| 没有限制的偏移 | `A MySQL query offset needs a limit.`（`LogicException`） |
| 没有可连接数据表的连接 | `A MySQL join needs a table in FROM to join.`（`LogicException`） |
| 没有加锁的 `skipLocked()` 或 `noWait()` | `skipLocked() and noWait() need lockForUpdate() or sharedLock() first.`（`LogicException`） |
| 对带限制的查询调用 `paginate()` | `paginate() limits the query itself; leave out limit() and offset().`（`LogicException`） |
| 对已排序或带限制的查询调用 `chunkById()` 或 `lazyById()` | `chunkById() and lazyById() order and limit the query themselves; leave out orderBy(), limit(), and offset().`（`LogicException`） |
| 行中没有键时调用 `chunkById()` 或 `lazyById()` | `chunkById() and lazyById() need the key "id" in every row.`（`LogicException`） |
| 对结果行已被决定的查询调用 `max()`、`min()`、`sum()` 或 `avg()` | `max() needs a query without distinct(), groupBy(), having(), union(), limit(), and offset(); aggregate a fromSub() query instead.`，以方法命名（`LogicException`） |

## 与其他包的关系

- [`super-kernel/pool`](pool.md) 为每个条目提供连接池、`PoolOption`、容量、健康检查和维护策略。
- [`super-kernel/config`](config.md) 找到 `#[Configuration]` 配置源，为条目命名并保留它们，并选出默认条目。
- [`super-kernel/di`](di.md) 向你的服务提供 `MysqlFactory`、`MysqlPool` 和 `MysqlOptionLoader`。
- [`super-kernel/server`](server.md)、[`super-kernel/swoole`](swoole.md) 和 [`super-kernel/http-server`](http-server.md) 运行借用数据库的协程；服务器的设置会启用套接字钩子。
- [`super-kernel/mysql-migration`](mysql-migration.md) 通过本包的条目执行数据库结构迁移。
- [`super-kernel/orm`](orm.md) 在本包的条目、数据库和事务之上把实体类映射到数据表。

## 不要这样做

**不要在获得 `Database` 的协程之外使用它。** 它会拒绝其他协程，因为两个协程共用一个连接会使它们的语句和事务交错。请在每个需要 MySQL 的协程中调用 `MysqlFactory::get()`。

**不要把会话状态留在连接上。** 用户变量、`SET SESSION` 的值、临时表和锁会到达下一个借用该连接的协程。请撤销它们，或者使用会废弃连接的 `pdo()`。

**不要在事务中捕获死锁后继续该事务。** 服务器已经回滚了它；在它回滚到开始之处以前，它之后的语句都会被拒绝。请整体重试该事务。

**不要因为任何离开事务的异常而重试事务。** 只重试 SQLSTATE 为 `40001` 的 `MysqlQueryException`。`TransactionCallbackException` 报告的是一个已经结束的事务的回调，`committed` 为 true 时，该事务已经写入了它的数据行。

**不要在回滚作用域中创建数据表。** `CREATE TABLE` 与每一条会隐式提交的语句一样，会提交作用域在它之前运行的内容，这些内容随后会留在数据库中，而作用域之后的语句及其回滚都会抛出 SQLSTATE `25000`。请在作用域开始之前创建数据表，例如通过 [`super-kernel/mysql-migration`](mysql-migration.md) 的迁移。

**不要在测试协程之外的 `setUp()` 中开启回滚作用域。** 作用域属于开启它的协程的 `Database`。在单独的协程中开启的作用域，例如在 `setUp()` 中的 `run()` 里开启的，会在该协程结束时被回滚，而测试的协程会得到另一个不在任何作用域中的 `Database`，它的写入会提交；在任何协程之外，`MysqlFactory::get()` 会抛出 `MySQL connection acquisition requires an active Swoole coroutine.` 请在运行测试主体的协程中开启和回滚作用域。

**不要指望其他协程的连接能看到或撤销作用域的数据行。** 子协程，或者服务器处理的请求，会在另一个连接上得到它自己的数据库：它看不到作用域写入的内容，它的写入会提交，并且它会等待作用域锁定的数据行。请在作用域的协程中运行被测代码。

**不要在回滚作用域中获取 `pdo()` 并以原生方式提交。** 原生提交会永久提交作用域的事务，作用域无法撤销它：如果之后没有语句，`rollBack()` 不会抛出任何异常，数据行会留下；之后的一条语句也会提交，而再之后的语句和回滚会抛出 SQLSTATE `25000`。请使用 `Database` 的事务，它们会成为作用域的保存点。

**不要丢弃构建方法的返回值。** 单独调用 `$query->where(...)` 不会改变任何东西，以这种方式构建的更新或删除会因为没有 `all()` 而被拒绝。请保留返回值：`$query = $query->where(...)`。

**不要把输入放进 SQL 文本。** 请把它作为值传入，或作为 `Expression` 的绑定值传入，绝不要放在 `Expression` 或 `...Raw()` 方法的文本中。

**不要指望 `upsert()` 只针对一个唯一键。** MySQL 会检查数据表的每个主键和唯一键，即使插入的行与多行的键重复，也只更新其中一行。请让数据表只有一个可能被这些行重复的唯一键。

**不要未经检查就重复执行超时的写入。** 在事务之外或在提交时，它可能已经生效。请先读取数据，或者让该写入可以安全地重复执行，例如使用唯一键。

**不要在让多个客户端共用服务器连接的代理之后设置语句超时。** 超时会终止服务器所报告的 ID 对应的连接，而到那时该连接可能正在为代理的另一个客户端服务。

**不要在条目之间共享 `PoolOption` 或 `MysqlConnectionFactory`。** 这会被拒绝，消息为 `A pool option cannot be reused with another MySQL configuration item.` 请在每个条目方法中分别创建它们。

**不要让借用了连接的协程一直存活。** 连接在其协程结束之前一直占用连接池的槽位，断开的连接在此之前也一直无法恢复。请在短命的协程中借用。
