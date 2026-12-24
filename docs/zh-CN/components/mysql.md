<p align="right">
  <a href="mysql.md">English</a> | <strong>中文文档</strong>
</p>

# SuperKernel MySQL

包：[`super-kernel/mysql`](https://github.com/super-kernel/mysql) · [Packagist](https://packagist.org/packages/super-kernel/mysql) · [文档索引](../README.zh-CN.md)

## 用途

`super-kernel/mysql` 通过 PDO 和 pdo_mysql 把 SuperKernel 应用连接到 MySQL。应用声明一个或多个命名连接；本包校验它们，为每个连接维护一个 `super-kernel/pool` 连接池，并让每个协程针对每个连接名称持有一个 `Database`，其连接在协程结束时归还给连接池。服务器必须是 MySQL 8.0 或更高版本。

应用可以用两种方式使用它，两者共享连接和事务：通过 `Database` 使用带绑定值的 SQL，以及通过 `EntityManager` 使用由注解映射到数据表的实体类。本包不提供查询构造器、实体之间的关联、延迟加载、复合主键、读写分离或静态代理；数据库结构迁移由 [`super-kernel/mysql-migration`](mysql-migration.zh-CN.md) 执行。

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

### 事务

`transaction(callable $callback)` 以数据库为参数运行回调：回调返回时提交，抛出异常时回滚并重新抛出该异常，并返回回调的结果。在已有事务中，它改为设置一个保存点，因此嵌套的 `transaction()` 可以单独失败，而外层事务继续。`beginTransaction()`、`commit()`、`rollBack()`、`inTransaction()` 和 `transactionLevel()` 可以手动控制同样的事务。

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

### 语句超时

不设限制时，语句等待 MySQL 的时间最长可达 PHP 的 `mysqlnd.net_read_timeout`，默认为一天，因此静默的服务器或永不结束的语句会让协程等待同样久。`statementTimeout` 限制一个条目的每条语句，包括 `EntityManager` 的语句；`timeout:` 则为单次调用替换它：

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

### 实体

实体是普通的类，由三个注解映射：

| 注解 | 目标 | 含义 |
| --- | --- | --- |
| `#[Table('name', connection: 'item')]` | 类 | 数据表，以及持有它的数据库所属的条目；不指定 `connection` 时为默认条目。 |
| `#[Column('name')]` | 属性 | 映射的列；未给出名称时，列名与属性名相同。 |
| `#[Id(generated: true)]` | 属性 | 主键列，它同样需要 `#[Column]`；`generated: false` 声明一个不由 MySQL 生成的主键。 |

列属性只有一个声明类型：`int`、`float`、`string`、`bool`、对应 JSON 列的 `array`、`DateTimeImmutable` 或 `DateTimeInterface`，或者一个回退枚举，每种都可以为可空类型。生成型主键是默认值为 `null` 或没有默认值的 `int` 或 `string`。映射在首次使用该类时读取并检查，无效的映射会抛出 `SuperKernel\Mysql\Exception\EntityMappingException`。

| `EntityManager` 的方法 | 作用 |
| --- | --- |
| `find($class, $id)` | 具有该主键的实体，或者 `null`。 |
| `findOneBy($class, $criteria, $orderBy)` | 第一个匹配的实体，或者 `null`。 |
| `findBy($class, $criteria, $orderBy, $limit, $offset)` | 所有匹配的实体。 |
| `count($class, $criteria)` | 匹配的行数。 |
| `query($class, $sql, $bindings)` | 由任意 SQL 的结果行构成的实体。 |
| `insert($entity)` | 插入该行；为 `null` 或未初始化的生成型主键会获得 MySQL 的 AUTO_INCREMENT 值。 |
| `update($entity)` | 更新具有该实体主键的行的每一列。 |
| `save($entity)` | 插入生成型主键为 `null` 或未初始化的实体，其他实体则更新。 |
| `delete($entity)` | 删除具有该实体主键的行。 |

条件是以属性名为键的值：普通值用 `=` 匹配，`null` 用 `IS NULL` 匹配，列表用 `IN` 匹配，列表中的 `null` 也会匹配 `NULL`。每个值都必须与它的列相符，这样 MySQL 比较时不会做转换：整数列用 `int` 或其数字字符串，文本列用 `string` 或 `int`，此外还有 `bool`、`DateTimeInterface`，以及该属性枚举的成员或值；其他值会抛出 `InvalidArgumentException`。排序是以属性名为键的 `ASC` 或 `DESC`。JSON 列不能作为条件。

实体在创建时不调用构造函数，只设置结果行中有对应列的属性。日期按数据库的时区读取，并且只接受精确的 `DATE`、`DATETIME` 和 `TIMESTAMP` 文本。`query()` 读出时缺少部分列的实体不能被更新，因为那样会覆盖它缺少的列。JSON 列映射为数组：对象成为关联数组，列表成为列表，因此空对象或键为从 `0` 开始的连续整数的对象会读成列表，超出 PHP 范围的整数会被拒绝。

实体操作使用协程中其条目的数据库，因此会参与该数据库的事务。

一个实体以及使用它的服务，分别保存为 `src/Shop/Customer.php` 和 `src/Shop/CustomerDirectory.php`：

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

在应用关闭期间注入 `MysqlPool`，并在协程中调用 `close()`。它会永久关闭所有连接池：之后的借用会抛出 `The MySQL pool is closed.` 仍被借用的连接会在它们的协程中完成工作，并在协程结束时被关闭。归还某个协程的连接时发生的失败会被保留，并由下一次借用或 `close()` 抛出一次。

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
| 无效的连接池上限 | `The MySQL pool must allow at least one connection.`、`The MySQL pool wait timeout must be finite and non-negative.` 或 `The MySQL pool capacity must match its connection limit.` |
| 其他类型的配置条目 | `The MySQL configuration item must be a MysqlConfig.` |
| 未知名称 | `No MySQL configuration item is registered for this name.`（`ConfigurationNotFoundException`） |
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
| `close()` 之后借用 | `The MySQL pool is closed.`（`LogicException`） |
| 在其他进程或线程中使用连接池 | `A MySQL pool cannot be shared between processes or threads.`（`PoolException`） |
| 无效的实体映射 | 例如 `… marks no column as its id.`（`EntityMappingException`） |
| 与列不相符的条件 | 例如 `The criterion for …::$id must be an int or its digits; string was given.`（`InvalidArgumentException`） |
| 属性无法接受的行值 | `The value of column … cannot be assigned to …`（`EntityMappingException`） |
| 更新读出时缺少部分列的实体 | `The … was read without all of its columns, so updating it would overwrite the ones it lacks; read it with find() or findBy() first.`（`EntityMappingException`） |

未标明类的消息属于 `SuperKernel\Mysql\Exception\InvalidMysqlConfigurationException`，会在创建连接池之前抛出。`SuperKernel\Mysql\Exception` 中的异常都实现了它的 `MysqlExceptionInterface`。

## 与其他包的关系

- [`super-kernel/pool`](pool.zh-CN.md) 为每个条目提供连接池、`PoolOption`、容量、健康检查和维护策略。
- [`super-kernel/config`](config.zh-CN.md) 找到 `#[Configuration]` 配置源，为条目命名并保留它们，并选出默认条目。
- [`super-kernel/di`](di.zh-CN.md) 向你的服务提供 `MysqlFactory`、`EntityManager`、`MysqlPool` 和 `MysqlOptionLoader`。
- [`super-kernel/server`](server.zh-CN.md)、[`super-kernel/swoole`](swoole.zh-CN.md) 和 [`super-kernel/http-server`](http-server.zh-CN.md) 运行借用数据库的协程；服务器的设置会启用套接字钩子。
- [`super-kernel/mysql-migration`](mysql-migration.zh-CN.md) 通过本包的条目执行数据库结构迁移。

## 不要这样做

**不要在获得 `Database` 的协程之外使用它。** 它会拒绝其他协程，因为两个协程共用一个连接会使它们的语句和事务交错。请在每个需要 MySQL 的协程中调用 `MysqlFactory::get()`。

**不要把会话状态留在连接上。** 用户变量、`SET SESSION` 的值、临时表和锁会到达下一个借用该连接的协程。请撤销它们，或者使用会废弃连接的 `pdo()`。

**不要在事务中捕获死锁后继续该事务。** 服务器已经回滚了它；在它回滚到开始之处以前，它之后的语句都会被拒绝。请整体重试该事务。

**不要未经检查就重复执行超时的写入。** 在事务之外或在提交时，它可能已经生效。请先读取数据，或者让该写入可以安全地重复执行，例如使用唯一键。

**不要在让多个客户端共用服务器连接的代理之后设置语句超时。** 超时会终止服务器所报告的 ID 对应的连接，而到那时该连接可能正在为代理的另一个客户端服务。

**不要更新由部分 SQL 读出的实体。** `query()` 的列清单如果漏掉了映射的列，得到的实体不能被更新。请先用 `find()` 或 `findBy()` 读取该实体。

**不要在条目之间共享 `PoolOption` 或 `MysqlConnectionFactory`。** 这会被拒绝，消息为 `A pool option cannot be reused with another MySQL configuration item.` 请在每个条目方法中分别创建它们。

**不要让借用了连接的协程一直存活。** 连接在其协程结束之前一直占用连接池的槽位，断开的连接在此之前也一直无法恢复。请在短命的协程中借用。

**不要依赖 JSON 对象的形状。** JSON 列映射为数组，因此空对象或键为 `0`、`1`……的对象会读成列表。形状重要时，请把该列映射到 `string` 属性并自行解码。
