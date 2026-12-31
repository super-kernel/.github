<p align="right">
  <a href="../../en/components/orm.md">English</a> | <strong>中文文档</strong>
</p>

# SuperKernel ORM

包：[`super-kernel/orm`](https://github.com/super-kernel/orm) · [Packagist](https://packagist.org/packages/super-kernel/orm) · [文档索引](../../../README.zh-CN.md)

## 用途

`super-kernel/orm` 用注解把普通的类映射到数据表，并通过 `EntityManager` 把它们作为实体读取和写入。它运行在 [`super-kernel/mysql`](mysql.md) 之上：实体使用它的配置条目和连接池，以及协程中其条目的 `Database`，因此会参与它的事务。它支持的唯一数据库是 MySQL 8.0.19 或更高版本。

用 `composer require super-kernel/orm` 安装它，这也会安装 `super-kernel/mysql`，并按 mysql 页面的[声明连接](mysql.md#声明连接)一节声明连接。`EntityManager` 是从构建元数据中找到的：安装本包后请重新运行 `skernel build`，或者用会先构建的 `skernel run` 启动。实体类不需要构建，因为映射会在首次使用该类时从类中读取。

本包不提供实体之间的关联、延迟加载、复合主键、实体之间的继承、标识映射、变更跟踪、Active Record 基类或静态代理：每次读取都返回新的对象，更新会写入每一列。数据库结构迁移由 [`super-kernel/mysql-migration`](mysql-migration.md) 执行。

## 能力

### 映射实体

实体是普通的类，由 `SuperKernel\Orm\Attribute` 的三个注解映射：

| 注解 | 目标 | 含义 |
| --- | --- | --- |
| `#[Table('name', connection: 'item')]` | 类 | 数据表，以及持有它的数据库所属的条目；不指定 `connection` 时为默认条目。 |
| `#[Column('name')]` | 属性 | 映射的列；未给出名称时，列名与属性名相同。 |
| `#[Id(generated: true)]` | 属性 | 主键列，它同样需要 `#[Column]`；`generated: false` 声明一个不由 MySQL 生成的主键。 |

列属性只有一个声明类型：`int`、`float`、`string`、`bool`、对应 JSON 列的 `array`、`DateTimeImmutable` 或 `DateTimeInterface`，或者一个回退枚举，每种都可以为可空类型。生成型主键是默认值为 `null` 或没有默认值的 `int` 或 `string`。映射在首次使用该类时读取并检查，无效的映射会抛出 `SuperKernel\Orm\Exception\EntityMappingException`，不存在的类或未声明 `#[Table]` 的类也是如此。

### 读取和写入实体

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

### 事务与失败

实体操作使用协程中其条目的数据库，因此会参与该数据库的事务，实体与 [`super-kernel/mysql`](mysql.md) 的 SQL 或查询构造器一同提交或回滚。它们只能在协程中运行；在其他地方，它们会抛出 `super-kernel/mysql` 拒绝借出数据库时使用的 `SuperKernel\Pool\Exception\PoolException`。

执行失败的语句会原样抛出 `super-kernel/mysql` 的 `SuperKernel\Mysql\Exception\MysqlQueryException`，带有它的 `sqlState` 和 `driverCode`，因此针对死锁的重试捕获的类型与使用 SQL 时相同。`EntityMappingException` 实现了 `SuperKernel\Orm\Exception\OrmExceptionInterface`，这是报告本包无法映射、读取或写入某个实体的异常所实现的接口；不相符的条件、排序、限制或偏移量会抛出 PHP 的 `InvalidArgumentException`。

### 示例

这些示例使用 mysql 页面中的 `customers` 数据表：

```sql
CREATE TABLE customers (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(80) NOT NULL, orders INT NOT NULL DEFAULT 0, joined_at DATETIME(6) NOT NULL);
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, customer_id INT NOT NULL, amount DECIMAL(10, 2) NOT NULL);
```

一个实体和使用它的服务，分别保存为 `src/Shop/Customer.php` 和 `src/Shop/CustomerDirectory.php`：

```php
<?php

declare(strict_types=1);

namespace Src\Shop;

use DateTimeImmutable;
use SuperKernel\Orm\Attribute\Column;
use SuperKernel\Orm\Attribute\Id;
use SuperKernel\Orm\Attribute\Table;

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
use SuperKernel\Mysql\Database;
use SuperKernel\Mysql\Factory\MysqlFactory;
use SuperKernel\Orm\EntityManager;

#[Provider(CustomerDirectory::class)]
final readonly class CustomerDirectory
{
    public function __construct(private EntityManager $entities, private MysqlFactory $mysql)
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

    /** Registers the customer together with a first order, or neither. */
    public function registerWithOrder(string $name, string $amount): Customer
    {
        return $this->mysql->get()->transaction(function (Database $database) use ($name, $amount): Customer {
            $customer = $this->register($name);
            $database->table('orders')->insert(['customer_id' => $customer->id, 'amount' => $amount]);
            $database->table('customers')->where('id', $customer->id)->increment('orders');

            return $customer;
        });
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

`registerWithOrder()` 在同一个事务中保存实体，并通过查询构造器写入订单，因此插入失败时客户也会被撤销。查询构造器递增的 `orders` 计数位于数据行中，而不在 `register()` 返回的 `Customer` 中；要看到它，请用 `find()` 重新读取该实体。

区分两类失败：

```php
use SuperKernel\Mysql\Exception\MysqlQueryException;
use SuperKernel\Orm\Exception\OrmExceptionInterface;

try {
    $directory->rename($id, $name);
} catch (OrmExceptionInterface $exception) {
    // An entity that cannot be mapped, read, or written: a defect in the entity or in the code that uses it.
} catch (MysqlQueryException $exception) {
    // A failing statement, such as a deadlock with SQLSTATE 40001, as with SQL.
}
```

## 错误

| 情形 | 消息 |
| --- | --- |
| 不存在的类，或未声明 `#[Table]` 的类 | `… is not an entity: Class "…" does not exist` 或 `… is not an entity: it declares no SuperKernel\Orm\Attribute\Table.` |
| 抽象类、接口或枚举 | `… must be a concrete class to be an entity.` |
| 名称为空的映射注解 | `… declares a mapping attribute with an invalid argument: Table name must be non-empty and contain no NUL bytes.`，连接名或列名同理 |
| 没有主键、两个主键，或没有列的主键 | `… marks no column as its id.`、`… marks more than one id.` 或 `…::$… marks an id without a column.` |
| 其他类型的生成型主键，或默认值不为 `null` 的生成型主键 | `…::$… is a generated id, which must be an int or a string.` 或 `…::$… is a generated id, which must default to null or have no default.` |
| 映射了两次的列 | `… maps the column … twice.` |
| 静态、无类型、联合类型或不受支持类型的属性 | `…::$… is static and cannot be a column.`、`…::$… needs one declared type to be a column.` 或 `…::$… has the type …, which a column cannot hold; use int, float, string, bool, array, DateTimeImmutable, or a backed enum.` |
| 指向不存在的列的条件或排序 | `… maps no column to a property named ….` |
| 作为条件的 JSON 列 | `The JSON column … cannot be a criterion; select it with SQL instead.` |
| 属性无法接受的行值 | `The value of column … cannot be assigned to …::$….` |
| 写入数据行时未初始化的属性 | `…::$… must be initialized before its row is written.` |
| JSON 无法编码的数组 | `The value of …::$… cannot be encoded as JSON for column ….` |
| 更新读出时缺少部分列的实体 | `The … was read without all of its columns, so updating it would overwrite the ones it lacks; read it with find() or findBy() first.` |
| 更新或删除没有主键的实体 | `The … to update has no id.` 或 `The … to delete has no id.` |
| 对主键不由 MySQL 生成的实体调用 `save()` | `… has an id that MySQL does not generate; use insert() or update() for it.` |
| 插入时持有 `null` 的只读生成型主键 | `…::$… is a readonly generated id that already holds null; leave it uninitialized until insert().` |
| 没有 AUTO_INCREMENT 的生成型主键，在该行插入之后 | `MySQL generated no AUTO_INCREMENT value for the … row; an id without AUTO_INCREMENT needs #[Id(generated: false)] and a value before insert().` |
| 与列不相符的条件 | 例如 `The criterion for …::$id must be an int or its digits; string was given.`（`InvalidArgumentException`） |
| 不是列表的 IN 条件 | `The IN criterion for … must be a list.`（`InvalidArgumentException`） |
| 其他排序方向、负数限制，或没有限制的偏移量 | `An order direction must be ASC or DESC.`、`A limit must not be negative.` 或 `An offset needs a limit and must not be negative.`（`InvalidArgumentException`） |
| 在协程之外执行实体操作 | `MySQL connection acquisition requires an active Swoole coroutine.`（`super-kernel/pool` 的 `PoolException`） |
| 执行失败的语句 | [`super-kernel/mysql`](mysql.md#错误) 的异常，原样抛出（`MysqlQueryException`） |

未标明类的消息属于 `SuperKernel\Orm\Exception\EntityMappingException`。

## 与其他包的关系

- [`super-kernel/mysql`](mysql.md) 提供配置条目、连接池、协程中每个条目的 `Database` 及其事务；实体与 SQL 和查询构造器共享它们。
- [`super-kernel/mysql-migration`](mysql-migration.md) 执行创建和修改实体数据表的数据库结构迁移。
- [`super-kernel/reflector`](reflector.md) 反射实体类，每个进程一次。
- [`super-kernel/di`](di.md) 向你的服务提供 `EntityManager`。

## 不要这样做

**不要更新由部分 SQL 读出的实体。** `query()` 的列清单如果漏掉了映射的列，得到的实体不能被更新。请先用 `find()` 或 `findBy()` 读取该实体。

**不要依赖 JSON 对象的形状。** JSON 列映射为数组，因此空对象或键为 `0`、`1`……的对象会读成列表。形状重要时，请把该列映射到 `string` 属性并自行解码。

**不要指望实体跟随它的数据行。** 每次读取都返回新的对象，修改数据行的 SQL 或查询构造器不会改变之前读出的实体。请重新读取它，因为 `update()` 和 `save()` 会写入每一列，从而恢复旧的值。

**不要因为 `OrmExceptionInterface` 而重试。** 它报告的是无法映射、读取或写入的实体，重试只会重复它。与使用 SQL 时一样，只重试 SQLSTATE 为 `40001` 的 `MysqlQueryException`。
