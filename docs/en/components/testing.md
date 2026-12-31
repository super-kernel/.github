<p align="right">
  <strong>English</strong> | <a href="../../zh-CN/components/testing.md">中文文档</a>
</p>

# SuperKernel Testing

Package: [`super-kernel/testing`](https://github.com/super-kernel/testing) · [Packagist](https://packagist.org/packages/super-kernel/testing) · [Documentation index](../../../README.md)

## Purpose

`super-kernel/testing` builds a SuperKernel container from the classes a test names, so that a test can resolve services, providers, and injected properties without running `skernel build`. It collects the Attributes of those classes as a build does and nothing else, so a test sees exactly the declarations it chose.

The package is for tests only. An application or a package never needs it at run time, and an application's root container still comes from `skernel build`.

## Capabilities

### Install it for tests

Require the package as a development dependency. In a project created from `super-kernel/skeleton`, use SKERNEL's Composer:

```bash
skernel composer -- require --dev super-kernel/testing
```

`SuperKernel\Testing\TestContainer` is the whole public surface: `TestContainer::create($classes, $entries)` returns a `SuperKernel\Di\Container`, and `TestContainer::collector($classes)` returns the `SuperKernel\Contract\AnnotationCollectorInterface` alone.

### Resolve the providers of chosen classes

`TestContainer::create($classes)` collects the Attributes of `$classes` and creates a container from them. The container's built-in definers, resolvers, and `#[Autowired]` handler are always present, so `#[Provider]`, `#[FactoryProvider]`, constructor injection, and `#[Autowired]` work as in an application.

A greeting interface, saved as `src/Greeting/Greeter.php`:

```php
<?php

declare(strict_types=1);

namespace Src\Greeting;

interface Greeter
{
    public function greet(string $name): string;
}
```

The class that provides it, saved as `src/Greeting/EnglishGreeter.php`:

```php
<?php

declare(strict_types=1);

namespace Src\Greeting;

use SuperKernel\Attribute\Provider;

#[Provider(Greeter::class)]
final class EnglishGreeter implements Greeter
{
    public function greet(string $name): string
    {
        return "Hello, {$name}!";
    }
}
```

A test, saved as `tests/Unit/Greeting/GreeterTest.php`:

```php
<?php

declare(strict_types=1);

namespace Src\Tests\Unit\Greeting;

use PHPUnit\Framework\TestCase;
use Src\Greeting\EnglishGreeter;
use Src\Greeting\Greeter;
use SuperKernel\Testing\TestContainer;

final class GreeterTest extends TestCase
{
    public function testGreetsInEnglish(): void
    {
        $container = TestContainer::create([EnglishGreeter::class]);

        self::assertSame('Hello, SuperKernel!', $container->get(Greeter::class)->greet('SuperKernel'));
    }
}
```

Run it:

```bash
skernel test -- tests/Unit/Greeting/GreeterTest.php
```

It ends with:

```text
OK (1 test, 1 assertion)
```

`Greeter` resolves to the `EnglishGreeter` that `#[Provider]` declares. A class that the test does not name is not collected, so another provider of `Greeter` elsewhere in the project neither applies nor conflicts.

### Supply test doubles and injected properties

`$entries` maps identifiers to services that already exist, such as test doubles; the container keeps them as if it had created them, and injects them into constructors and `#[Autowired]` properties. An identifier that is not a class or interface name may hold any value. A class or interface identifier must hold an instance of that type, or `create()` raises `SuperKernel\Di\Exception\ResolutionException`.

A clock interface, saved as `src/Clock/Clock.php`:

```php
<?php

declare(strict_types=1);

namespace Src\Clock;

interface Clock
{
    public function now(): string;
}
```

A service with a constructor dependency and an injected property, saved as `src/Greeting/Reception.php`:

```php
<?php

declare(strict_types=1);

namespace Src\Greeting;

use Src\Clock\Clock;
use SuperKernel\Attribute\Autowired;

final class Reception
{
    #[Autowired]
    public Clock $clock;

    public function __construct(public readonly Greeter $greeter)
    {
    }
}
```

A test that supplies a clock and a value, saved as `tests/Unit/Greeting/ReceptionTest.php`:

```php
<?php

declare(strict_types=1);

namespace Src\Tests\Unit\Greeting;

use PHPUnit\Framework\TestCase;
use Src\Clock\Clock;
use Src\Greeting\EnglishGreeter;
use Src\Greeting\Greeter;
use Src\Greeting\Reception;
use SuperKernel\Testing\TestContainer;

final class ReceptionTest extends TestCase
{
    public function testInjectsTheSuppliedClock(): void
    {
        $clock = new class implements Clock {
            public function now(): string
            {
                return '2026-12-30';
            }
        };

        $container = TestContainer::create([EnglishGreeter::class], [
            Clock::class => $clock,
            'app.name'   => 'Billing',
        ]);
        $reception = $container->get(Reception::class);

        self::assertSame($container->get(Greeter::class), $reception->greeter);
        self::assertSame('2026-12-30', $reception->clock->now());
        self::assertSame('Billing', $container->get('app.name'));
    }
}
```

`skernel test -- tests/Unit/Greeting/ReceptionTest.php` ends with `OK (1 test, 3 assertions)`. Each call of `create()` returns a new container with its own shared services; it shares nothing with an application's root container or with another test container.

### Collect Attributes for code that reads them

`TestContainer::collector($classes)` returns the collector alone, for code that reads Attributes through `AnnotationCollectorInterface` instead of resolving services, such as a route table.

A route Attribute, saved as `src/Routing/Route.php`:

```php
<?php

declare(strict_types=1);

namespace Src\Routing;

use Attribute;

#[Attribute(Attribute::TARGET_METHOD | Attribute::IS_REPEATABLE)]
final readonly class Route
{
    public function __construct(public string $path)
    {
    }
}
```

A class that uses it, saved as `src/Invoice/InvoiceController.php`:

```php
<?php

declare(strict_types=1);

namespace Src\Invoice;

use Src\Routing\Route;

final class InvoiceController
{
    #[Route('/invoices/{id}')]
    public function show(): void
    {
    }

    #[Route('/invoices')]
    public function list(): void
    {
    }
}
```

A test that reads the routes, saved as `tests/Unit/Routing/RouteTest.php`:

```php
<?php

declare(strict_types=1);

namespace Src\Tests\Unit\Routing;

use PHPUnit\Framework\TestCase;
use Src\Invoice\InvoiceController;
use Src\Routing\Route;
use SuperKernel\Testing\TestContainer;

final class RouteTest extends TestCase
{
    public function testFindsEveryRouteInNameOrder(): void
    {
        $collector = TestContainer::collector([InvoiceController::class]);
        $routes = [];

        foreach ($collector->getMethodsWithAttribute(Route::class) as $class => $methods) {
            foreach ($methods as $method => $attributes) {
                foreach ($attributes as $metadata) {
                    $routes[] = "{$metadata->attribute()->path} {$class}::{$method}";
                }
            }
        }

        self::assertSame([
            '/invoices Src\Invoice\InvoiceController::list',
            '/invoices/{id} Src\Invoice\InvoiceController::show',
        ], $routes);
    }
}
```

`skernel test -- tests/Unit/Routing/RouteTest.php` ends with `OK (1 test, 1 assertion)`: the methods come in name order, as a restored build holds them.

### Know what it collects

The package collects what `skernel build` records for each named class:

- the class's own Attributes, then those of the methods and properties it declares itself, each group in name order; an inherited member belongs to the class that declares it, so it is collected only when that class is named;
- each Attribute with its class, parent classes, and interfaces as its types, so that `getClassesWithAttributeAssignableTo()` and `getMethodsWithAttributeAssignableTo()` find it;
- the classes in name order, each once, in one package record named `test/classes`.

It scans no directory, package, or autoloader, and unlike a build, it does not collect the classes of other installed packages. Without a `SuperKernel\Contract\ReflectorInterface` entry, each container creates its own reflector and makes it the one that `SuperKernel\Reflector\Facade\ReflectorFacade` calls.

The one difference from a build is how a class that cannot be collected is treated: `skernel build` skips it and prints it, while the package raises at once, so that a test fails where the declaration is wrong.

## Errors

| Situation | Exception and message |
| --- | --- |
| A named class does not exist | `ReflectionException`: `Class "<class>" does not exist` |
| An Attribute class does not exist | `ReflectionException`: `Class "<attribute>" does not exist` |
| PHP cannot instantiate an Attribute, such as one on a target it does not allow | PHP's `Error`, such as `Attribute "<attribute>" cannot target class (allowed targets: method)` |
| An Attribute's constructor raises an exception | That exception, unchanged |
| An Attribute cannot be serialized and restored, such as one that holds a closure | `InvalidArgumentException`: `Attribute <attribute> must support trusted serialization and restoration.` |
| A class or interface entry holds a value of another type | `SuperKernel\Di\Exception\ResolutionException`: `Container entry "<id>" resolved to <type> instead of an instance of <id>.` |

Resolving services raises the container's own exceptions, as described on the [`super-kernel/di`](di.md) page.

## Relation to other packages

- [`super-kernel/di`](di.md) provides the container; `TestContainer::create()` is `new Container(TestContainer::collector($classes), $entries)`, and the container brings its built-in definers, resolvers, and `#[Autowired]` handler.
- [`super-kernel/annotator`](annotator.md) provides the collector and its package record; [`super-kernel/attribute`](attribute.md) declares `#[Provider]`, `#[FactoryProvider]`, and `#[Autowired]`.
- An application takes the other route: `skernel build` collects the whole project and its packages, and `SuperKernel\Di\Provider\ContainerProvider` restores the root container from the build. To give a test that root container's declarations with test doubles, use `new Container($root->get(AnnotationCollectorInterface::class), $entries)`, as [Create a container yourself](di.md#create-a-container-yourself) shows.

## What not to do

**Do not require the package in production.** Install it with `--dev`. An application's services come from `skernel build`, and a package never needs a test container at run time.

**Do not expect the declarations of other packages without naming them.** A test container sees only the classes it is given. An interface that another package provides through an Attribute has no definition, so `get()` raises the container's not-found exception for it; name that package's class, or supply the service through `$entries`.

**Do not use it in place of `skernel build` for an application.** It reflects only the named classes and skips none, while the application's root container restores what the build collected from every package. Build the application, and use test containers to test chosen classes.
