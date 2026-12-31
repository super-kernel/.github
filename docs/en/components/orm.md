<p align="right">
  <strong>English</strong> | <a href="../../zh-CN/components/orm.md">中文文档</a>
</p>

# SuperKernel ORM

Package: [`super-kernel/orm`](https://github.com/super-kernel/orm) · [Packagist](https://packagist.org/packages/super-kernel/orm) · [Documentation index](../../../README.md)

## Purpose

`super-kernel/orm` maps plain classes to database tables with attributes and reads and writes them as entities through `EntityManager`. It runs on [`super-kernel/mysql`](mysql.md): entities use its configuration items and pools, and the coroutine's `Database` of their item, so they take part in its transactions. MySQL 8.0.19 or later is the only database it supports.

Install it with `composer require super-kernel/orm`, which installs `super-kernel/mysql` as well, and declare the connections as the mysql page shows in [Declare connections](mysql.md#declare-connections). `EntityManager` is found in the build metadata: run `skernel build` again after installing the package, or start with `skernel run`, which builds first. Entity classes need no build, since a mapping is read from its class when the class is first used.

Relations between entities, lazy loading, composite keys, inheritance between entities, an identity map, change tracking, an Active Record base class, and a static proxy are not provided: each read returns new objects, and an update writes every column. [`super-kernel/mysql-migration`](mysql-migration.md) applies schema migrations.

## Capabilities

### Map entities

Entities are plain classes that three attributes of `SuperKernel\Orm\Attribute` map:

| Attribute | Target | Meaning |
| --- | --- | --- |
| `#[Table('name', connection: 'item')]` | Class | The table, and the item whose database holds it; without `connection`, the default item. |
| `#[Column('name')]` | Property | A mapped column, named after the property unless a name is given. |
| `#[Id(generated: true)]` | Property | The id column, which also needs `#[Column]`; `generated: false` declares an id that MySQL does not generate. |

A column property has one declared type: `int`, `float`, `string`, `bool`, `array` for a JSON column, `DateTimeImmutable` or `DateTimeInterface`, or a backed enum, each optionally nullable. A generated id is an `int` or a `string` that defaults to `null` or has no default. The mapping is read and checked when the class is first used, and an invalid one raises `SuperKernel\Orm\Exception\EntityMappingException`, as does a class that does not exist or declares no `#[Table]`.

### Read and write entities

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

### Transactions and failures

Entity operations use the coroutine's database of their item, so they take part in its transaction, and an entity and the SQL or the query builder of [`super-kernel/mysql`](mysql.md) commit or roll back together. They run only inside a coroutine; elsewhere they raise the `SuperKernel\Pool\Exception\PoolException` with which `super-kernel/mysql` refuses to lend a database.

A failing statement raises `SuperKernel\Mysql\Exception\MysqlQueryException` of `super-kernel/mysql` unchanged, with its `sqlState` and `driverCode`, so a retry on a deadlock catches the same type as with SQL. `EntityMappingException` implements `SuperKernel\Orm\Exception\OrmExceptionInterface`, the interface of the exceptions that report an entity the package cannot map, read, or write; a criterion, an order, a limit, or an offset that does not suit raises PHP's `InvalidArgumentException`.

### Example

The examples use the `customers` table of the mysql page:

```sql
CREATE TABLE customers (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(80) NOT NULL, orders INT NOT NULL DEFAULT 0, joined_at DATETIME(6) NOT NULL);
CREATE TABLE orders (id INT AUTO_INCREMENT PRIMARY KEY, customer_id INT NOT NULL, amount DECIMAL(10, 2) NOT NULL);
```

An entity and a service that uses it, saved as `src/Shop/Customer.php` and `src/Shop/CustomerDirectory.php`:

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

`registerWithOrder()` saves the entity and writes the order through the query builder in one transaction, so a failing insert also removes the customer. The `orders` count that the builder increments is in the row, not in the `Customer` that `register()` returned; read the entity again with `find()` to see it.

The two kinds of failure, told apart:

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

## Errors

| Situation | Message |
| --- | --- |
| A class that does not exist, or declares no `#[Table]` | `… is not an entity: Class "…" does not exist` or `… is not an entity: it declares no SuperKernel\Orm\Attribute\Table.` |
| An abstract class, an interface, or an enum | `… must be a concrete class to be an entity.` |
| A mapping attribute with an empty name | `… declares a mapping attribute with an invalid argument: Table name must be non-empty and contain no NUL bytes.`, and the same for a connection or a column name |
| No id, two ids, or an id without a column | `… marks no column as its id.`, `… marks more than one id.`, or `…::$… marks an id without a column.` |
| A generated id of another type, or with a default other than `null` | `…::$… is a generated id, which must be an int or a string.` or `…::$… is a generated id, which must default to null or have no default.` |
| A column mapped twice | `… maps the column … twice.` |
| A static, untyped, union-typed, or unsupported property | `…::$… is static and cannot be a column.`, `…::$… needs one declared type to be a column.`, or `…::$… has the type …, which a column cannot hold; use int, float, string, bool, array, DateTimeImmutable, or a backed enum.` |
| A criterion or an order that names no column | `… maps no column to a property named ….` |
| A JSON column as a criterion | `The JSON column … cannot be a criterion; select it with SQL instead.` |
| A row value that its property cannot take | `The value of column … cannot be assigned to …::$….` |
| A property that is not initialized when its row is written | `…::$… must be initialized before its row is written.` |
| An array that JSON cannot encode | `The value of …::$… cannot be encoded as JSON for column ….` |
| An update of an entity read without all of its columns | `The … was read without all of its columns, so updating it would overwrite the ones it lacks; read it with find() or findBy() first.` |
| An update or delete of an entity without an id | `The … to update has no id.` or `The … to delete has no id.` |
| `save()` of an entity whose id MySQL does not generate | `… has an id that MySQL does not generate; use insert() or update() for it.` |
| A readonly generated id that holds `null` on insert | `…::$… is a readonly generated id that already holds null; leave it uninitialized until insert().` |
| A generated id without AUTO_INCREMENT, after the row is inserted | `MySQL generated no AUTO_INCREMENT value for the … row; an id without AUTO_INCREMENT needs #[Id(generated: false)] and a value before insert().` |
| A criterion that does not suit its column | Such as `The criterion for …::$id must be an int or its digits; string was given.` (`InvalidArgumentException`) |
| An IN criterion that is no list | `The IN criterion for … must be a list.` (`InvalidArgumentException`) |
| Another order direction, a negative limit, or an offset without a limit | `An order direction must be ASC or DESC.`, `A limit must not be negative.`, or `An offset needs a limit and must not be negative.` (`InvalidArgumentException`) |
| An entity operation outside a coroutine | `MySQL connection acquisition requires an active Swoole coroutine.` (`PoolException` of `super-kernel/pool`) |
| A failed statement | The exception of [`super-kernel/mysql`](mysql.md#errors), unchanged (`MysqlQueryException`) |

Messages without a class are `SuperKernel\Orm\Exception\EntityMappingException`.

## Relation to other packages

- [`super-kernel/mysql`](mysql.md) provides the configuration items, the pools, the coroutine's `Database` of each item, and its transactions; entities share them with SQL and the query builder.
- [`super-kernel/mysql-migration`](mysql-migration.md) applies the schema migrations that create and change the tables of entities.
- [`super-kernel/reflector`](reflector.md) reflects the entity classes, once per process.
- [`super-kernel/di`](di.md) provides `EntityManager` to your services.

## What not to do

**Do not update an entity that partial SQL read.** `query()` with a column list that leaves out mapped columns gives entities that cannot be updated. Read the entity with `find()` or `findBy()` first.

**Do not rely on the shape of JSON objects.** A JSON column maps to an array, so an empty object or one with keys `0`, `1`, … reads as a list. Map the column to a `string` property and decode it yourself when the shape matters.

**Do not expect an entity to follow its row.** Each read returns a new object, and SQL or the query builder that changes the row leaves an entity that was read earlier as it was. Read it again, since `update()` and `save()` write every column and would restore the old values.

**Do not retry on `OrmExceptionInterface`.** It reports an entity that cannot be mapped, read, or written, which a retry repeats. Retry only a `MysqlQueryException` with SQLSTATE `40001`, as with SQL.
