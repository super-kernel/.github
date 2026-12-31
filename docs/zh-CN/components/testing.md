<p align="right">
  <a href="../../en/components/testing.md">English</a> | <strong>中文文档</strong>
</p>

# SuperKernel Testing

包：[`super-kernel/testing`](https://github.com/super-kernel/testing) · [Packagist](https://packagist.org/packages/super-kernel/testing) · [文档索引](../../../README.zh-CN.md)

## 用途

`super-kernel/testing` 根据测试指定的类构建 SuperKernel 容器，使测试无需运行 `skernel build` 就能解析服务、提供者和注入的属性。它像构建那样收集这些类的注解，此外什么都不收集，因此测试看到的正是它所选择的声明。

本包只用于测试。应用或包在运行时从不需要它，应用的根容器仍然来自 `skernel build`。

## 能力

### 为测试安装

把本包作为开发依赖引入。在用 `super-kernel/skeleton` 创建的项目中，使用 SKERNEL 的 Composer：

```bash
skernel composer -- require --dev super-kernel/testing
```

`SuperKernel\Testing\TestContainer` 就是全部公开接口：`TestContainer::create($classes, $entries)` 返回一个 `SuperKernel\Di\Container`，`TestContainer::collector($classes)` 只返回 `SuperKernel\Contract\AnnotationCollectorInterface`。

### 解析选定类的提供者

`TestContainer::create($classes)` 收集 `$classes` 的注解，并据此创建一个容器。容器内置的定义器、解析器和 `#[Autowired]` 处理器始终存在，因此 `#[Provider]`、`#[FactoryProvider]`、构造函数注入和 `#[Autowired]` 都与在应用中一样工作。

一个问候接口，保存为 `src/Greeting/Greeter.php`：

```php
<?php

declare(strict_types=1);

namespace Src\Greeting;

interface Greeter
{
    public function greet(string $name): string;
}
```

提供它的类，保存为 `src/Greeting/EnglishGreeter.php`：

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

一个测试，保存为 `tests/Unit/Greeting/GreeterTest.php`：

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

运行它：

```bash
skernel test -- tests/Unit/Greeting/GreeterTest.php
```

它以下面这行结尾：

```text
OK (1 test, 1 assertion)
```

`Greeter` 解析为 `#[Provider]` 声明的 `EnglishGreeter`。测试没有指定的类不会被收集，因此项目中别处的另一个 `Greeter` 提供者既不会生效，也不会冲突。

### 提供测试替身和注入的属性

`$entries` 把标识符映射到已经存在的服务，例如测试替身；容器保留它们，就像是它自己创建的一样，并把它们注入构造函数和 `#[Autowired]` 属性。不是类名或接口名的标识符可以保存任何值。类或接口标识符必须保存该类型的实例，否则 `create()` 会抛出 `SuperKernel\Di\Exception\ResolutionException`。

一个时钟接口，保存为 `src/Clock/Clock.php`：

```php
<?php

declare(strict_types=1);

namespace Src\Clock;

interface Clock
{
    public function now(): string;
}
```

一个带有构造函数依赖和注入属性的服务，保存为 `src/Greeting/Reception.php`：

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

提供一个时钟和一个值的测试，保存为 `tests/Unit/Greeting/ReceptionTest.php`：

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

`skernel test -- tests/Unit/Greeting/ReceptionTest.php` 以 `OK (1 test, 3 assertions)` 结尾。每次调用 `create()` 都返回一个新容器，它有自己的共享服务；它与应用的根容器或其他测试容器不共享任何东西。

### 为读取注解的代码收集注解

`TestContainer::collector($classes)` 只返回收集器，供通过 `AnnotationCollectorInterface` 读取注解而不解析服务的代码使用，例如路由表。

一个路由注解，保存为 `src/Routing/Route.php`：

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

使用它的类，保存为 `src/Invoice/InvoiceController.php`：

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

读取路由的测试，保存为 `tests/Unit/Routing/RouteTest.php`：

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

`skernel test -- tests/Unit/Routing/RouteTest.php` 以 `OK (1 test, 1 assertion)` 结尾：方法按名称排序，与恢复的构建中的顺序一致。

### 了解它收集什么

对每个指定的类，本包收集 `skernel build` 会记录的内容：

- 类自己的注解，然后是它自己声明的方法和属性的注解，每组按名称排序；继承的成员属于声明它的类，因此只有指定了那个类时才会被收集；
- 每个注解，以它的类、父类和接口作为它的类型，使 `getClassesWithAttributeAssignableTo()` 和 `getMethodsWithAttributeAssignableTo()` 能找到它；
- 这些类按名称排序，每个类只出现一次，放在一个名为 `test/classes` 的包记录中。

它不扫描任何目录、包或自动加载器；与构建不同，它不收集其他已安装包的类。没有 `SuperKernel\Contract\ReflectorInterface` 条目时，每个容器创建自己的反射器，并让 `SuperKernel\Reflector\Facade\ReflectorFacade` 调用它。

与构建的唯一区别在于如何对待无法收集的类：`skernel build` 跳过并打印它，而本包立即抛出异常，使测试在声明出错的地方失败。

## 错误

| 情形 | 异常与消息 |
| --- | --- |
| 指定的类不存在 | `ReflectionException`：`Class "<class>" does not exist` |
| 注解类不存在 | `ReflectionException`：`Class "<attribute>" does not exist` |
| PHP 无法实例化注解，例如注解用在它不允许的目标上 | PHP 的 `Error`，例如 `Attribute "<attribute>" cannot target class (allowed targets: method)` |
| 注解的构造函数抛出异常 | 原样传出该异常 |
| 注解无法序列化和恢复，例如持有闭包的注解 | `InvalidArgumentException`：`Attribute <attribute> must support trusted serialization and restoration.` |
| 类或接口条目保存了其他类型的值 | `SuperKernel\Di\Exception\ResolutionException`：`Container entry "<id>" resolved to <type> instead of an instance of <id>.` |

解析服务时抛出的是容器自己的异常，见 [`super-kernel/di`](di.md) 页面。

## 与其他包的关系

- [`super-kernel/di`](di.md) 提供容器；`TestContainer::create()` 就是 `new Container(TestContainer::collector($classes), $entries)`，容器自带内置的定义器、解析器和 `#[Autowired]` 处理器。
- [`super-kernel/annotator`](annotator.md) 提供收集器及其包记录；[`super-kernel/attribute`](attribute.md) 声明 `#[Provider]`、`#[FactoryProvider]` 和 `#[Autowired]`。
- 应用走另一条路：`skernel build` 收集整个项目及其包，`SuperKernel\Di\Provider\ContainerProvider` 从构建中恢复根容器。要让测试带着测试替身使用根容器的声明，请使用 `new Container($root->get(AnnotationCollectorInterface::class), $entries)`，见[自行创建容器](di.md#自行创建容器)。

## 不要这样做

**不要在生产环境中依赖本包。** 请用 `--dev` 安装它。应用的服务来自 `skernel build`，包在运行时从不需要测试容器。

**不要指望未指定的其他包的声明。** 测试容器只看到交给它的类。其他包通过注解提供的接口没有定义，因此 `get()` 会对它抛出容器的未找到异常；请指定那个包的类，或者通过 `$entries` 提供该服务。

**不要用它代替应用的 `skernel build`。** 它只反射指定的类，并且不跳过任何类，而应用的根容器恢复的是构建从每个包收集到的内容。请构建应用，并用测试容器测试选定的类。
