<p align="right">
  <strong>English</strong> | <a href="../../zh-CN/components/orm.md">中文文档</a>
</p>

# SuperKernel ORM

Package: [`super-kernel/orm`](https://github.com/super-kernel/orm) · [Packagist](https://packagist.org/packages/super-kernel/orm) · [Documentation index](../../../README.md)

## Purpose

`super-kernel/orm` maps plain classes to database tables with attributes and reads and writes them as entities through `EntityManager`, entity queries, and repositories, or through the entities themselves when they extend `Model`, with their relations loaded eagerly. It runs on [`super-kernel/mysql`](mysql.md): entities use its configuration items and pools, and the coroutine's `Database` of their item, so they take part in its transactions. Within a coroutine each row has one entity object, and an update writes only the columns that changed. Inserts, updates, and deletes dispatch PSR-14 [entity events](#entity-events) when the application has an event dispatcher. MySQL 8.0.19 or later is the only database it supports.

Install it with `composer require super-kernel/orm`, which installs `super-kernel/mysql` as well, and declare the connections as the mysql page shows in [Declare connections](mysql.md#declare-connections). `EntityManager` is found in the build metadata: run `skernel build` again after installing the package, or start with `skernel run`, which builds first. Entity classes need no build, since a mapping is read from its class when the class is first used.

Databases other than MySQL, lazy loading, many-to-many relations, saving related entities with their owner, composite keys, inheritance between entities, updates or deletes of many rows through an entity query, a unit of work that defers writes, and hooks in entity methods or observers registered on a class are not provided: each write runs at once, and its events reach PSR-14 listeners. [`super-kernel/mysql-migration`](mysql-migration.md) applies schema migrations.

## Capabilities

### Map entities

Entities are plain classes that the attributes of `SuperKernel\Orm\Attribute` map:

| Attribute | Target | Meaning |
| --- | --- | --- |
| `#[Table('name', connection: 'item')]` | Class | The table, as `name` or `schema.name`, and the item whose database holds it; without `connection`, the default item. |
| `#[Column('name', type: ColumnTypeClass::class)]` | Property | A mapped column, named after the property unless a name is given, and converted by a [column type](#column-types) when `type` names one. |
| `#[Id(generated: true)]` | Property | The id column, which also needs `#[Column]`; `generated: false` declares an id that MySQL does not generate. |
| `#[CreatedAt]` | Property | The date column that `insert()` sets when it holds no date; see [Timestamps](#timestamps). |
| `#[UpdatedAt]` | Property | The date column that `insert()` sets when it holds no date, and every update that writes another column. |
| `#[BelongsTo(Related::class, foreignKey: 'property')]`, `#[HasOne(...)]`, `#[HasMany(...)]` | Property | A [relation](#relations) to another entity, which writes no column. |

A column property without a column type has one declared type: `int`, `float`, `string`, `bool`, `array` for a JSON column, `DateTimeImmutable` or `DateTimeInterface`, or a backed enum, each optionally nullable. A generated id is an `int` or a `string` that defaults to `null` or has no default. The mapping is read and checked when the class is first used, and an invalid one raises `SuperKernel\Orm\Exception\EntityMappingException`, as does a class that does not exist or declares no `#[Table]`.

The examples on this page use the tables of the mysql page and a `tickets` table:

```sql
CREATE TABLE customers (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(80) NOT NULL, orders INT NOT NULL DEFAULT 0, joined_at DATETIME(6) NOT NULL);
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, customer_id INT NOT NULL, amount DECIMAL(10, 2) NOT NULL);
CREATE TABLE tickets (id INT AUTO_INCREMENT PRIMARY KEY, subject VARCHAR(120) NOT NULL, contact VARCHAR(190) NOT NULL, created_at DATETIME NOT NULL, updated_at DATETIME NOT NULL);
```

Two entities map them, saved as `src/Shop/Customer.php` and `src/Shop/Ticket.php`; `Ticket` uses the column type of [Column types](#column-types):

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

The fragments below run inside a coroutine, with `$entities` the `EntityManager` from the container and `$database` the coroutine's `Database` of the default item from `MysqlFactory`.

### Table and column names

Every statement of an entity is written by the query builder of `super-kernel/mysql`, so a table is a plain `name` or `schema.name`, and a column a plain name of letters, digits, `_`, `$`, and non-ASCII characters. `#[Table('a.b')]` names the table `b` of the schema `a`, so an entity may read a table of another database on the same server through its item. Any other name, such as `#[Column('order count')]`, raises `EntityMappingException` when the class is first used, before any statement runs. An entity of the `customers` table of the `shop_archive` database, read through the default item, saved as `src/Shop/ArchivedCustomer.php`:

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

### Column types

A property of a type that the built-in conversions do not cover names a class implementing `SuperKernel\Orm\Contract\ColumnTypeInterface` in `#[Column(type: ...)]`. The container creates one instance of the class, so it may take services through its constructor. `toProperty()` converts the column's value into the property's, `toDatabase()` the property's value into the one to write, and `toCriterion()` a criterion into the value to compare, so that MySQL never converts it first. Each receives a `SuperKernel\Orm\ColumnContext` with the `property` as a `ReflectionProperty`, the `column` name, and the `timeZone` in which the entity's database exchanges dates. Null never reaches the type: a null column reads as null into a nullable property, a null property writes `NULL`, and a null criterion compares with `IS NULL`. Exceptions that the type throws pass unchanged. A value object and its column type, saved as `src/Shop/EmailAddress.php` and `src/Shop/EmailAddressType.php`:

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

`Ticket::$contact` then reads and writes an `EmailAddress`, and a criterion on it may be an `EmailAddress` or a string:

```php
$ticket = new Ticket();
$ticket->subject = 'Invoice missing';
$ticket->contact = new EmailAddress('Ada@Example.com');
$entities->insert($ticket);

$found = $entities->findOneBy(Ticket::class, ['contact' => 'ADA@example.com']);
var_dump($found === $ticket); // bool(true): the coroutine's entity of the row
echo $database->scalar('SELECT contact FROM tickets WHERE id = ?', [$ticket->id]), PHP_EOL; // ada@example.com
```

A class that the container cannot create, or one that does not implement the interface, raises `EntityMappingException` when the entity is first used.

### Timestamps

A `#[CreatedAt]` or `#[UpdatedAt]` property also needs `#[Column]`, holds a `DateTimeImmutable` or `DateTimeInterface` without a column type, and is no id; a class has at most one of each, and an `UpdatedAt` cannot be readonly. Both take the current whole second in the time zone of the entity's item, which every `DATETIME` and `TIMESTAMP` column stores without rounding. `insert()`, and `save()` when it inserts, sets each that is null or not initialized. An update that writes another column sets `UpdatedAt` unless the entity changed it, and an update that writes nothing leaves it as it is:

```php
$ticket = new Ticket();
$ticket->subject = 'Refund';
$ticket->contact = new EmailAddress('grace@example.com');
$entities->save($ticket);                      // sets createdAt and updatedAt

$ticket->subject = 'Refund for order 1042';
$entities->save($ticket);                      // writes subject and updatedAt
$entities->save($ticket);                      // nothing changed: no statement, updatedAt stays
```

### Read and write entities

| Method of `EntityManager` | Effect |
| --- | --- |
| `find($class, $id)` | The entity with the id, or `null`; the coroutine's entity of the row, without a statement, when it was read or written before. |
| `findOrFail($class, $id)` | The entity with the id, or `EntityNotFoundException`. |
| `findOneBy($class, $criteria, $orderBy)` | The first matching entity, or `null`. |
| `findBy($class, $criteria, $orderBy, $limit, $offset)` | Every matching entity. |
| `count($class, $criteria)` | The number of matching rows. |
| `query($class, $sql, $bindings)` | Entities from the rows of any SQL. |
| `from($class)` | An [entity query](#entity-queries) of the class. |
| `repository($class)` | The [repository](#repositories) of the class. |
| `load($entities, ...$relations)` | Loads [relations](#relations) of entities of one class that were already read. |
| `isLoaded($entity, $relation)` | Whether the relation property is set. |
| `insert($entity)` | Inserts the row; a generated id that is `null` or not initialized receives MySQL's AUTO_INCREMENT value. |
| `update($entity)` | Updates the columns that changed since the entity was read or written, or every column of an entity that was neither. |
| `save($entity)` | Updates an entity that was read or written and has an id; otherwise inserts one whose generated id is `null` or not initialized, and updates every column of one whose generated id holds a value. |
| `delete($entity)` | Deletes the row that has the entity's id, and forgets the coroutine's entity of the row. |
| `refresh($entity)` | Reads the entity's row again and overwrites every column property but a readonly one that holds a value, discarding its changes. |
| `detach($entity)` | Forgets the entity as the coroutine's entity of its row. |
| `isDirty($entity)` | Whether `update()` would write the entity, without a statement; see [Dirty tracking](#dirty-tracking). |
| `clear($connection)` | Forgets the coroutine's entities: of every item without an argument, or those whose `Table` names the item. |
| `transaction($class, $callback)` | Runs the callback in a transaction of the class's item; see [Transactions and failures](#transactions-and-failures). |
| `withoutEvents($callback)` | Runs the callback with the entity events of its writes switched off in the coroutine; see [Entity events](#entity-events). |

Criteria are values keyed by property name: a value matches with `=`, `null` with `IS NULL`, and a list with `IN`, in which a `null` matches `NULL` as well. Each value must suit its column, so that MySQL compares without converting: an `int` or its digits for an integer column, a `string` or an `int` for a text column, a `bool`, a `DateTimeInterface`, a case or a value of the property's enum, or what a column type converts; anything else raises `SuperKernel\Orm\Exception\InvalidEntityArgumentException`, which extends PHP's `InvalidArgumentException`. Orders are `ASC` or `DESC` keyed by property name. JSON columns cannot be criteria.

Entities are created without their constructor, and only the properties whose columns the row holds are set. Dates are read in the database's time zone, and only exact `DATE`, `DATETIME`, and `TIMESTAMP` text is accepted. An entity that `query()` read without all its columns updates only the columns that changed, and stays apart from the object of its row, as [The identity map](#the-identity-map) shows. A JSON column maps to an array: objects become associative arrays and lists become lists, so an empty object, or one whose keys are consecutive integers from `0`, reads as a list, and an integer beyond PHP's range is refused.

### The identity map

Within a coroutine, each item keeps one object per row. `find()` of a row that the coroutine read or wrote runs no statement, and every read, `findBy()`, `query()`, and entity queries included, returns that object as it is: it keeps changes not yet saved and ignores what SQL changed since. `refresh()` reads the row again, or raises `EntityNotFoundException` when it is gone. A read under `lockForUpdate()` or `sharedLock()` also returns the coroutine's object as it is, so a coroutine that may have read the row before calls `refresh()` once the lock is held.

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

`detach()` forgets one entity, `clear()` every entity of the coroutine, and `clear('archive')` those whose `Table` names the item `archive`, as a long-running coroutine does to free memory. `delete()` forgets the row's entity, whichever object was passed. Every other coroutine, a child coroutine included, has its own objects. A rollback, also to a savepoint, of a transaction in which the coroutine read rows of the item into entities, inserted or updated an entity of the item, or refreshed one forgets every entity of the item in the coroutine; their objects keep their values and ids, and their next update writes every column that they read, since what the row holds is no longer known. A rollback of a transaction or savepoint in which none of these ran keeps them, such as one that ran only SQL, reads that returned no row, or deletes: `delete()` forgets the entity of its row at once.

Only an entity that holds its whole row becomes the object of its row. An entity that `query()` reads without all its columns, in a coroutine that holds no object of the row, stays apart from it, also after its writes: `update()` and `save()` write the columns that changed, and `find()` then reads the row into another object, which holds the row's values. It becomes the object of its row, in place of any other, once it holds every column: after `refresh()`, or once its writes have covered every column that it did not read.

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

### Dirty tracking

An entity that was read or written keeps a snapshot of the columns it read or wrote. `update()` and `save()` write a column whose value differs from that snapshot, an unread one that changed from its default or was initialized since, and never the id; when none changed, no statement runs. Dates compare by the text that the item's time zone writes, and column types by what `toDatabase()` returns. A column that SQL changed meanwhile keeps its new value unless the entity changed it too:

```php
$customer = $entities->find(Customer::class, $id);
$database->table('customers')->where('id', $id)->increment('orders'); // another writer
$customer->name = 'Grace H.';
$entities->save($customer);    // UPDATE customers SET name = ? WHERE id = ?: orders keeps the increment
$entities->save($customer);    // nothing changed: no statement
```

The snapshot holds the values read, not the row: a value set back to the one read is no change, even when SQL changed the row meanwhile. An entity that was neither read nor written, such as one created with `new` or unserialized, updates every column and then takes a snapshot.

`isDirty($entity)` tells, without a statement, whether `update()` would write the entity: it is `true` when a column changed since the entity was read or written, for an entity that was neither, such as a new one or one whose row `delete()` removed, and after a rollback undid its reads or writes, and `false` otherwise:

```php
$customer = $entities->find(Customer::class, $id);
var_dump($entities->isDirty($customer));                 // bool(false)
$customer->name = 'Grace Hopper';
var_dump($entities->isDirty($customer));                 // bool(true): save() would write name
$entities->save($customer);
var_dump($entities->isDirty($customer), $entities->isDirty(new Customer())); // bool(false) and bool(true)
```

### Entity queries

`from($class)` starts an immutable `SuperKernel\Orm\EntityQuery` that names properties instead of columns: each method returns a new query. `where()` compares with `=` given two arguments and with an operator given three, and `where()` and `orWhere()` given a closure add the conditions that it builds on the query it receives as one parenthesized group; the closure returns that query. `whereNull()`, `whereNotNull()`, their `or` forms, `whereIn()` and `whereNotIn()`, where an empty list matches no row or every row, and `whereBetween()` with both bounds included take the same criteria as `findBy()`. `whereRaw()` and `orWhereRaw()` add SQL with bindings, which names columns, not properties. A comparison with `null` is refused: use `whereNull()`. `orderBy()`, `orderByDesc()`, `limit()`, and `offset()` shape the result, and `lockForUpdate()` and `sharedLock()` lock the rows read until the transaction ends. `with()` names the [relations](#relations) to load with the entities.

`get()` returns the entities, `first()` the first or `null`, `firstOrFail()` the first or `EntityNotFoundException`, `count()` the number of rows, and `exists()` whether there is one; `get()`, `count()`, and `exists()` refuse an offset without a limit before any statement runs. `paginate($perPage, $page)` reads one page and counts all rows in two statements, and returns a `SuperKernel\Orm\Page` with `items`, `total`, `perPage`, `page`, and `lastPage()`, which is `1` when there is no entity; `Page` knows nothing of URLs or requests. `paginate()` limits the query itself, so it refuses a query with `limit()` or `offset()`.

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

An entity query takes the coroutine's database when `from()` builds it, so build it in the coroutine that runs it. Updates or deletes of many rows through an entity query are not provided; write them with the query builder.

### Repositories

`repository($class)` returns the `SuperKernel\Orm\Repository` of the class, which reads entities of that class: `find()`, `findOrFail()`, `findOneBy()`, `findBy()`, `count()`, and `query()`, which starts an entity query. Writes stay on `EntityManager`. The class is final: an application repository takes `EntityManager` and keeps the repository it needs, saved as `src/Shop/CustomerRepository.php`:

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

The repository holds no database, so a service that the container shares between coroutines may keep it: each call uses the database of the coroutine that makes it.

### Relations

`BelongsTo`, `HasOne`, and `HasMany` of `SuperKernel\Orm\Attribute` declare relations between entities, which load eagerly: an entity query's `with()` or `EntityManager::load()` asks for them, and no property access runs a statement. Lazy loading, many-to-many relations, saving related entities with their owner, and composite keys are not provided.

| Attribute | Property type | Relates the entity to |
| --- | --- | --- |
| `#[BelongsTo(Customer::class, foreignKey: 'customerId', ownerKey: null)]` | `?Customer` | The one entity that its foreign key property names, such as an order to its customer. |
| `#[HasOne(Shipment::class, foreignKey: 'orderId', ownerKey: null)]` | `?Shipment` | The one entity whose foreign key property names it, such as an order to its shipment; of several, the first in the constraint's order. |
| `#[HasMany(OrderLine::class, foreignKey: 'orderId', ownerKey: null)]` | `array` | The list of entities whose foreign key property names it, such as an order to its lines. |

`foreignKey` names the property that holds the foreign key: on the declaring entity for `BelongsTo`, and on the related entity for `HasOne` and `HasMany`. `ownerKey` names the property on the other side that the foreign key holds, the id when it is `null`. Both name column properties, not columns, and must hold the same column type, not JSON: the same built-in type, enum, or column type class. A relation property is no column, is neither static nor readonly, and declares no default; a to-one relation is typed nullable with the related class, or a class or interface it extends, and a `HasMany` is typed `array`. It stays uninitialized until a load sets it, so reading it before raises PHP's `Error` "must not be accessed before initialization", and `isLoaded($entity, 'customer')` tells whether it is set. The property is checked when its class is first used, and the keys when the relation is first used, so a misspelled `foreignKey` raises `EntityMappingException` at the first `with()`, `load()`, or `isLoaded()` of the relation.

The examples of this section add two tables to the `orders` table:

```sql
CREATE TABLE order_lines (id INT AUTO_INCREMENT PRIMARY KEY, order_id INT NOT NULL, product VARCHAR(80) NOT NULL, quantity INT NOT NULL);
CREATE TABLE shipments (id INT AUTO_INCREMENT PRIMARY KEY, order_id INT NOT NULL UNIQUE, carrier VARCHAR(40) NOT NULL);
```

An order with its customer, its lines, and its shipment, saved as `src/Shop/Order.php`:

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

A line of an order, saved as `src/Shop/OrderLine.php`:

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

The shipment of an order, saved as `src/Shop/Shipment.php`:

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

`with()` takes relation paths: `'customer'` loads each order's customer, and `'order.customer'` each order line's order and that order's customer. An array keys a constraint `Closure(EntityQuery): EntityQuery` by its path; it receives a query of the related class and returns it. A constraint may add conditions, which form one group under the relation's key so that an `orWhere()` cannot widen the relation, orders, `lockForUpdate()` or `sharedLock()`, and a `with()` of its own, but no `limit()` or `offset()`, which would count across every entity together. A path that names no relation raises `EntityMappingException` when it is given, and a later constraint of a path replaces an earlier one. `get()`, `first()`, `firstOrFail()`, and `paginate()` load the relations of the entities that they return.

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

After the statement of the query, each relation of each path runs one statement for each 1000 distinct keys, on the coroutine's database of the related entity's item and so in its transaction, and none when every key is null. A constraint runs once for each relation and load, even when no entity has a key. Every load sets the relation on every entity, again when it was loaded before: `[]` or `null` when no row matches, as for a null key. The related entities come through the identity map, each the coroutine's object of its row as it holds it, and the statement runs even when every related row is mapped, so that a relation shows the rows that match now. A key property that is not initialized is refused.

`load($entities, ...$relations)` loads relations, given in the same form, of entities of one class that were already read:

```php
$lines = $entities->from(OrderLine::class)->with('order.customer')->get(); // three statements
echo $lines[0]->product, ' for ', $lines[0]->order->customer->name, PHP_EOL;

$order = $entities->find(Order::class, $orderId);
var_dump($entities->isLoaded($order, 'lines'));  // bool(false): reading $order->lines raises Error
$entities->load($order, 'lines', 'shipment');    // two statements
var_dump($entities->isLoaded($order, 'lines'));  // bool(true)
```

#### Relations and writes

A relation writes no column, and no write saves related entities: the foreign key property decides. A write that changes the foreign key unloads a loaded `BelongsTo` that the key no longer names, as `refresh()` does, so that an entity never shows a related entity that its key does not name. A write that leaves the key unchanged refuses such a `BelongsTo` before any statement with `InvalidEntityArgumentException`. `HasOne` and `HasMany` of the written entity stay as they are.

```php
$order = $entities->from(Order::class)->with('customer')->where('id', $orderId)->firstOrFail();
$order->customerId = $otherCustomerId;
$entities->save($order);                           // UPDATE orders SET customer_id = ? WHERE id = ?
var_dump($entities->isLoaded($order, 'customer')); // bool(false): the customer is unloaded

$order->customer = $entities->find(Customer::class, $customerId); // not the customer that customerId names
$entities->save($order);                           // InvalidEntityArgumentException, before any statement
```

### Active Record with `Model`

An entity that extends the abstract class `SuperKernel\Orm\Model` reads and writes itself: its static methods read entities of its class, and its instance methods write, refresh, or load the entity itself. Each one calls the `EntityManager` method of the same purpose with the class or the entity and passes its own arguments on unchanged, so a model shares the mapping, the coroutine's identity map, change tracking, relations, transactions, and exceptions with the `EntityManager` calls of this page, and everything above applies to it. `Model` declares no property, constant, or constructor: a model is mapped with `Table`, `Column`, and `Id` as any other entity, may be `final`, and is created with `new`.

| Method of `Model` | Calls |
| --- | --- |
| static `find($id)`, `findOrFail($id)`, `findOneBy($criteria, $orderBy)`, `findBy($criteria, $orderBy, $limit, $offset)`, `count($criteria)` | The `EntityManager` method of the same name with the class. |
| static `query()` | `from()` with the class: an [entity query](#entity-queries), not SQL. |
| static `transaction($callback)` | `transaction()` with the class; see [Transactions and failures](#transactions-and-failures). |
| `save()`, `insert()`, `update()`, `delete()`, `refresh()`, `detach()`, `isDirty()` | The `EntityManager` method of the same name with the entity. |
| `load(...$relations)`, `isLoaded($relation)` | `load()` or `isLoaded()` with the entity. |

Raw SQL, `repository()`, and `clear()` have no `Model` method: `EntityManager::query($class, $sql, $bindings)` turns the rows of any SQL into models, each the coroutine's object of its row.

The examples of this section add two tables:

```sql
CREATE TABLE suppliers (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(80) NOT NULL);
CREATE TABLE products (id INT AUTO_INCREMENT PRIMARY KEY, supplier_id INT NOT NULL, name VARCHAR(80) NOT NULL, stock INT NOT NULL DEFAULT 0);
```

A supplier and its products, saved as `src/Shop/Supplier.php`:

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

A product of a supplier, saved as `src/Shop/Product.php`:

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

Both ways reach the same entities:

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

`Model` keeps no state, static or not: each call takes the `EntityManager` from the container that `SuperKernel\Context\ApplicationContext` holds at that moment. A container set with `ApplicationContext::setContainer()`, as a test sets its own, therefore takes effect at the next call; it must provide the `EntityManager`, and the container's exception when it cannot passes unchanged. Since `setContainer()` replaces the process's container for every later call, run a test that sets one in its own PHP process, with PHPUnit's `#[RunInSeparateProcess]` and `#[PreserveGlobalState(false)]`, so that its container stays out of the other tests:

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

Before any container exists, a call raises the exception of `ApplicationContext` unchanged: in a project that `skernel build` has not built, `SuperKernel\Context\Exception\ContainerInitializationException`, whose previous exception says what the build lacks, and without `super-kernel/di`, `SuperKernel\Context\Exception\ContainerNotSetException`; see [Errors](#errors). Call models in code that runs after start-up, or in a test that sets its container first.

Every method of `Model` is public and `final`, so the `EntityManager` decides what each one does. `Model` therefore reserves the names of its sixteen methods: a model that declares a method of one of them, static or not, such as `save()` or `find()`, is refused by PHP with a fatal error such as `Cannot override final method SuperKernel\Orm\Model::save()`. Put what should happen around a write into a listener of its [entity events](#entity-events), or into a service that calls it.

### Transactions and failures

Entity operations use the coroutine's database of their item, so they take part in its transaction, and an entity and the SQL or the query builder of [`super-kernel/mysql`](mysql.md) commit or roll back together. They run only inside a coroutine; elsewhere they raise the `SuperKernel\Pool\Exception\PoolException` with which `super-kernel/mysql` refuses to lend a database.

`Database::transaction()` of [`super-kernel/mysql`](mysql.md#transactions) runs a callback in a transaction and gives it the database. `EntityManager::transaction($class, $callback)` runs it in a transaction of the class's item, as its `Table` names it, on the coroutine's database of that item, and a model's `transaction($callback)` does the same for its class; neither gives the callback anything. Each behaves as `Database::transaction()` does: inside an active transaction it sets a savepoint, it commits when the callback returns and returns the callback's result, and it rolls back when the callback throws and lets the failure pass unchanged. A callback that commits or rolls back a transaction that it did not begin, or leaves one open, raises the `LogicException` of `super-kernel/mysql`. A class that is no valid entity raises `EntityMappingException` before any transaction begins.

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

A failing statement raises `SuperKernel\Mysql\Exception\MysqlQueryException` of `super-kernel/mysql` unchanged, with its `sqlState` and `driverCode`, so a retry on a deadlock catches the same type as with SQL. Every exception that the package raises itself implements `SuperKernel\Orm\Exception\OrmExceptionInterface`: `EntityMappingException` for an entity that cannot be mapped, read, or written, `EntityNotFoundException` for a row that `findOrFail()`, `firstOrFail()`, or `refresh()` did not find, `InvalidEntityArgumentException` for a refused argument, `InvalidEntityQueryException`, which extends PHP's `LogicException`, for an entity query that cannot be written, and `OperationVetoedException`, which extends PHP's `RuntimeException`, for a write that a listener [vetoed](#veto-a-write). [Errors](#errors) lists what passes unchanged.

### Entity events

When the container that creates the `EntityManager` provides PSR-14's `Psr\EventDispatcher\EventDispatcherInterface`, as [`super-kernel/event-dispatcher`](event-dispatcher.md) does, every `insert()`, `update()`, `delete()`, and `save()` dispatches events of `SuperKernel\Orm\Event`, from `EntityManager` and `Model` calls alike. Without a dispatcher they dispatch nothing. Install the dispatcher, which an application created from `super-kernel/skeleton` already requires:

```bash
composer require super-kernel/event-dispatcher
```

The container decides once, when it creates the `EntityManager`, whether its writes dispatch events, so run `skernel build` again after installing or removing the dispatcher, as after adding, removing, or changing a listener.

| Event | Dispatched | A listener may |
| --- | --- | --- |
| `EntityInserting` | First in `insert()`, before it checks the entity or sets its timestamps | Set properties, which the insert then checks and writes, or veto the insert |
| `EntityUpdating` | Once `update()` found columns to write, before it sets `UpdatedAt` | Change more properties, which the update then writes too, or veto the update |
| `EntityDeleting` | Before the delete's statement | Veto the delete |
| `EntityInserted` | Once the inserted row is committed; the entity holds its id | React to the stored row |
| `EntityUpdated` | Once the updated row is committed | React to the stored row |
| `EntityDeleted` | Once the delete is committed, also when no row had the id; the entity keeps its values and id | React to the removed row |

Each event holds the `entity`, the same object that the operation was given. `EntityUpdating` and `EntityUpdated` also hold `changedProperties`, a list of property names in the order the entity declares them, never the id: `EntityUpdating` names the properties whose columns the update found to write before its listeners ran, without an `UpdatedAt` that the update sets itself, and `EntityUpdated` those whose columns it wrote, `UpdatedAt` included when it set it. No event holds the values that the row held before. An update or a delete of an entity without an id raises `EntityMappingException` before any event, and an update that finds nothing to write runs no statement and dispatches no event.

The six events extend the abstract `SuperKernel\Orm\Event\EntityEvent`, and the three before a statement extend the abstract `SuperKernel\Orm\Event\VetoableEntityEvent`, which implements PSR-14's `StoppableEventInterface`. A dispatcher matches a listener of a class to its subclasses, so a listener of `EntityEvent` receives all six, as an audit log needs, and a listener of `VetoableEntityEvent` the three before every write, as a guard needs. Their constructors are public, so a test can create an event and pass it to a listener's `process()`.

A listener is a class declared with `#[Listener]` that implements `SuperKernel\Contract\ListenerInterface`, as [`super-kernel/event-dispatcher`](event-dispatcher.md#declare-a-listener) describes. It receives the listed events of every entity class, so it checks the entity's class. A listener of three events, saved as `src/Shop/CustomerAudit.php`:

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

`listen()` names the events, and the `@psalm-param` of `process()` names their union, which the dispatcher guarantees. A script that inserts, updates, and deletes a customer in the `customers` table of [Map entities](#map-entities), saved as `bin/customer-events.php`:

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

Build the project and run the script:

```bash
skernel build
skernel php bin/customer-events.php
```

It prints:

```text
Inserted Ada
Updating name, orders of Ada Lovelace
The delete of Src\Shop\Customer was vetoed: Customers with orders are kept.
SuperKernel\Orm\Event\EntityDeleting
```

Outside a transaction, `EntityInserted` follows the insert at once, so `Inserted Ada` is printed before `insert()` returns.

#### Veto a write

`$event->veto($reason)` on `EntityInserting`, `EntityUpdating`, or `EntityDeleting` refuses the operation: the event stops, so no later listener receives it, and the operation raises `SuperKernel\Orm\Exception\OperationVetoedException` before any statement, so the row stays as it was. The message names the operation, the class, and the reason, such as `The delete of Src\Shop\Customer was vetoed: Customers with orders are kept.`, with `insert` or `update` for the other two. `$exception->event` is the vetoed event, with its `entity` and `vetoReason()`; a later veto keeps the first reason. The exception extends PHP's `RuntimeException` and implements `OrmExceptionInterface`. The entity keeps its values: a vetoed insert leaves a generated id as it was, and a vetoed update leaves the changes that it did not write, so the entity stays dirty. The operation checks the reason itself after dispatching, so a write is refused even by a dispatcher that ignores stopped events. Any other exception that a listener of these three events throws passes unchanged, and no statement runs.

#### When events are dispatched

The statement writes the entity as the listeners of its `...ing` event left it. `EntityInserting` comes before the insert checks the entity or sets `CreatedAt` and `UpdatedAt`, so a listener may set a property that is not initialized yet. After `EntityUpdating`, the update finds the changed columns again, so the same statement writes a property that a listener changed, and `UpdatedAt` is set after that; when the listeners set every change back, no statement runs and no `EntityUpdated` follows.

`EntityInserted`, `EntityUpdated`, and `EntityDeleted` are dispatched once the write is committed: after the outermost commit of the transaction of the entity's item, or at once after the statement outside a transaction. They are never dispatched after a rollback, also a rollback to a savepoint: a write in a savepoint that is rolled back dispatches nothing, even when the enclosing transaction commits.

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

A listener of these three events runs after the write committed, so its failure cannot undo the write. It is raised as `SuperKernel\Mysql\Exception\TransactionCallbackException` with `committed` true, whose previous exception is what the listener threw, as [`super-kernel/mysql`](mysql.md#transactions) describes for every `afterCommit` callback: by the write itself outside a transaction, and by the commit, such as the `transaction()` call that commits, inside one. It is no `MysqlQueryException`, so a retry on a deadlock never runs a committed write again. Around the insert of a new `$customer`:

```php
use SuperKernel\Mysql\Exception\TransactionCallbackException;

try {
    $entities->insert($customer);
} catch (TransactionCallbackException $exception) {
    var_dump($exception->committed);                     // bool(true): the row stands, so do not insert it again
    echo $exception->getPrevious()->getMessage(), PHP_EOL; // what the failing listener threw
}
```

`save()` has no events of its own: it dispatches those of the insert or the update that it runs. A `Model` call dispatches the events of the `EntityManager` method that it calls.

#### Switch events off

`withoutEvents($callback)` runs the callback with the events of this `EntityManager` switched off in the coroutine, and returns the callback's result. The writes that the callback runs dispatch no event, neither before their statement nor after their commit, also when their transaction commits after the callback returned, as a bulk import needs:

```php
$entities->withoutEvents(function () use ($entities): void {
    $imported = new Customer();
    $imported->name = 'Imported';
    $imported->joinedAt = new DateTimeImmutable();
    $entities->insert($imported);                        // prints nothing, now or at a later commit
});
```

Whether a write dispatches is decided when it runs: a write before the callback whose transaction commits inside it still dispatches its event. Calls nest, and the events stay off until the outermost call returns or throws. A coroutine that the callback starts has a context of its own, so its writes dispatch their events. `Model` has no `withoutEvents()`; call it on the `EntityManager`.

### Rolling back tests

`RollbackScope` of [`super-kernel/mysql`](mysql.md#rolling-back-tests) undoes what `EntityManager` calls write in a test, since they run on the coroutine's database of their item: open the scope inside the test's coroutine on the database of the entities' item, such as `$mysql->get('archive')` of `MysqlFactory` for the item `archive`. The entities behave in the scope as in production. `EntityInserted`, `EntityUpdated`, and `EntityDeleted` are dispatched at once after a write outside the code's transactions, and after the commit of its outermost transaction inside one, never after a rollback of the code's. When the scope read rows of the item into entities, inserted or updated one, or refreshed one, its rollback forgets every entity of the item in the coroutine, as a rollback of a transaction does in [The identity map](#the-identity-map), so a later read finds the row as it is again, or finds none; the objects keep their values and ids. Around a new customer, where `$database` is the coroutine's database of the default item:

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

### Example

A service that uses `Customer`, saved as `src/Shop/CustomerDirectory.php`:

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

`registerWithOrder()` saves the entity and writes the order through the query builder in one transaction, so a failing insert also removes the customer. The builder increments `orders` in the row, not in the `Customer` object, which a later `find()` returns as it is; `refresh()` reads the count into it. `rename()` writes only the `name` column.

The two kinds of failure, told apart:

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

## Errors

| Situation | Message |
| --- | --- |
| A class that does not exist, or declares no `#[Table]` | `… is not an entity: Class "…" does not exist` or `… is not an entity: it declares no SuperKernel\Orm\Attribute\Table.` |
| An abstract class, an interface, or an enum | `… must be a concrete class to be an entity.` |
| A mapping attribute with an empty name | `… declares a mapping attribute with an invalid argument: Table name must be non-empty and contain no NUL bytes.`, and the same for a connection or a column name |
| A table or a column that is no plain name | `… maps the table "…", which is no plain name: use letters, digits, _, and $, with the schema before a dot if needed.` or `…::$… maps the column "…", which is no plain name: use letters, digits, _, and $.` |
| No id, two ids, or an id without a column | `… marks no column as its id.`, `… marks more than one id.`, or `…::$… marks an id without a column.` |
| A generated id of another type, or with a default other than `null` | `…::$… is a generated id, which must be an int or a string.` or `…::$… is a generated id, which must default to null or have no default.` |
| A timestamp without a column, twice, of another type, or a readonly `UpdatedAt` | `…::$… marks a timestamp without a column.`, `… marks more than one SuperKernel\Orm\Attribute\CreatedAt.` (or `UpdatedAt`), `…::$… is a timestamp, which must be a DateTimeImmutable or DateTimeInterface column and no id.`, or `…::$… is an UpdatedAt, which every update sets, so it cannot be readonly.` |
| A column type that is no `ColumnTypeInterface`, or that the container cannot create | `…::$… names the column type …, which does not implement SuperKernel\Orm\Contract\ColumnTypeInterface.` or `…::$… names the column type …, which the container cannot create: …` |
| A column mapped twice | `… maps the column … twice.` |
| A static, untyped, union-typed, or unsupported property | `…::$… is static and cannot be a column.`, `…::$… needs one declared type to be a column.`, or `…::$… has the type …, which a column cannot hold; use int, float, string, bool, array, DateTimeImmutable, or a backed enum.` |
| A relation property that is also a column, declares two relations, or is static | `…::$… is a relation and cannot also be a column.`, `…::$… declares more than one relation.`, or `…::$… is static and cannot be a relation.` |
| A readonly relation property, or one with a default | `…::$… is a relation, which every load that asks for it sets, so it cannot be readonly.` or `…::$… is a relation, which stays uninitialized until it is loaded, so it declares no default.` |
| A `HasMany` not typed `array`, or a to-one relation of another type | `…::$… is a HasMany relation, which must be typed array.` or `…::$… relates to one …, so it must be typed ?…, or nullable with a class or interface of it.` |
| A relation attribute with an empty target or foreign key, or an empty owner key | `… declares a mapping attribute with an invalid argument: A relation must name its target class and its foreign key, and a given owner key must not be empty.` |
| A relation path, or a relation given to `isLoaded()`, that names no relation | `… maps no relation to a property named ….` |
| A related class that is no valid entity | `…::$… relates to …, which is no valid entity: …` |
| A foreign or owner key that names no column, or keys of different column types | `…::$… names the foreign key …, which … maps to no column.`, `…::$… names the owner key …, which … maps to no column.`, or `…::$… joins …::$… to …::$…, which must hold the same column type, and not JSON.` |
| A key property that is not initialized when its relation loads, or a key that a column type turns into a value that cannot be compared | `…::$… must be initialized to load …::$….` or `The key of …::$… holds a value that cannot be compared.` |
| A criterion or an order that names no column | `… maps no column to a property named ….` |
| A JSON column as a criterion | `The JSON column … cannot be a criterion; select it with SQL instead.` |
| A row value that its property cannot take | `The value of column … cannot be assigned to …::$….` |
| A property that is not initialized when its row is written | `…::$… must be initialized before its row is written.` |
| An array that JSON cannot encode | `The value of …::$… cannot be encoded as JSON for column ….` |
| An update, delete, or refresh of an entity without an id | `The … to update has no id.`, `The … to delete has no id.`, or `The … to refresh has no id.` |
| `save()` of a new entity whose id MySQL does not generate | `… has an id that MySQL does not generate; use insert() or update() for it.` |
| A readonly generated id that holds `null` on insert | `…::$… is a readonly generated id that already holds null; leave it uninitialized until insert().` |
| A generated id without AUTO_INCREMENT, after the row is inserted | `MySQL generated no AUTO_INCREMENT value for the … row; an id without AUTO_INCREMENT needs #[Id(generated: false)] and a value before insert().` |
| `findOrFail()`, `firstOrFail()`, or `refresh()` without a row | `No … has the id ….`, `No … matches the query.`, or `The … to refresh no longer has its row.` (`EntityNotFoundException`) |
| A criterion that does not suit its column | Such as `The criterion for …::$id must be an int or its digits; string was given.` (`InvalidEntityArgumentException`) |
| An IN criterion that is no list | `The IN criterion for … must be a list.` (`InvalidEntityArgumentException`) |
| Another order direction, a negative limit, or an offset without a limit in `findBy()` | `An order direction must be ASC or DESC.`, `A limit must not be negative.`, or `An offset needs a limit and must not be negative.` (`InvalidEntityArgumentException`) |
| A comparison with `null`, or `null` in an IN list, in an entity query | `A MySQL comparison with null matches no row; use whereNull() or whereNotNull() instead.` or `A MySQL IN condition never matches null; add whereNull() or orWhereNull() for it.` (`InvalidEntityArgumentException`) |
| Another operator, a `null` bound, or bindings that are no list in an entity query | `A MySQL comparison operator must be one of =, <>, !=, <, <=, >, >=, <=>, LIKE, and NOT LIKE; … was given.`, `The bounds of a MySQL BETWEEN condition must not be null.`, or `The bindings of a MySQL expression must be a list for its ? placeholders.` (`InvalidEntityArgumentException`) |
| A condition closure that returns no query, or adds no condition | `A condition callback must return the query that it built.` or `A group of MySQL conditions must add at least one condition.` (`InvalidEntityArgumentException`) |
| Another order direction, a negative limit or offset, or a page below 1 in an entity query | `A MySQL order direction must be ASC or DESC.`, `A MySQL query limit must not be negative.`, `A MySQL query offset must not be negative.`, or `A page size and a page number must be at least 1.` (`InvalidEntityArgumentException`) |
| A `Page` with a negative total, or a page size or number below 1 | `A page needs a total of at least 0, and a page size and number of at least 1.` (`InvalidEntityArgumentException`) |
| An offset without a limit in `get()`, `count()`, or `exists()`, or `paginate()` after `limit()` or `offset()` | `A MySQL query offset needs a limit.` or `paginate() limits the query itself; leave out limit() and offset().` (`InvalidEntityQueryException`) |
| Relations given in another form, or entities of two classes given to `load()` | `with() and load() take relation paths, or arrays that key a constraint Closure by its path.` or `load() takes entities of one class; … and … were given.` (`InvalidEntityArgumentException`) |
| A relation constraint that returns no query, or a query of another class | `A relation constraint must return the query that it built.` or `The constraint of …::$… must return a query of ….` (`InvalidEntityArgumentException`) |
| A relation constraint with a limit or an offset | `A relation constraint cannot limit or offset the related entities, which would count across every owner.` (`InvalidEntityQueryException`) |
| A write that leaves the foreign key unchanged while a loaded `BelongsTo` holds an entity, or null, that the key does not name | `…::$… holds a related entity, or null, that …::$… does not name; a relation writes no column, so set the foreign key to change it.` (`InvalidEntityArgumentException`) |
| A relation read before it is loaded | `Typed property …::$… must not be accessed before initialization` (PHP's `Error`) |
| A model call before any container exists | `Unable to initialize the application container through SuperKernel\Di\Provider\ContainerProvider.` (`ContainerInitializationException` of `super-kernel/context`) or `The application context has no container. Call ApplicationContext::setContainer() or install super-kernel/di.` (`ContainerNotSetException`) |
| A `transaction()` callback that commits or rolls back a transaction that it did not begin, or leaves one open | `A transaction() callback must commit or roll back the transactions it begins, and no other.` (`LogicException` of `super-kernel/mysql`) |
| A listener that vetoes an insert, update, or delete | `The insert of … was vetoed: …`, `The update of … was vetoed: …`, or `The delete of … was vetoed: …` (`OperationVetoedException`) |
| A listener of `EntityInserted`, `EntityUpdated`, or `EntityDeleted` that fails | `The MySQL transaction committed, but 1 afterCommit callback failed; the first failed with: …` (`TransactionCallbackException` of `super-kernel/mysql`, `committed` true) |
| An entity operation outside a coroutine | `MySQL connection acquisition requires an active Swoole coroutine.` (`PoolException` of `super-kernel/pool`) |
| An entity query run in another coroutine than the one that built it, or after that coroutine ended | `The MySQL database belongs to another coroutine; get one in this coroutine from MysqlFactory.` or `The MySQL session has already finished.` (`LogicException` of `super-kernel/mysql`) |
| A failed statement | The exception of [`super-kernel/mysql`](mysql.md#errors), unchanged (`MysqlQueryException`) |

Messages without a class are `SuperKernel\Orm\Exception\EntityMappingException`. Every exception that the package raises itself implements `OrmExceptionInterface`; an entity query reports a refused argument or a query it cannot write before any statement runs, and keeps the query builder's exception as the previous one where the builder refused first. The database's own refusals pass unchanged, as for every other entity operation: the `PoolException` outside a coroutine, the `LogicException` for a database used in another coroutine or after its coroutine ended, the `InvalidArgumentException` of `super-kernel/mysql` for a `whereRaw()` binding that it cannot send, and `MysqlQueryException` for a failing statement. What a column type, a condition closure, a relation constraint, or a listener of an event before a statement throws passes unchanged too, and the statements that load relations raise `MysqlQueryException` unchanged like every other.

## Relation to other packages

- [`super-kernel/mysql`](mysql.md) provides the configuration items, the pools, the coroutine's `Database` of each item, its transactions, and the query builder that writes every statement; entities share them with SQL and the query builder.
- [`super-kernel/mysql-migration`](mysql-migration.md) applies the schema migrations that create and change the tables of entities.
- [`super-kernel/context`](context.md) keeps each coroutine's identity map, and its `ApplicationContext` holds the container from which each `Model` call takes the `EntityManager`.
- [`super-kernel/reflector`](reflector.md) reflects the entity classes, once per process.
- [`super-kernel/di`](di.md) provides `EntityManager` to your services and creates the column types.
- [`super-kernel/event-dispatcher`](event-dispatcher.md) dispatches the entity events to the listeners declared with `#[Listener]`; any PSR-14 dispatcher that the container provides does.

## What not to do

**Do not expect a read to show what SQL changed.** Within a coroutine every read returns the entity it already holds as it is, so SQL or the query builder that changes the row leaves that object as it was. `refresh()` it after such a change.

**Do not keep a long-running coroutine's entities forever.** The coroutine holds every entity that it read or wrote until it ends. A coroutine that runs a loop or serves many jobs calls `clear()`, or `detach()` for one entity, when it no longer needs them.

**Do not rely on a value set back to the one read to restore a row that SQL changed.** The snapshot holds the value read, so setting it again is no change and writes nothing. `refresh()` the entity first, or write the column with SQL.

**Do not rely on the shape of JSON objects.** A JSON column maps to an array, so an empty object or one with keys `0`, `1`, … reads as a list. Map the column to a `string` property and decode it yourself when the shape matters.

**Do not read a relation that you did not load.** An unloaded relation property is uninitialized, and reading it raises PHP's `Error`. Ask for it with `with()` or `load()`, and check `isLoaded()` where you cannot tell.

**Do not assign a relation to change a row.** A relation writes no column, and a write that leaves the foreign key unchanged refuses a `BelongsTo` that the key does not name. Set the foreign key property instead.

**Do not limit a relation constraint.** A limit or an offset would count the related rows of every entity together, so it is refused. Read the few related entities of one entity with an entity query of their class.

**Do not expect saving an entity to save its related entities.** No write cascades: save each related entity yourself, with the foreign key that relates it.

**Do not declare a method that `Model` reserves.** Its methods are final, so a model that declares `save()`, `find()`, or another of their names, static or not, is refused by PHP with a fatal error. Give your own methods other names, or put the logic into a listener of its entity events or a service.

**Do not pass SQL to `Model::query()`.** A model's `query()` takes no argument and starts an entity query of its class, while `EntityManager::query($class, $sql, $bindings)` runs SQL. Use the `EntityManager` for raw SQL.

**Do not let a test's container outlive the test.** `ApplicationContext::setContainer()` replaces the process's container, and every later model call takes its `EntityManager` from it. Run a test that sets a container in its own PHP process with `#[RunInSeparateProcess]` and `#[PreserveGlobalState(false)]`.

**Do not expect an `...ed` event inside the transaction.** `EntityInserted`, `EntityUpdated`, and `EntityDeleted` wait for the outermost commit, so the rest of the transaction runs before them, and a rollback drops them. Do what must happen inside the transaction in the code that writes, or in a listener of the event before the statement.

**Do not write the same entity again from an `EntityUpdating` listener.** The update that dispatched the event writes the entity as the listener leaves it, while a nested `update()` or `save()` of the entity dispatches `EntityUpdating` to the same listener again before the first statement runs. Change the entity's properties instead.

**Do not expect `withoutEvents()` to cover a coroutine started inside it.** A child coroutine has a context of its own, so its writes dispatch their events. Call `withoutEvents()` inside the child coroutine as well.

**Do not catch only `MysqlQueryException` around a write whose committed listener may fail.** The failure of a listener of `EntityInserted`, `EntityUpdated`, or `EntityDeleted` arrives as `TransactionCallbackException` after the write committed, and passes such a catch. Catch it as well, and do not write again when its `committed` is true.

**Do not retry on `OrmExceptionInterface`.** It reports an entity that cannot be mapped, read, or written, or an argument or query that the package refuses, which a retry repeats. Retry only a `MysqlQueryException` with SQLSTATE `40001`, as with SQL.
