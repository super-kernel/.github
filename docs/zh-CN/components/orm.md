<p align="right">
  <a href="../../en/components/orm.md">English</a> | <strong>中文文档</strong>
</p>

# SuperKernel ORM

包：[`super-kernel/orm`](https://github.com/super-kernel/orm) · [Packagist](https://packagist.org/packages/super-kernel/orm) · [文档索引](../../../README.zh-CN.md)

## 用途

`super-kernel/orm` 用注解把普通的类映射到数据表，并通过 `EntityManager`、实体查询和仓储，或者在实体继承 `Model` 时通过实体本身，把它们作为实体读取和写入，它们的关联以预加载方式加载。它运行在 [`super-kernel/mysql`](mysql.md) 之上：实体使用它的配置条目和连接池，以及协程中其条目的 `Database`，因此会参与它的事务。在一个协程中，每个数据行只有一个实体对象，更新只写入发生变化的列。应用拥有事件分发器时，插入、更新和删除会分发 PSR-14 [实体事件](#实体事件)。它支持的唯一数据库是 MySQL 8.0.19 或更高版本。

用 `composer require super-kernel/orm` 安装它，这也会安装 `super-kernel/mysql`，并按 mysql 页面的[声明连接](mysql.md#声明连接)一节声明连接。`EntityManager` 是从构建元数据中找到的：安装本包后请重新运行 `skernel build`，或者用会先构建的 `skernel run` 启动。实体类不需要构建，因为映射会在首次使用该类时从类中读取。

本包不提供 MySQL 以外的数据库、延迟加载、多对多关联、随所属实体一起保存关联实体、复合键、实体之间的继承、通过实体查询更新或删除多行、推迟写入的工作单元，或实体方法中的钩子和在类上注册的观察者：每次写入都立即执行，它的事件交给 PSR-14 监听器。数据库结构迁移由 [`super-kernel/mysql-migration`](mysql-migration.md) 执行。

## 能力

### 映射实体

实体是普通的类，由 `SuperKernel\Orm\Attribute` 的注解映射：

| 注解 | 目标 | 含义 |
| --- | --- | --- |
| `#[Table('name', connection: 'item')]` | 类 | 数据表，写作 `name` 或 `schema.name`，以及持有它的数据库所属的条目；不指定 `connection` 时为默认条目。 |
| `#[Column('name', type: ColumnTypeClass::class)]` | 属性 | 映射的列；未给出名称时，列名与属性名相同；`type` 指定[列类型](#列类型)时由它转换。 |
| `#[Id(generated: true)]` | 属性 | 主键列，它同样需要 `#[Column]`；`generated: false` 声明一个不由 MySQL 生成的主键。 |
| `#[CreatedAt]` | 属性 | 不持有日期时由 `insert()` 设置的日期列；见[时间戳](#时间戳)。 |
| `#[UpdatedAt]` | 属性 | 不持有日期时由 `insert()` 设置、并由每次写入其他列的更新设置的日期列。 |
| `#[BelongsTo(Related::class, foreignKey: 'property')]`、`#[HasOne(...)]`、`#[HasMany(...)]` | 属性 | 到另一个实体的[关联](#关联)，它不写入任何列。 |

没有列类型的列属性只有一个声明类型：`int`、`float`、`string`、`bool`、对应 JSON 列的 `array`、`DateTimeImmutable` 或 `DateTimeInterface`，或者一个回退枚举，每种都可以为可空类型。生成型主键是默认值为 `null` 或没有默认值的 `int` 或 `string`。映射在首次使用该类时读取并检查，无效的映射会抛出 `SuperKernel\Orm\Exception\EntityMappingException`，不存在的类或未声明 `#[Table]` 的类也是如此。

本页的示例使用 mysql 页面中的数据表和一个 `tickets` 数据表：

```sql
CREATE TABLE customers (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(80) NOT NULL, orders INT NOT NULL DEFAULT 0, joined_at DATETIME(6) NOT NULL);
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, customer_id INT NOT NULL, amount DECIMAL(10, 2) NOT NULL);
CREATE TABLE tickets (id INT AUTO_INCREMENT PRIMARY KEY, subject VARCHAR(120) NOT NULL, contact VARCHAR(190) NOT NULL, created_at DATETIME NOT NULL, updated_at DATETIME NOT NULL);
```

两个实体映射它们，分别保存为 `src/Shop/Customer.php` 和 `src/Shop/Ticket.php`；`Ticket` 使用[列类型](#列类型)一节的列类型：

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
use SuperKernel\Orm\Attribute\Column;
use SuperKernel\Orm\Attribute\CreatedAt;
use SuperKernel\Orm\Attribute\Id;
use SuperKernel\Orm\Attribute\Table;
use SuperKernel\Orm\Attribute\UpdatedAt;

#[Table('tickets')]
final class Ticket
{
    #[Id]
    #[Column]
    public ?int $id = null;

    #[Column]
    public string $subject;

    #[Column(type: EmailAddressType::class)]
    public EmailAddress $contact;

    #[CreatedAt]
    #[Column('created_at')]
    public ?DateTimeImmutable $createdAt = null;

    #[UpdatedAt]
    #[Column('updated_at')]
    public ?DateTimeImmutable $updatedAt = null;
}
```

下面的代码片段在协程中运行，其中 `$entities` 是从容器取得的 `EntityManager`，`$database` 是通过 `MysqlFactory` 取得的、协程中默认条目的 `Database`。

### 表名和列名

实体的每条语句都由 `super-kernel/mysql` 的查询构造器写出，因此数据表是普通的 `name` 或 `schema.name`，列是由字母、数字、`_`、`$` 和非 ASCII 字符组成的普通名称。`#[Table('a.b')]` 指的是模式 `a` 中的数据表 `b`，因此实体可以通过它的条目读取同一服务器上另一个数据库的数据表。其他名称，例如 `#[Column('order count')]`，会在首次使用该类时、在任何语句执行之前抛出 `EntityMappingException`。一个对应 `shop_archive` 数据库中 `customers` 数据表、通过默认条目读取的实体，保存为 `src/Shop/ArchivedCustomer.php`：

```php
<?php

declare(strict_types=1);

namespace Src\Shop;

use SuperKernel\Orm\Attribute\Column;
use SuperKernel\Orm\Attribute\Id;
use SuperKernel\Orm\Attribute\Table;

#[Table('shop_archive.customers')]
final class ArchivedCustomer
{
    #[Id]
    #[Column]
    public ?int $id = null;

    #[Column]
    public string $name;
}
```

```php
$archived = $entities->findBy(ArchivedCustomer::class, [], ['id' => 'ASC'], 10);
```

### 列类型

内置转换不覆盖其类型的属性，可以在 `#[Column(type: ...)]` 中指定一个实现 `SuperKernel\Orm\Contract\ColumnTypeInterface` 的类。容器会创建该类的一个实例，因此它可以通过构造函数接收服务。`toProperty()` 把列的值转换为属性的值，`toDatabase()` 把属性的值转换为要写入的值，`toCriterion()` 把条件转换为要比较的值，使 MySQL 不必先转换它。每个方法都会收到一个 `SuperKernel\Orm\ColumnContext`，其中有作为 `ReflectionProperty` 的 `property`、列名 `column`，以及实体的数据库交换日期所用的时区 `timeZone`。`null` 永远不会到达列类型：为 `null` 的列读入可空属性时为 `null`，为 `null` 的属性写入 `NULL`，为 `null` 的条件用 `IS NULL` 比较。列类型抛出的异常会原样传出。一个值对象及其列类型，分别保存为 `src/Shop/EmailAddress.php` 和 `src/Shop/EmailAddressType.php`：

```php
<?php

declare(strict_types=1);

namespace Src\Shop;

use InvalidArgumentException;

final readonly class EmailAddress
{
    public function __construct(public string $value)
    {
        if (false === filter_var($value, FILTER_VALIDATE_EMAIL)) {
            throw new InvalidArgumentException(sprintf('"%s" is no email address.', $value));
        }
    }
}
```

```php
<?php

declare(strict_types=1);

namespace Src\Shop;

use SuperKernel\Orm\ColumnContext;
use SuperKernel\Orm\Contract\ColumnTypeInterface;

/** Stores an email address in lower case, and compares criteria in lower case too. */
final class EmailAddressType implements ColumnTypeInterface
{
    public function toProperty(mixed $value, ColumnContext $context): EmailAddress
    {
        return new EmailAddress($value);
    }

    public function toDatabase(mixed $value, ColumnContext $context): string
    {
        return strtolower($value->value);
    }

    public function toCriterion(mixed $value, ColumnContext $context): string
    {
        return strtolower($value instanceof EmailAddress ? $value->value : $value);
    }
}
```

这样 `Ticket::$contact` 读取和写入的是 `EmailAddress`，对它的条件可以是 `EmailAddress` 或字符串：

```php
$ticket = new Ticket();
$ticket->subject = 'Invoice missing';
$ticket->contact = new EmailAddress('Ada@Example.com');
$entities->insert($ticket);

$found = $entities->findOneBy(Ticket::class, ['contact' => 'ADA@example.com']);
var_dump($found === $ticket); // bool(true): the coroutine's entity of the row
echo $database->scalar('SELECT contact FROM tickets WHERE id = ?', [$ticket->id]), PHP_EOL; // ada@example.com
```

容器无法创建的类，或者没有实现该接口的类，会在首次使用实体时抛出 `EntityMappingException`。

### 时间戳

`#[CreatedAt]` 或 `#[UpdatedAt]` 属性同样需要 `#[Column]`，持有不带列类型的 `DateTimeImmutable` 或 `DateTimeInterface`，并且不是主键；一个类中每种最多一个，`UpdatedAt` 不能是只读的。两者都取实体所属条目时区中的当前整秒，每个 `DATETIME` 和 `TIMESTAMP` 列都能不经舍入地存储它。`insert()`，以及执行插入时的 `save()`，会设置每个为 `null` 或未初始化的时间戳。写入其他列的更新会设置 `UpdatedAt`，除非实体自己修改了它；什么都不写入的更新则保持它不变：

```php
$ticket = new Ticket();
$ticket->subject = 'Refund';
$ticket->contact = new EmailAddress('grace@example.com');
$entities->save($ticket);                      // sets createdAt and updatedAt

$ticket->subject = 'Refund for order 1042';
$entities->save($ticket);                      // writes subject and updatedAt
$entities->save($ticket);                      // nothing changed: no statement, updatedAt stays
```

### 读取和写入实体

| `EntityManager` 的方法 | 作用 |
| --- | --- |
| `find($class, $id)` | 具有该主键的实体，或者 `null`；如果协程之前读取或写入过该行，则不执行语句，直接返回协程中该行的实体。 |
| `findOrFail($class, $id)` | 具有该主键的实体，否则抛出 `EntityNotFoundException`。 |
| `findOneBy($class, $criteria, $orderBy)` | 第一个匹配的实体，或者 `null`。 |
| `findBy($class, $criteria, $orderBy, $limit, $offset)` | 所有匹配的实体。 |
| `count($class, $criteria)` | 匹配的行数。 |
| `query($class, $sql, $bindings)` | 由任意 SQL 的结果行构成的实体。 |
| `from($class)` | 该类的[实体查询](#实体查询)。 |
| `repository($class)` | 该类的[仓储](#仓储)。 |
| `load($entities, ...$relations)` | 为已经读取的同一个类的实体加载[关联](#关联)。 |
| `isLoaded($entity, $relation)` | 该关联属性是否已被设置。 |
| `insert($entity)` | 插入该行；为 `null` 或未初始化的生成型主键会获得 MySQL 的 AUTO_INCREMENT 值。 |
| `update($entity)` | 更新自实体被读取或写入以来发生变化的列；对既未被读取也未被写入的实体，更新每一列。 |
| `save($entity)` | 更新被读取或写入过且有主键的实体；否则插入生成型主键为 `null` 或未初始化的实体，对生成型主键持有值的实体则更新每一列。 |
| `delete($entity)` | 删除具有该实体主键的行，并忘记协程中该行的实体。 |
| `refresh($entity)` | 重新读取实体的数据行，覆盖除持有值的只读属性之外的每个列属性，丢弃它的修改。 |
| `detach($entity)` | 不再把该实体当作协程中其数据行的实体。 |
| `isDirty($entity)` | `update()` 是否会写入该实体，不执行语句；见[变更跟踪](#变更跟踪)。 |
| `clear($connection)` | 忘记协程中的实体：不带参数时忘记每个条目的实体，否则忘记 `Table` 指定该条目的实体。 |
| `transaction($class, $callback)` | 在该类的条目的事务中运行回调；见[事务与失败](#事务与失败)。 |
| `withoutEvents($callback)` | 运行回调，并在协程中关闭其写入的实体事件；见[实体事件](#实体事件)。 |

条件是以属性名为键的值：普通值用 `=` 匹配，`null` 用 `IS NULL` 匹配，列表用 `IN` 匹配，列表中的 `null` 也会匹配 `NULL`。每个值都必须与它的列相符，这样 MySQL 比较时不会做转换：整数列用 `int` 或其数字字符串，文本列用 `string` 或 `int`，此外还有 `bool`、`DateTimeInterface`、该属性枚举的成员或值，或者列类型能转换的值；其他值会抛出继承 PHP `InvalidArgumentException` 的 `SuperKernel\Orm\Exception\InvalidEntityArgumentException`。排序是以属性名为键的 `ASC` 或 `DESC`。JSON 列不能作为条件。

实体在创建时不调用构造函数，只设置结果行中有对应列的属性。日期按数据库的时区读取，并且只接受精确的 `DATE`、`DATETIME` 和 `TIMESTAMP` 文本。`query()` 读出时缺少部分列的实体只更新发生变化的列，并且与其数据行的对象相互独立，见[标识映射](#标识映射)。JSON 列映射为数组：对象成为关联数组，列表成为列表，因此空对象或键为从 `0` 开始的连续整数的对象会读成列表，超出 PHP 范围的整数会被拒绝。

### 标识映射

在一个协程中，每个条目为每个数据行保留一个对象。对协程读取或写入过的行调用 `find()` 不执行语句；每次读取，包括 `findBy()`、`query()` 和实体查询，都按原样返回该对象：它保留尚未保存的修改，并忽略此后 SQL 所做的修改。`refresh()` 重新读取该行，行已不存在时抛出 `EntityNotFoundException`。在 `lockForUpdate()` 或 `sharedLock()` 下的读取同样按原样返回协程中的对象，因此之前可能读取过该行的协程应在持有锁之后调用 `refresh()`。

```php
$customer = $entities->find(Customer::class, $id);
var_dump($customer === $entities->find(Customer::class, $id)); // bool(true), without a second statement

$customer->name = 'Ada L.';                                    // not saved
$database->table('customers')->where('id', $id)->increment('orders');
echo $entities->findOneBy(Customer::class, ['id' => $id])->name, PHP_EOL; // Ada L., as the object holds it

$entities->refresh($customer);                                 // the stored name and the new orders count
$entities->detach($customer);
var_dump($customer === $entities->find(Customer::class, $id)); // bool(false): a new object
```

`detach()` 忘记一个实体，`clear()` 忘记协程的每个实体，`clear('archive')` 忘记 `Table` 指定条目 `archive` 的实体，长时间运行的协程可以这样释放内存。`delete()` 忘记该行的实体，无论传入的是哪个对象。其他每个协程，包括子协程，都有自己的对象。某个事务中如果协程把该条目的数据行读取为实体、插入或更新了该条目的实体，或者刷新了其中一个，那么该事务的回滚，包括回滚到保存点，会忘记协程中该条目的每个实体；这些对象保留它们的值和主键，它们的下一次更新会再次写入读取过的每一列，因为数据行的内容已无从得知。某个事务或保存点中如果这些都没有发生，例如只执行了 SQL、读取没有返回数据行或者只执行了删除，那么它的回滚会保留这些实体：`delete()` 会立即忘记其数据行的实体。

只有持有完整数据行的实体才会成为其数据行的对象。在没有持有该行对象的协程中，`query()` 读出时缺少部分列的实体与该行相互独立，写入之后也是如此：`update()` 和 `save()` 写入发生变化的列，随后 `find()` 会把该行读入另一个对象，该对象持有数据行的值。一旦它持有每一列，它就会取代其他对象，成为其数据行的对象：在 `refresh()` 之后，或者在它的写入覆盖了它未读取的每一列之后。

```php
[$partial] = $entities->query(Customer::class, 'SELECT id, name FROM customers WHERE id = ?', [$id]);
$partial->name = 'Ada Lovelace';
$entities->save($partial);                                    // UPDATE customers SET name = ? WHERE id = ?

$customer = $entities->find(Customer::class, $id);
var_dump($customer === $partial);                             // bool(false): find() read the row into its own object
echo $customer->name, ', ', $customer->orders, PHP_EOL;       // Ada Lovelace and the row's orders count, not the default 0

$entities->refresh($partial);                                 // now it holds every column
var_dump($partial === $entities->find(Customer::class, $id)); // bool(true): the object of its row from now on
```

### 变更跟踪

被读取或写入过的实体保留一份快照，记录它读取或写入过的列。`update()` 和 `save()` 写入值与快照不同的列、自默认值以来发生变化或此后才初始化的未读取列，但从不写入主键；没有列发生变化时不执行语句。日期按条目时区写出的文本比较，列类型按 `toDatabase()` 返回的值比较。在此期间被 SQL 修改的列会保留新值，除非实体也修改了它：

```php
$customer = $entities->find(Customer::class, $id);
$database->table('customers')->where('id', $id)->increment('orders'); // another writer
$customer->name = 'Grace H.';
$entities->save($customer);    // UPDATE customers SET name = ? WHERE id = ?: orders keeps the increment
$entities->save($customer);    // nothing changed: no statement
```

快照保存的是读取到的值，而不是数据行：把值改回读取到的值不算变化，即使在此期间 SQL 修改了该行。既未被读取也未被写入的实体，例如用 `new` 创建或反序列化得到的实体，会更新每一列，然后取得快照。

`isDirty($entity)` 不执行语句，告诉你 `update()` 是否会写入该实体。以下情况下它为 `true`：实体自被读取或写入以来有列发生变化；实体既未被读取也未被写入，例如新实体，或其数据行已被 `delete()` 删除的实体；回滚撤销了它的读取或写入。其他情况下它为 `false`：

```php
$customer = $entities->find(Customer::class, $id);
var_dump($entities->isDirty($customer));                 // bool(false)
$customer->name = 'Grace Hopper';
var_dump($entities->isDirty($customer));                 // bool(true): save() would write name
$entities->save($customer);
var_dump($entities->isDirty($customer), $entities->isDirty(new Customer())); // bool(false) and bool(true)
```

### 实体查询

`from($class)` 开始一个不可变的 `SuperKernel\Orm\EntityQuery`，它使用属性名而不是列名：每个方法都返回一个新的查询。`where()` 给出两个参数时用 `=` 比较，给出三个参数时用指定的运算符比较；给 `where()` 和 `orWhere()` 传入闭包时，闭包在它收到的查询上构建的条件会作为一个带括号的分组加入，闭包返回该查询。`whereNull()`、`whereNotNull()` 及其 `or` 形式、`whereIn()` 和 `whereNotIn()`（空列表分别不匹配任何行或匹配每一行），以及包含两端边界的 `whereBetween()`，接受与 `findBy()` 相同的条件。`whereRaw()` 和 `orWhereRaw()` 加入带绑定值的 SQL，其中写的是列名而不是属性名。与 `null` 的比较会被拒绝：请使用 `whereNull()`。`orderBy()`、`orderByDesc()`、`limit()` 和 `offset()` 决定结果，`lockForUpdate()` 和 `sharedLock()` 锁定读取的行，直到事务结束。`with()` 指定随实体一起加载的[关联](#关联)。

`get()` 返回实体，`first()` 返回第一个实体或 `null`，`firstOrFail()` 返回第一个实体，否则抛出 `EntityNotFoundException`，`count()` 返回行数，`exists()` 返回是否存在匹配的行；`get()`、`count()` 和 `exists()` 会在任何语句执行之前拒绝没有限制的偏移量。`paginate($perPage, $page)` 用两条语句读取一页并统计所有行，返回带有 `items`、`total`、`perPage`、`page` 和 `lastPage()` 的 `SuperKernel\Orm\Page`，没有实体时 `lastPage()` 为 `1`；`Page` 不了解 URL 或请求。`paginate()` 自己限制查询，因此会拒绝带有 `limit()` 或 `offset()` 的查询。

```php
use SuperKernel\Mysql\Database;
use SuperKernel\Orm\EntityQuery;

$page = $entities->from(Customer::class)
    ->where('orders', '>=', 1)
    ->where(fn (EntityQuery $query) => $query->where('name', 'LIKE', 'A%')->orWhere('name', 'LIKE', 'G%'))
    ->orderByDesc('orders')
    ->orderBy('id')
    ->paginate(20, 1);

foreach ($page->items as $customer) {
    echo $customer->name, PHP_EOL;
}
echo "Page {$page->page} of {$page->lastPage()}, {$page->total} customers", PHP_EOL;

$database->transaction(function (Database $database) use ($entities, $id): void {
    $customer = $entities->from(Customer::class)->where('id', $id)->lockForUpdate()->firstOrFail();
    $entities->refresh($customer);  // the row as the lock holds it, even if the coroutine read it before
    $customer->orders++;
    $entities->save($customer);
});
```

实体查询在 `from()` 构建它时取得协程的数据库，因此请在运行它的协程中构建它。本包不提供通过实体查询更新或删除多行；请用查询构造器编写这类语句。

### 仓储

`repository($class)` 返回该类的 `SuperKernel\Orm\Repository`，它读取该类的实体：`find()`、`findOrFail()`、`findOneBy()`、`findBy()`、`count()`，以及开始一个实体查询的 `query()`。写入仍然由 `EntityManager` 完成。该类是 final 的：应用的仓储接收 `EntityManager` 并持有它需要的仓储，保存为 `src/Shop/CustomerRepository.php`：

```php
<?php

declare(strict_types=1);

namespace Src\Shop;

use SuperKernel\Attribute\Provider;
use SuperKernel\Orm\EntityManager;
use SuperKernel\Orm\Repository;

#[Provider(CustomerRepository::class)]
final readonly class CustomerRepository
{
    /** @var Repository<Customer> */
    private Repository $customers;

    public function __construct(private EntityManager $entities)
    {
        $this->customers = $entities->repository(Customer::class);
    }

    public function named(string $name): ?Customer
    {
        return $this->customers->findOneBy(['name' => $name]);
    }

    /** @return list<Customer> */
    public function regulars(int $minimumOrders): array
    {
        return $this->customers->query()->where('orders', '>=', $minimumOrders)->orderBy('name')->get();
    }

    public function save(Customer $customer): void
    {
        $this->entities->save($customer);
    }
}
```

仓储不持有数据库，因此容器在协程之间共享的服务可以保留它：每次调用都使用发起调用的协程的数据库。

### 关联

`SuperKernel\Orm\Attribute` 的 `BelongsTo`、`HasOne` 和 `HasMany` 声明实体之间的关联，关联以预加载方式加载：由实体查询的 `with()` 或 `EntityManager::load()` 请求加载，访问属性从不执行语句。本包不提供延迟加载、多对多关联、随所属实体一起保存关联实体以及复合键。

| 注解 | 属性类型 | 把实体关联到 |
| --- | --- | --- |
| `#[BelongsTo(Customer::class, foreignKey: 'customerId', ownerKey: null)]` | `?Customer` | 它的外键属性指向的那一个实体，例如订单关联到它的客户。 |
| `#[HasOne(Shipment::class, foreignKey: 'orderId', ownerKey: null)]` | `?Shipment` | 外键属性指向它的那一个实体，例如订单关联到它的发货单；有多个时取约束顺序中的第一个。 |
| `#[HasMany(OrderLine::class, foreignKey: 'orderId', ownerKey: null)]` | `array` | 外键属性指向它的实体列表，例如订单关联到它的订单行。 |

`foreignKey` 指定持有外键的属性：对 `BelongsTo` 是声明它的实体上的属性，对 `HasOne` 和 `HasMany` 是关联实体上的属性。`ownerKey` 指定外键所持有的另一侧的属性，为 `null` 时是主键。两者指定的都是列属性而不是列名，并且必须持有相同的列类型，且不能是 JSON：相同的内置类型、枚举或列类型类。关联属性不是列，既不是静态属性也不是只读属性，也不声明默认值；对一关联的类型是可空的关联类，或它所继承的类或实现的接口，`HasMany` 的类型是 `array`。在加载设置它之前它保持未初始化，因此提前读取会抛出 PHP 的 `Error`“must not be accessed before initialization”，`isLoaded($entity, 'customer')` 可以判断它是否已被设置。属性在首次使用其类时检查，键在首次使用该关联时检查，因此拼错的 `foreignKey` 会在该关联第一次 `with()`、`load()` 或 `isLoaded()` 时抛出 `EntityMappingException`。

本节的示例在 `orders` 表之外再加两张表：

```sql
CREATE TABLE order_lines (id INT AUTO_INCREMENT PRIMARY KEY, order_id INT NOT NULL, product VARCHAR(80) NOT NULL, quantity INT NOT NULL);
CREATE TABLE shipments (id INT AUTO_INCREMENT PRIMARY KEY, order_id INT NOT NULL UNIQUE, carrier VARCHAR(40) NOT NULL);
```

带有客户、订单行和发货单的订单，保存为 `src/Shop/Order.php`：

```php
<?php

declare(strict_types=1);

namespace Src\Shop;

use SuperKernel\Orm\Attribute\BelongsTo;
use SuperKernel\Orm\Attribute\Column;
use SuperKernel\Orm\Attribute\HasMany;
use SuperKernel\Orm\Attribute\HasOne;
use SuperKernel\Orm\Attribute\Id;
use SuperKernel\Orm\Attribute\Table;

#[Table('orders')]
final class Order
{
    #[Id]
    #[Column]
    public ?int $id = null;

    #[Column('customer_id')]
    public int $customerId;

    #[Column]
    public string $amount;

    #[BelongsTo(Customer::class, foreignKey: 'customerId')]
    public ?Customer $customer;

    /** @var list<OrderLine> */
    #[HasMany(OrderLine::class, foreignKey: 'orderId')]
    public array $lines;

    #[HasOne(Shipment::class, foreignKey: 'orderId')]
    public ?Shipment $shipment;
}
```

订单中的一行，保存为 `src/Shop/OrderLine.php`：

```php
<?php

declare(strict_types=1);

namespace Src\Shop;

use SuperKernel\Orm\Attribute\BelongsTo;
use SuperKernel\Orm\Attribute\Column;
use SuperKernel\Orm\Attribute\Id;
use SuperKernel\Orm\Attribute\Table;

#[Table('order_lines')]
final class OrderLine
{
    #[Id]
    #[Column]
    public ?int $id = null;

    #[Column('order_id')]
    public int $orderId;

    #[Column]
    public string $product;

    #[Column]
    public int $quantity;

    #[BelongsTo(Order::class, foreignKey: 'orderId')]
    public ?Order $order;
}
```

订单的发货单，保存为 `src/Shop/Shipment.php`：

```php
<?php

declare(strict_types=1);

namespace Src\Shop;

use SuperKernel\Orm\Attribute\Column;
use SuperKernel\Orm\Attribute\Id;
use SuperKernel\Orm\Attribute\Table;

#[Table('shipments')]
final class Shipment
{
    #[Id]
    #[Column]
    public ?int $id = null;

    #[Column('order_id')]
    public int $orderId;

    #[Column]
    public string $carrier;
}
```

`with()` 接受关联路径：`'customer'` 加载每个订单的客户，`'order.customer'` 加载每个订单行的订单以及该订单的客户。数组以路径为键给出约束 `Closure(EntityQuery): EntityQuery`；它收到关联类的查询并返回该查询。约束可以加入条件，这些条件在关联的键之下组成一个分组，因此 `orWhere()` 无法扩大关联的范围；还可以加入排序、`lockForUpdate()` 或 `sharedLock()`，以及它自己的 `with()`，但不能加入 `limit()` 或 `offset()`，因为它们会把所有实体合在一起计数。指向不存在的关联的路径会在给出时抛出 `EntityMappingException`，同一路径后给出的约束会替换先给出的约束。`get()`、`first()`、`firstOrFail()` 和 `paginate()` 会加载它们返回的实体的关联。

```php
use SuperKernel\Orm\EntityQuery;

$orders = $entities->from(Order::class)
    ->with('customer', 'shipment', [
        'lines' => fn (EntityQuery $query) => $query->where('quantity', '>=', 2)->orderBy('product'),
    ])
    ->orderBy('id')
    ->get();                         // four statements: orders, then customers, shipments, and order lines

foreach ($orders as $order) {
    echo $order->customer->name, ': ', count($order->lines), ' lines of two or more, ',
        $order->shipment?->carrier ?? 'not shipped', PHP_EOL;
}
var_dump($orders[0]->customer === $entities->find(Customer::class, $orders[0]->customerId)); // bool(true)
```

在查询自身的语句之后，每条路径中的每个关联对每 1000 个不同的键执行一条语句，在关联实体所属条目的协程数据库上执行，因此处于它的事务中；所有键都为 null 时不执行语句。约束对每个关联和每次加载执行一次，即使没有任何实体持有键。每次加载都会在每个实体上设置关联，之前加载过的也会再次设置：没有匹配的行时设为 `[]` 或 `null`，键为 null 时也是如此。关联实体经过标识映射，每个都是协程中其数据行的对象，按其持有的状态返回；即使每个关联行都已映射，语句也会执行，这样关联反映的是当前匹配的行。未初始化的键属性会被拒绝。

`load($entities, ...$relations)` 以同样的形式，为已经读取的同一个类的实体加载关联：

```php
$lines = $entities->from(OrderLine::class)->with('order.customer')->get(); // three statements
echo $lines[0]->product, ' for ', $lines[0]->order->customer->name, PHP_EOL;

$order = $entities->find(Order::class, $orderId);
var_dump($entities->isLoaded($order, 'lines'));  // bool(false): reading $order->lines raises Error
$entities->load($order, 'lines', 'shipment');    // two statements
var_dump($entities->isLoaded($order, 'lines'));  // bool(true)
```

#### 关联与写入

关联不写入任何列，任何写入都不会保存关联实体：由外键属性决定。改变外键的写入会卸载外键不再指向的已加载 `BelongsTo`，`refresh()` 也是如此，因此实体从不显示其键不指向的关联实体。不改变键的写入会在任何语句执行之前以 `InvalidEntityArgumentException` 拒绝这样的 `BelongsTo`。被写入实体的 `HasOne` 和 `HasMany` 保持原样。

```php
$order = $entities->from(Order::class)->with('customer')->where('id', $orderId)->firstOrFail();
$order->customerId = $otherCustomerId;
$entities->save($order);                           // UPDATE orders SET customer_id = ? WHERE id = ?
var_dump($entities->isLoaded($order, 'customer')); // bool(false): the customer is unloaded

$order->customer = $entities->find(Customer::class, $customerId); // not the customer that customerId names
$entities->save($order);                           // InvalidEntityArgumentException, before any statement
```

### 使用 `Model` 的 Active Record

继承抽象类 `SuperKernel\Orm\Model` 的实体可以读取和写入自身：它的静态方法读取其类的实体，它的实例方法写入、刷新或加载该实体本身。每个方法都以该类或该实体调用 `EntityManager` 中用途相同的方法，并原样传递自己的参数，因此模型与本页的 `EntityManager` 调用共享映射、协程的标识映射、变更跟踪、关联、事务和异常，上文的一切都适用于它。`Model` 不声明属性、常量或构造函数：模型与其他实体一样用 `Table`、`Column` 和 `Id` 映射，可以是 `final` 类，并用 `new` 创建。

| `Model` 的方法 | 调用 |
| --- | --- |
| 静态 `find($id)`、`findOrFail($id)`、`findOneBy($criteria, $orderBy)`、`findBy($criteria, $orderBy, $limit, $offset)`、`count($criteria)` | 以该类调用 `EntityManager` 的同名方法。 |
| 静态 `query()` | 以该类调用 `from()`：一个[实体查询](#实体查询)，而不是 SQL。 |
| 静态 `transaction($callback)` | 以该类调用 `transaction()`；见[事务与失败](#事务与失败)。 |
| `save()`、`insert()`、`update()`、`delete()`、`refresh()`、`detach()`、`isDirty()` | 以该实体调用 `EntityManager` 的同名方法。 |
| `load(...$relations)`、`isLoaded($relation)` | 以该实体调用 `load()` 或 `isLoaded()`。 |

原生 SQL、`repository()` 和 `clear()` 没有对应的 `Model` 方法：`EntityManager::query($class, $sql, $bindings)` 把任意 SQL 的数据行转换为模型，每个模型都是协程中其数据行的对象。

本节的示例增加两张表：

```sql
CREATE TABLE suppliers (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(80) NOT NULL);
CREATE TABLE products (id INT AUTO_INCREMENT PRIMARY KEY, supplier_id INT NOT NULL, name VARCHAR(80) NOT NULL, stock INT NOT NULL DEFAULT 0);
```

供应商及其产品，保存为 `src/Shop/Supplier.php`：

```php
<?php

declare(strict_types=1);

namespace Src\Shop;

use SuperKernel\Orm\Attribute\Column;
use SuperKernel\Orm\Attribute\HasMany;
use SuperKernel\Orm\Attribute\Id;
use SuperKernel\Orm\Attribute\Table;
use SuperKernel\Orm\Model;

#[Table('suppliers')]
final class Supplier extends Model
{
    #[Id]
    #[Column]
    public ?int $id = null;

    #[Column]
    public string $name;

    /** @var list<Product> */
    #[HasMany(Product::class, foreignKey: 'supplierId')]
    public array $products;
}
```

供应商的产品，保存为 `src/Shop/Product.php`：

```php
<?php

declare(strict_types=1);

namespace Src\Shop;

use SuperKernel\Orm\Attribute\BelongsTo;
use SuperKernel\Orm\Attribute\Column;
use SuperKernel\Orm\Attribute\Id;
use SuperKernel\Orm\Attribute\Table;
use SuperKernel\Orm\Model;

#[Table('products')]
final class Product extends Model
{
    #[Id]
    #[Column]
    public ?int $id = null;

    #[Column('supplier_id')]
    public int $supplierId;

    #[Column]
    public string $name;

    #[Column]
    public int $stock = 0;

    #[BelongsTo(Supplier::class, foreignKey: 'supplierId')]
    public ?Supplier $supplier;
}
```

两种方式得到的是同一批实体：

```php
$supplier = new Supplier();
$supplier->name = 'Northwind';
$supplier->save();                                       // as $entities->save($supplier)

$tea = new Product();
$tea->supplierId = $supplier->id;
$tea->name = 'Tea';
$tea->save();

var_dump(Product::find($tea->id) === $entities->find(Product::class, $tea->id)); // bool(true): one identity map
$tea->stock = 12;
var_dump($tea->isDirty());                               // bool(true)
$tea->save();                                            // UPDATE products SET stock = ? WHERE id = ?
var_dump($tea->isDirty());                               // bool(false)
echo Product::count(['supplierId' => $supplier->id]), PHP_EOL; // 1

$suppliers = Supplier::query()->with('products')->orderBy('name')->get();
echo $suppliers[0]->name, ': ', $suppliers[0]->products[0]->name, PHP_EOL; // Northwind: Tea

var_dump($tea->isLoaded('supplier'));                    // bool(false)
$tea->load('supplier');
var_dump($tea->supplier === $supplier);                  // bool(true)

[$low] = $entities->query(Product::class, 'SELECT * FROM products WHERE stock < ?', [20]); // raw SQL
var_dump($low === $tea);                                 // bool(true)
```

`Model` 不保存任何状态，无论静态与否：每次调用都从 `SuperKernel\Context\ApplicationContext` 此刻持有的容器中取得 `EntityManager`。因此，用 `ApplicationContext::setContainer()` 设置的容器（例如测试设置自己的容器）会在下一次调用时生效；它必须能提供 `EntityManager`，无法提供时，容器的异常会原样传出。由于 `setContainer()` 会为之后的每次调用替换进程的容器，请用 PHPUnit 的 `#[RunInSeparateProcess]` 和 `#[PreserveGlobalState(false)]` 让设置容器的测试在自己的 PHP 进程中运行，使它的容器不影响其他测试：

```php
use Psr\Container\ContainerExceptionInterface;
use SuperKernel\Context\ApplicationContext;
use SuperKernel\Testing\TestContainer;

$application = ApplicationContext::getContainer();
ApplicationContext::setContainer(TestContainer::create([])); // a container without the entity manager
try {
    Product::find($tea->id);
} catch (ContainerExceptionInterface $exception) {
    echo $exception::class, PHP_EOL;                     // SuperKernel\Di\Exception\ResolutionException
}

ApplicationContext::setContainer($application);          // the next call takes the application's again
var_dump(Product::find($tea->id) === $tea);              // bool(true)
```

在任何容器存在之前，调用会原样抛出 `ApplicationContext` 的异常：在 `skernel build` 尚未构建的项目中，抛出 `SuperKernel\Context\Exception\ContainerInitializationException`，它的前一个异常说明构建缺少什么；没有 `super-kernel/di` 时，抛出 `SuperKernel\Context\Exception\ContainerNotSetException`；见[错误](#错误)。请在启动之后运行的代码中，或在先设置了容器的测试中调用模型。

`Model` 的每个方法都是公共的 `final` 方法，因此由 `EntityManager` 决定每个方法做什么。`Model` 因此保留了它十六个方法的名称：声明了其中某个名称的方法（无论静态与否，例如 `save()` 或 `find()`）的模型会被 PHP 以致命错误拒绝，例如 `Cannot override final method SuperKernel\Orm\Model::save()`。请把写入前后要做的事放进它的[实体事件](#实体事件)的监听器中，或放进调用它的服务中。

### 事务与失败

实体操作使用协程中其条目的数据库，因此会参与该数据库的事务，实体与 [`super-kernel/mysql`](mysql.md) 的 SQL 或查询构造器一同提交或回滚。它们只能在协程中运行；在其他地方，它们会抛出 `super-kernel/mysql` 拒绝借出数据库时使用的 `SuperKernel\Pool\Exception\PoolException`。

[`super-kernel/mysql`](mysql.md#事务) 的 `Database::transaction()` 在事务中运行回调，并把数据库传给它。`EntityManager::transaction($class, $callback)` 在该类的条目（由它的 `Table` 指定）的事务中、在协程中该条目的数据库上运行回调，模型的 `transaction($callback)` 对其类做同样的事；两者都不向回调传递任何参数。它们的行为与 `Database::transaction()` 相同：在活动事务中设置保存点，回调返回时提交并返回回调的结果，回调抛出异常时回滚并原样传出该失败。回调提交或回滚了不是它开始的事务，或者留下未结束的事务时，会抛出 `super-kernel/mysql` 的 `LogicException`。不是有效实体的类会在任何事务开始之前抛出 `EntityMappingException`。

```php
$orders = $entities->transaction(Customer::class, function () use ($entities, $id): int { // receives nothing
    $customer = $entities->findOrFail(Customer::class, $id);
    $customer->orders++;
    $entities->save($customer);

    return $customer->orders;
});
echo $orders, PHP_EOL;                                   // 1

try {
    Product::transaction(function () use ($tea): void {
        $tea->stock = 0;
        $tea->save();

        throw new RuntimeException('Out of tea');
    });
} catch (RuntimeException) {
}
echo $database->scalar('SELECT stock FROM products WHERE id = ?', [$tea->id]), PHP_EOL; // 12: rolled back
var_dump($tea->isDirty());                               // bool(true): the rollback undid its write
```

执行失败的语句会原样抛出 `super-kernel/mysql` 的 `SuperKernel\Mysql\Exception\MysqlQueryException`，带有它的 `sqlState` 和 `driverCode`，因此针对死锁的重试捕获的类型与使用 SQL 时相同。本包自己抛出的每个异常都实现 `SuperKernel\Orm\Exception\OrmExceptionInterface`：`EntityMappingException` 报告无法映射、读取或写入的实体，`EntityNotFoundException` 报告 `findOrFail()`、`firstOrFail()` 或 `refresh()` 没有找到的行，`InvalidEntityArgumentException` 报告被拒绝的参数，继承 PHP `LogicException` 的 `InvalidEntityQueryException` 报告无法写出的实体查询，继承 PHP `RuntimeException` 的 `OperationVetoedException` 报告被监听器[否决](#否决写入)的写入。[错误](#错误)一节列出了原样传出的异常。

### 实体事件

当创建 `EntityManager` 的容器提供 PSR-14 的 `Psr\EventDispatcher\EventDispatcherInterface` 时（[`super-kernel/event-dispatcher`](event-dispatcher.md) 即提供它），每次 `insert()`、`update()`、`delete()` 和 `save()` 都会分发 `SuperKernel\Orm\Event` 的事件，`EntityManager` 调用与 `Model` 调用都是如此。没有分发器时，它们不分发任何事件。请安装分发器；从 `super-kernel/skeleton` 创建的应用已经依赖它：

```bash
composer require super-kernel/event-dispatcher
```

容器只在创建 `EntityManager` 时决定一次它的写入是否分发事件，因此安装或移除分发器之后，与添加、移除或修改监听器之后一样，请重新运行 `skernel build`。

| 事件 | 分发时机 | 监听器可以 |
| --- | --- | --- |
| `EntityInserting` | `insert()` 的第一步，在它检查实体或设置时间戳之前 | 设置属性，插入随后检查并写入它们，或否决插入 |
| `EntityUpdating` | `update()` 找到待写入的列之后、设置 `UpdatedAt` 之前 | 修改更多属性，更新随后也写入它们，或否决更新 |
| `EntityDeleting` | 删除语句之前 | 否决删除 |
| `EntityInserted` | 插入的行提交之后；实体已持有其主键 | 响应已保存的行 |
| `EntityUpdated` | 更新的行提交之后 | 响应已保存的行 |
| `EntityDeleted` | 删除提交之后，没有行具有该主键时也是如此；实体保留它的值和主键 | 响应已删除的行 |

每个事件都持有 `entity`，即传给该操作的同一个对象。`EntityUpdating` 和 `EntityUpdated` 还持有 `changedProperties`，它是按实体声明顺序排列的属性名列表，从不包含主键：`EntityUpdating` 列出更新在其监听器运行之前找到待写入列的属性，不包含更新自己设置的 `UpdatedAt`；`EntityUpdated` 列出它写入了列的属性，更新设置了 `UpdatedAt` 时也包括它。没有事件持有该行之前的值。对没有主键的实体进行更新或删除，会在任何事件之前抛出 `EntityMappingException`；找不到待写入内容的更新不执行语句，也不分发事件。

这六个事件继承抽象类 `SuperKernel\Orm\Event\EntityEvent`，三个语句前事件继承抽象类 `SuperKernel\Orm\Event\VetoableEntityEvent`，它实现 PSR-14 的 `StoppableEventInterface`。分发器会把某个类的监听器匹配到它的子类，因此 `EntityEvent` 的监听器会收到全部六个事件，正如审计日志所需；`VetoableEntityEvent` 的监听器会收到每次写入之前的三个事件，正如守卫所需。它们的构造函数是公共的，因此测试可以创建事件并把它传给监听器的 `process()`。

监听器是用 `#[Listener]` 声明并实现 `SuperKernel\Contract\ListenerInterface` 的类，如 [`super-kernel/event-dispatcher`](event-dispatcher.md#声明监听器) 所述。它会收到每个实体类的所列事件，因此要检查实体的类。一个监听三个事件的监听器，保存为 `src/Shop/CustomerAudit.php`：

```php
<?php

declare(strict_types=1);

namespace Src\Shop;

use SuperKernel\Attribute\Listener;
use SuperKernel\Contract\ListenerInterface;
use SuperKernel\Orm\Event\EntityDeleting;
use SuperKernel\Orm\Event\EntityInserted;
use SuperKernel\Orm\Event\EntityUpdating;

#[Listener]
final readonly class CustomerAudit implements ListenerInterface
{
    public function listen(): array
    {
        return [
            EntityInserted::class,
            EntityUpdating::class,
            EntityDeleting::class,
        ];
    }

    /**
     * @psalm-param EntityInserted|EntityUpdating|EntityDeleting $event
     */
    public function process(object $event): void
    {
        $customer = $event->entity;

        if (!$customer instanceof Customer) {
            return;
        }

        if ($event instanceof EntityInserted) {
            echo "Inserted {$customer->name}", PHP_EOL;
        } elseif ($event instanceof EntityUpdating) {
            echo 'Updating ', implode(', ', $event->changedProperties), " of {$customer->name}", PHP_EOL;
        } elseif ($customer->orders > 0) {
            $event->veto('Customers with orders are kept.');
        }
    }
}
```

`listen()` 列出这些事件，`process()` 的 `@psalm-param` 写出它们的联合类型，这由分发器保证。一个在[映射实体](#映射实体)的 `customers` 表中插入、更新并删除客户的脚本，保存为 `bin/customer-events.php`：

```php
<?php

declare(strict_types=1);

use Src\Shop\Customer;
use SuperKernel\Context\ApplicationContext;
use SuperKernel\Mysql\Pool\MysqlPool;
use SuperKernel\Orm\EntityManager;
use SuperKernel\Orm\Exception\OperationVetoedException;

use function Swoole\Coroutine\run;

require dirname(__DIR__) . '/vendor/autoload.php';

run(static function (): void {
    $container = ApplicationContext::getContainer();
    $entities = $container->get(EntityManager::class);

    $customer = new Customer();
    $customer->name = 'Ada';
    $customer->joinedAt = new DateTimeImmutable();
    $entities->insert($customer);

    $customer->name = 'Ada Lovelace';
    $customer->orders = 1;
    $entities->update($customer);

    try {
        $entities->delete($customer);
    } catch (OperationVetoedException $exception) {
        echo $exception->getMessage(), PHP_EOL;
        echo $exception->event::class, PHP_EOL;
    }

    $container->get(MysqlPool::class)->close();
});
```

构建项目并运行脚本：

```bash
skernel build
skernel php bin/customer-events.php
```

它会打印：

```text
Inserted Ada
Updating name, orders of Ada Lovelace
The delete of Src\Shop\Customer was vetoed: Customers with orders are kept.
SuperKernel\Orm\Event\EntityDeleting
```

在事务之外，`EntityInserted` 紧随插入立即分发，因此 `Inserted Ada` 在 `insert()` 返回之前就已打印。

#### 否决写入

在 `EntityInserting`、`EntityUpdating` 或 `EntityDeleting` 上调用 `$event->veto($reason)` 会拒绝该操作：事件停止传播，之后的监听器不会再收到它，操作在任何语句之前抛出 `SuperKernel\Orm\Exception\OperationVetoedException`，因此该行保持原样。消息写出操作、类和理由，例如 `The delete of Src\Shop\Customer was vetoed: Customers with orders are kept.`，另外两个事件分别写作 `insert` 或 `update`。`$exception->event` 是被否决的事件，带有它的 `entity` 和 `vetoReason()`；之后的否决保留第一个理由。该异常继承 PHP 的 `RuntimeException` 并实现 `OrmExceptionInterface`。实体保留它的值：被否决的插入让生成的主键保持原样，被否决的更新留下它未写入的变更，因此实体仍是脏的。操作在分发之后自己检查理由，因此即使分发器忽略已停止的事件，写入也会被拒绝。这三个事件的监听器抛出的其他异常会原样传出，且不执行任何语句。

#### 事件何时分发

语句按其 `...ing` 事件的监听器留下的样子写入实体。`EntityInserting` 在插入检查实体或设置 `CreatedAt` 和 `UpdatedAt` 之前分发，因此监听器可以设置尚未初始化的属性。`EntityUpdating` 之后，更新会再次查找变化的列，因此同一条语句会写入监听器修改的属性，之后才设置 `UpdatedAt`；监听器把每个变更都改回原值时，不执行语句，也不会随后分发 `EntityUpdated`。

`EntityInserted`、`EntityUpdated` 和 `EntityDeleted` 在写入提交之后分发：在实体所属条目事务的最外层提交之后，事务之外则在语句之后立即分发。回滚之后（包括回滚到保存点）从不分发它们：在被回滚的保存点中进行的写入不分发任何事件，即使外层事务提交也是如此。

```php
$entities->transaction(Customer::class, function () use ($entities): void {
    $grace = new Customer();
    $grace->name = 'Grace';
    $grace->joinedAt = new DateTimeImmutable();
    $entities->insert($grace);
    echo 'Grace is inserted, not committed', PHP_EOL;
});                                                      // the commit prints "Inserted Grace"

try {
    $entities->transaction(Customer::class, function () use ($entities): void {
        $alan = new Customer();
        $alan->name = 'Alan';
        $alan->joinedAt = new DateTimeImmutable();
        $entities->insert($alan);

        throw new RuntimeException('Not now');
    });
} catch (RuntimeException) {
}                                                        // prints nothing: no EntityInserted after a rollback
```

这三个事件的监听器在写入提交之后运行，因此它的失败无法撤销写入。失败会作为 `committed` 为 true 的 `SuperKernel\Mysql\Exception\TransactionCallbackException` 抛出，它的前一个异常就是监听器抛出的异常，与 [`super-kernel/mysql`](mysql.md#事务) 对每个 `afterCommit` 回调的描述相同：在事务之外由写入本身抛出，在事务之中由提交抛出，例如执行提交的 `transaction()` 调用。它不是 `MysqlQueryException`，因此针对死锁的重试绝不会再次执行已提交的写入。围绕一个新 `$customer` 的插入：

```php
use SuperKernel\Mysql\Exception\TransactionCallbackException;

try {
    $entities->insert($customer);
} catch (TransactionCallbackException $exception) {
    var_dump($exception->committed);                     // bool(true): the row stands, so do not insert it again
    echo $exception->getPrevious()->getMessage(), PHP_EOL; // what the failing listener threw
}
```

`save()` 没有自己的事件：它分发它所执行的插入或更新的事件。`Model` 调用分发它所调用的 `EntityManager` 方法的事件。

#### 关闭事件

`withoutEvents($callback)` 运行回调，并在协程中关闭这个 `EntityManager` 的事件，然后返回回调的结果。回调执行的写入不分发任何事件，无论是在语句之前还是在提交之后，即使它们的事务在回调返回之后才提交也是如此，正如批量导入所需：

```php
$entities->withoutEvents(function () use ($entities): void {
    $imported = new Customer();
    $imported->name = 'Imported';
    $imported->joinedAt = new DateTimeImmutable();
    $entities->insert($imported);                        // prints nothing, now or at a later commit
});
```

写入是否分发事件在它执行时决定：在回调之前执行、其事务在回调之中提交的写入仍会分发它的事件。调用可以嵌套，事件一直保持关闭，直到最外层调用返回或抛出异常。回调启动的协程有它自己的上下文，因此它的写入会分发它们的事件。`Model` 没有 `withoutEvents()`；请在 `EntityManager` 上调用它。

### 回滚测试

[`super-kernel/mysql`](mysql.md#回滚测试) 的 `RollbackScope` 会撤销测试中 `EntityManager` 调用写入的内容，因为这些调用运行在协程中其条目的数据库上：请在测试的协程中，在实体所属条目的数据库上开启作用域，例如对条目 `archive` 使用 `MysqlFactory` 的 `$mysql->get('archive')`。实体在作用域中的行为与生产环境中相同。`EntityInserted`、`EntityUpdated` 和 `EntityDeleted` 在代码的事务之外于写入之后立即分发，在事务之中于其最外层事务提交之后分发，代码的事务回滚之后则从不分发。如果作用域把该条目的数据行读取为实体、插入或更新了一个实体，或者刷新了一个实体，它的回滚会像[标识映射](#标识映射)中事务的回滚一样，忘记协程中该条目的每个实体，因此之后的读取会重新按数据行现在的内容找到它，或者找不到；这些对象保留它们的值和主键。下面围绕一个新客户，其中 `$database` 是协程中默认条目的数据库：

```php
use SuperKernel\Mysql\Testing\RollbackScope;

$ada = new Customer();
$ada->name = 'Ada';
$ada->joinedAt = new DateTimeImmutable();

RollbackScope::run($database, function () use ($entities, $ada): void {
    $entities->insert($ada);                             // prints "Inserted Ada" at once, as outside a transaction

    $entities->transaction(Customer::class, function () use ($entities): void {
        $alan = new Customer();
        $alan->name = 'Alan';
        $alan->joinedAt = new DateTimeImmutable();
        $entities->insert($alan);
        echo 'Alan is inserted, not committed', PHP_EOL;
    });                                                  // the commit prints "Inserted Alan"
});                                                      // the scope's rollback undoes both inserts

var_dump($entities->find(Customer::class, $ada->id));   // NULL: the row is gone, and so is its object
```

### 示例

一个使用 `Customer` 的服务，保存为 `src/Shop/CustomerDirectory.php`：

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
            $this->entities->refresh($customer);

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

`registerWithOrder()` 在同一个事务中保存实体，并通过查询构造器写入订单，因此插入失败时客户也会被撤销。查询构造器递增的是数据行中的 `orders`，而不是 `Customer` 对象中的，之后的 `find()` 会按原样返回该对象；`refresh()` 把计数读入其中。`rename()` 只写入 `name` 列。

区分两类失败：

```php
use SuperKernel\Mysql\Exception\MysqlQueryException;
use SuperKernel\Orm\Exception\OrmExceptionInterface;

try {
    $directory->rename($id, $name);
} catch (OrmExceptionInterface $exception) {
    // An entity that cannot be mapped, read, or written, or a refused argument: a defect in the entity or in the code that uses it.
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
| 不是普通名称的数据表或列 | `… maps the table "…", which is no plain name: use letters, digits, _, and $, with the schema before a dot if needed.` 或 `…::$… maps the column "…", which is no plain name: use letters, digits, _, and $.` |
| 没有主键、两个主键，或没有列的主键 | `… marks no column as its id.`、`… marks more than one id.` 或 `…::$… marks an id without a column.` |
| 其他类型的生成型主键，或默认值不为 `null` 的生成型主键 | `…::$… is a generated id, which must be an int or a string.` 或 `…::$… is a generated id, which must default to null or have no default.` |
| 没有列、重复、类型不符的时间戳，或只读的 `UpdatedAt` | `…::$… marks a timestamp without a column.`、`… marks more than one SuperKernel\Orm\Attribute\CreatedAt.`（或 `UpdatedAt`）、`…::$… is a timestamp, which must be a DateTimeImmutable or DateTimeInterface column and no id.` 或 `…::$… is an UpdatedAt, which every update sets, so it cannot be readonly.` |
| 不是 `ColumnTypeInterface` 或容器无法创建的列类型 | `…::$… names the column type …, which does not implement SuperKernel\Orm\Contract\ColumnTypeInterface.` 或 `…::$… names the column type …, which the container cannot create: …` |
| 映射了两次的列 | `… maps the column … twice.` |
| 静态、无类型、联合类型或不受支持类型的属性 | `…::$… is static and cannot be a column.`、`…::$… needs one declared type to be a column.` 或 `…::$… has the type …, which a column cannot hold; use int, float, string, bool, array, DateTimeImmutable, or a backed enum.` |
| 同时是列、声明了两个关联或是静态属性的关联属性 | `…::$… is a relation and cannot also be a column.`、`…::$… declares more than one relation.` 或 `…::$… is static and cannot be a relation.` |
| 只读或带默认值的关联属性 | `…::$… is a relation, which every load that asks for it sets, so it cannot be readonly.` 或 `…::$… is a relation, which stays uninitialized until it is loaded, so it declares no default.` |
| 类型不是 `array` 的 `HasMany`，或其他类型的对一关联 | `…::$… is a HasMany relation, which must be typed array.` 或 `…::$… relates to one …, so it must be typed ?…, or nullable with a class or interface of it.` |
| 目标或外键为空，或所给主属性键为空的关联注解 | `… declares a mapping attribute with an invalid argument: A relation must name its target class and its foreign key, and a given owner key must not be empty.` |
| 指向不存在的关联的关联路径，或传给 `isLoaded()` 的这类关联 | `… maps no relation to a property named ….` |
| 不是有效实体的关联类 | `…::$… relates to …, which is no valid entity: …` |
| 指向不存在的列的外键或主属性键，或列类型不同的键 | `…::$… names the foreign key …, which … maps to no column.`、`…::$… names the owner key …, which … maps to no column.` 或 `…::$… joins …::$… to …::$…, which must hold the same column type, and not JSON.` |
| 加载关联时未初始化的键属性，或被列类型转换为无法比较的值的键 | `…::$… must be initialized to load …::$….` 或 `The key of …::$… holds a value that cannot be compared.` |
| 指向不存在的列的条件或排序 | `… maps no column to a property named ….` |
| 作为条件的 JSON 列 | `The JSON column … cannot be a criterion; select it with SQL instead.` |
| 属性无法接受的行值 | `The value of column … cannot be assigned to …::$….` |
| 写入数据行时未初始化的属性 | `…::$… must be initialized before its row is written.` |
| JSON 无法编码的数组 | `The value of …::$… cannot be encoded as JSON for column ….` |
| 更新、删除或刷新没有主键的实体 | `The … to update has no id.`、`The … to delete has no id.` 或 `The … to refresh has no id.` |
| 对主键不由 MySQL 生成的新实体调用 `save()` | `… has an id that MySQL does not generate; use insert() or update() for it.` |
| 插入时持有 `null` 的只读生成型主键 | `…::$… is a readonly generated id that already holds null; leave it uninitialized until insert().` |
| 没有 AUTO_INCREMENT 的生成型主键，在该行插入之后 | `MySQL generated no AUTO_INCREMENT value for the … row; an id without AUTO_INCREMENT needs #[Id(generated: false)] and a value before insert().` |
| `findOrFail()`、`firstOrFail()` 或 `refresh()` 没有找到行 | `No … has the id ….`、`No … matches the query.` 或 `The … to refresh no longer has its row.`（`EntityNotFoundException`） |
| 与列不相符的条件 | 例如 `The criterion for …::$id must be an int or its digits; string was given.`（`InvalidEntityArgumentException`） |
| 不是列表的 IN 条件 | `The IN criterion for … must be a list.`（`InvalidEntityArgumentException`） |
| `findBy()` 中其他排序方向、负数限制，或没有限制的偏移量 | `An order direction must be ASC or DESC.`、`A limit must not be negative.` 或 `An offset needs a limit and must not be negative.`（`InvalidEntityArgumentException`） |
| 实体查询中与 `null` 的比较，或 IN 列表中的 `null` | `A MySQL comparison with null matches no row; use whereNull() or whereNotNull() instead.` 或 `A MySQL IN condition never matches null; add whereNull() or orWhereNull() for it.`（`InvalidEntityArgumentException`） |
| 实体查询中其他运算符、为 `null` 的边界，或不是列表的绑定值 | `A MySQL comparison operator must be one of =, <>, !=, <, <=, >, >=, <=>, LIKE, and NOT LIKE; … was given.`、`The bounds of a MySQL BETWEEN condition must not be null.` 或 `The bindings of a MySQL expression must be a list for its ? placeholders.`（`InvalidEntityArgumentException`） |
| 不返回查询或不加入条件的条件闭包 | `A condition callback must return the query that it built.` 或 `A group of MySQL conditions must add at least one condition.`（`InvalidEntityArgumentException`） |
| 实体查询中其他排序方向、负数限制或偏移量，或小于 1 的页 | `A MySQL order direction must be ASC or DESC.`、`A MySQL query limit must not be negative.`、`A MySQL query offset must not be negative.` 或 `A page size and a page number must be at least 1.`（`InvalidEntityArgumentException`） |
| 总数为负，或页大小、页码小于 1 的 `Page` | `A page needs a total of at least 0, and a page size and number of at least 1.`（`InvalidEntityArgumentException`） |
| `get()`、`count()` 或 `exists()` 中没有限制的偏移量，或在 `limit()`、`offset()` 之后调用 `paginate()` | `A MySQL query offset needs a limit.` 或 `paginate() limits the query itself; leave out limit() and offset().`（`InvalidEntityQueryException`） |
| 以其他形式给出的关联，或传给 `load()` 的两个类的实体 | `with() and load() take relation paths, or arrays that key a constraint Closure by its path.` 或 `load() takes entities of one class; … and … were given.`（`InvalidEntityArgumentException`） |
| 不返回查询或返回其他类的查询的关联约束 | `A relation constraint must return the query that it built.` 或 `The constraint of …::$… must return a query of ….`（`InvalidEntityArgumentException`） |
| 带 limit 或 offset 的关联约束 | `A relation constraint cannot limit or offset the related entities, which would count across every owner.`（`InvalidEntityQueryException`） |
| 写入不改变外键，而已加载的 `BelongsTo` 持有该键不指向的实体或 null | `…::$… holds a related entity, or null, that …::$… does not name; a relation writes no column, so set the foreign key to change it.`（`InvalidEntityArgumentException`） |
| 在加载之前读取的关联 | `Typed property …::$… must not be accessed before initialization`（PHP 的 `Error`） |
| 在任何容器存在之前调用模型 | `Unable to initialize the application container through SuperKernel\Di\Provider\ContainerProvider.`（`super-kernel/context` 的 `ContainerInitializationException`）或 `The application context has no container. Call ApplicationContext::setContainer() or install super-kernel/di.`（`ContainerNotSetException`） |
| `transaction()` 的回调提交或回滚了不是它开始的事务，或者留下未结束的事务 | `A transaction() callback must commit or roll back the transactions it begins, and no other.`（`super-kernel/mysql` 的 `LogicException`） |
| 监听器否决插入、更新或删除 | `The insert of … was vetoed: …`、`The update of … was vetoed: …` 或 `The delete of … was vetoed: …`（`OperationVetoedException`） |
| `EntityInserted`、`EntityUpdated` 或 `EntityDeleted` 的监听器失败 | `The MySQL transaction committed, but 1 afterCommit callback failed; the first failed with: …`（`super-kernel/mysql` 的 `TransactionCallbackException`，`committed` 为 true） |
| 在协程之外执行实体操作 | `MySQL connection acquisition requires an active Swoole coroutine.`（`super-kernel/pool` 的 `PoolException`） |
| 在构建实体查询的协程之外的协程中，或在该协程结束之后运行它 | `The MySQL database belongs to another coroutine; get one in this coroutine from MysqlFactory.` 或 `The MySQL session has already finished.`（`super-kernel/mysql` 的 `LogicException`） |
| 执行失败的语句 | [`super-kernel/mysql`](mysql.md#错误) 的异常，原样抛出（`MysqlQueryException`） |

未标明类的消息属于 `SuperKernel\Orm\Exception\EntityMappingException`。本包自己抛出的每个异常都实现 `OrmExceptionInterface`；实体查询会在任何语句执行之前报告被拒绝的参数或无法写出的查询，并在查询构造器先拒绝时把构造器的异常保留为前一个异常。数据库自己的拒绝会原样传出，与其他每个实体操作一样：协程之外的 `PoolException`，在另一个协程中或在其协程结束之后使用数据库时的 `LogicException`，`super-kernel/mysql` 对它无法发送的 `whereRaw()` 绑定值抛出的 `InvalidArgumentException`，以及语句执行失败时的 `MysqlQueryException`。列类型、条件闭包、关联约束或语句前事件的监听器抛出的异常也会原样传出，加载关联的语句与其他语句一样原样抛出 `MysqlQueryException`。

## 与其他包的关系

- [`super-kernel/mysql`](mysql.md) 提供配置条目、连接池、协程中每个条目的 `Database` 及其事务，以及写出每条语句的查询构造器；实体与 SQL 和查询构造器共享它们。
- [`super-kernel/mysql-migration`](mysql-migration.md) 执行创建和修改实体数据表的数据库结构迁移。
- [`super-kernel/context`](context.md) 保存每个协程的标识映射，它的 `ApplicationContext` 持有容器，每次 `Model` 调用都从中取得 `EntityManager`。
- [`super-kernel/reflector`](reflector.md) 反射实体类，每个进程一次。
- [`super-kernel/di`](di.md) 向你的服务提供 `EntityManager`，并创建列类型。
- [`super-kernel/event-dispatcher`](event-dispatcher.md) 把实体事件分发给用 `#[Listener]` 声明的监听器；容器提供的任何 PSR-14 分发器都可以。

## 不要这样做

**不要指望读取能看到 SQL 所做的修改。** 在一个协程中，每次读取都按原样返回它已持有的实体，因此修改数据行的 SQL 或查询构造器不会改变该对象。在这样的修改之后请 `refresh()` 它。

**不要让长时间运行的协程永远持有它的实体。** 协程会持有它读取或写入的每个实体，直到协程结束。运行循环或处理大量任务的协程，在不再需要这些实体时应调用 `clear()`，或者对单个实体调用 `detach()`。

**不要依靠把值改回读取到的值来恢复被 SQL 修改的数据行。** 快照保存的是读取到的值，因此再次设置它不算变化，什么也不会写入。请先 `refresh()` 该实体，或者用 SQL 写入该列。

**不要依赖 JSON 对象的形状。** JSON 列映射为数组，因此空对象或键为 `0`、`1`……的对象会读成列表。形状重要时，请把该列映射到 `string` 属性并自行解码。

**不要读取没有加载的关联。** 未加载的关联属性处于未初始化状态，读取它会抛出 PHP 的 `Error`。请用 `with()` 或 `load()` 请求加载它，无法确定时用 `isLoaded()` 检查。

**不要通过给关联赋值来修改数据行。** 关联不写入任何列，不改变外键的写入会拒绝该键不指向的 `BelongsTo`。请改为设置外键属性。

**不要限制关联约束的行数。** limit 或 offset 会把每个实体的关联行合在一起计数，因此会被拒绝。只需要某个实体的少数关联实体时，请用该关联类的实体查询读取它们。

**不要指望保存一个实体会保存它的关联实体。** 写入从不级联：请自行保存每个关联实体，并让它带上关联它的外键。

**不要声明 `Model` 保留的方法。** 它的方法是 final 方法，因此声明了 `save()`、`find()` 或其他同名方法（无论静态与否）的模型会被 PHP 以致命错误拒绝。请给你自己的方法取其他名称，或者把逻辑放进它的实体事件的监听器或服务中。

**不要把 SQL 传给 `Model::query()`。** 模型的 `query()` 不接受参数，它开始其类的实体查询，而 `EntityManager::query($class, $sql, $bindings)` 执行 SQL。原生 SQL 请使用 `EntityManager`。

**不要让测试的容器比测试活得更久。** `ApplicationContext::setContainer()` 会替换进程的容器，之后的每次模型调用都从它取得 `EntityManager`。请用 `#[RunInSeparateProcess]` 和 `#[PreserveGlobalState(false)]` 让设置容器的测试在自己的 PHP 进程中运行。

**不要指望在事务之中收到 `...ed` 事件。** `EntityInserted`、`EntityUpdated` 和 `EntityDeleted` 会等待最外层提交，因此事务的其余部分先于它们运行，回滚则会丢弃它们。必须在事务之中发生的事，请放在执行写入的代码中，或放在语句前事件的监听器中。

**不要在 `EntityUpdating` 的监听器中再次写入同一个实体。** 分发该事件的更新会按监听器留下的样子写入实体，而对该实体嵌套调用 `update()` 或 `save()` 会在第一条语句执行之前再次把 `EntityUpdating` 分发给同一个监听器。请改为修改实体的属性。

**不要指望 `withoutEvents()` 覆盖在其中启动的协程。** 子协程有它自己的上下文，因此它的写入会分发它们的事件。请在子协程中也调用 `withoutEvents()`。

**不要在提交后的监听器可能失败的写入周围只捕获 `MysqlQueryException`。** `EntityInserted`、`EntityUpdated` 或 `EntityDeleted` 的监听器失败时，会在写入提交之后以 `TransactionCallbackException` 的形式到达，并越过这样的捕获。请同时捕获它，并在它的 `committed` 为 true 时不要再次写入。

**不要因为 `OrmExceptionInterface` 而重试。** 它报告的是无法映射、读取或写入的实体，或者本包拒绝的参数或查询，重试只会重复它。与使用 SQL 时一样，只重试 SQLSTATE 为 `40001` 的 `MysqlQueryException`。
