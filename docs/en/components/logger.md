<p align="right">
  <strong>English</strong> | <a href="../../zh-CN/components/logger.md">中文文档</a>
</p>

# SuperKernel Logger

Package: [`super-kernel/logger`](https://github.com/super-kernel/logger) · [Packagist](https://packagist.org/packages/super-kernel/logger) · [Documentation index](../../../README.md)

## Purpose

`super-kernel/logger` decides where SuperKernel's own log records go and gives applications a short way to create Monolog loggers. The container provides `SuperKernel\Contract\StdoutLoggerInterface`, a PSR-3 logger that writes readable lines to the standard output; SuperKernel's packages, including the exception fallback of `super-kernel/exception-dispatcher`, write through it. `LoggerFactory` creates further loggers for the streams an application chooses.

Which logger an application uses for its own records, and how it is configured per deployment, stays with the application: the package does not bind `Psr\Log\LoggerInterface`.

## Capabilities

### Write to the standard output logger

Receive `StdoutLoggerInterface` through a constructor and call any PSR-3 method. The default service writes on the `super-kernel` channel to `php://stdout`, keeps `INFO` and above, and formats each record with `ConsoleFormatter`. Records reach Monolog unchanged, and the caller chooses the level.

Exception records use the same service: the caller picks the error level and formats the throwable, and there is no separate exception logger, channel, or standard error stream.

A service that logs, saved as `src/Billing/InvoiceImporter.php`:

```php
<?php

declare(strict_types=1);

namespace Src\Billing;

use SuperKernel\Contract\StdoutLoggerInterface;

final readonly class InvoiceImporter
{
    public function __construct(private StdoutLoggerInterface $logger)
    {
    }

    public function import(string $invoiceNumber): void
    {
        $this->logger->debug("Reading invoice {$invoiceNumber}.");
        $this->logger->info("Invoice {$invoiceNumber} imported.");
    }
}
```

A script that uses it, saved as `bin/import.php`:

```php
<?php

declare(strict_types=1);

use Src\Billing\InvoiceImporter;
use SuperKernel\Context\ApplicationContext;

require dirname(__DIR__) . '/vendor/autoload.php';

ApplicationContext::getContainer()->get(InvoiceImporter::class)->import('INV-1001');
```

Build the project and run the script:

```bash
skernel build
skernel php bin/import.php
```

It prints a line such as:

```text
2026-11-10T10:56:25.283+00:00 [INFO] Invoice INV-1001 imported.
```

The `DEBUG` record is below the threshold and is not written.

### Read the console format

`SuperKernel\Logger\Formatter\ConsoleFormatter` writes one line per record: a sortable ISO 8601 timestamp with milliseconds and offset, the PSR-3 level in square brackets, exactly one space, and the message, followed by one newline. It omits PSR-3 context and extra data, except the diagnostic fields described below, and has no channel, process, or thread column. The layout is inspired by Spring Boot's console output:

```text
2026-08-18T03:05:46.007+00:00 [NOTICE] Swoole main server started in base mode.
2026-08-18T03:05:46.008+00:00 [INFO] Swoole listener "http" started on 127.0.0.1:9501 (http).
```

The message is written as given. Placeholders such as `{workerId}` are not replaced from the context, so build the sentence you want to show before you log it, or replace the logger with one that adds Monolog's `PsrLogMessageProcessor`, as described below. Structured output belongs on a logger of its own with another formatter, such as one created by `LoggerFactory` without a formatter.

`new ConsoleFormatter()` writes plain text. `new ConsoleFormatter(decorated: true)` adds ANSI colors: the timestamp and the diagnostic fields are faint, error levels and above are red, `WARNING` is yellow, `NOTICE` is cyan, and `INFO` and `DEBUG` are green; messages are never colored. `isDecorated()` reports the choice. The standard output logger decorates only when the standard output is an interactive terminal, `NO_COLOR` is not set, and `TERM` is not `dumb`, so redirected output stays plain.

### See which work wrote a record

Every logger that `LoggerFactory` creates, the standard output logger included, has `SuperKernel\Logger\Processor\DiagnosticContextProcessor`. It adds the fields of [`SuperKernel\Context\DiagnosticContext`](context.md) for the current coroutine to the record's extra data, under `SuperKernel\Logger\Constants\RecordExtraName::DiagnosticContext` (`diagnostic_context`), and `ConsoleFormatter` writes them after the first line of the message as `name=value` pairs. `super-kernel/http-server` sets `http.request.method` and `url.path` for every request, so every record written while a request is handled names it:

```text
2026-08-18T03:05:47.120+00:00 [WARNING] 404 Not Found http.request.method=GET url.path=/missing
2026-08-18T03:05:47.310+00:00 [ERROR] RuntimeException: Order 42 could not be loaded. in /app/src/Controller/OrderController.php:31 http.request.method=GET url.path=/orders/42
Stack trace:
#0 /app/vendor/super-kernel/http-server/src/Routing/RouteDispatcher.php(71): Src\Controller\OrderController->show()
```

The fields follow the first line, so they stay above a stack trace. A value that is empty or contains whitespace, a quote, an equals sign, a backslash, or a control character is quoted and escaped, as in `note="two words"`. A record written without fields is unchanged. Add fields of your own with `DiagnosticContext::set()`; a formatter of your own finds them in the extra data named by `RecordExtraName::DiagnosticContext`.

### Create a logger

`SuperKernel\Logger\Factory\LoggerFactory::create()` returns a `Psr\Log\LoggerInterface` backed by a synchronous Monolog logger with one stream handler and the diagnostic processor:

- `channel` and `stream` are required; the stream is a path or a PHP stream such as `php://stderr`;
- `minimumLevel` is a PSR-3 level, `LogLevel::INFO` by default; an unknown level raises `Psr\Log\InvalidArgumentException`;
- `formatter` is an optional Monolog formatter; without one, Monolog's default line format is used;
- `processors` is an optional list of `Monolog\Processor\ProcessorInterface`, which run in order after the diagnostic processor; anything else raises `Psr\Log\InvalidArgumentException`, such as `The logger processor at index 0 must implement Monolog\Processor\ProcessorInterface; received stdClass.`

Every call creates a new logger; keeping one is the container's job. Monolog opens the stream when the first record is written, so a stream that cannot be opened or written fails then, with Monolog's exception. The factory does not read environment files, redact sensitive context, rotate files, buffer records, send records to remote services, or deliver them asynchronously or coroutine-safely; the service that uses the factory decides those policies.

The package binds no `Psr\Log\LoggerInterface`. An application that wants one declares it, for example with a factory.

A provider of the application's `LoggerInterface`, saved as `src/Logger/AuditLoggerProvider.php`:

```php
<?php

declare(strict_types=1);

namespace Src\Logger;

use Psr\Log\LoggerInterface;
use Psr\Log\LogLevel;
use SuperKernel\Attribute\FactoryProvider;
use SuperKernel\Contract\BasePathInterface;
use SuperKernel\Logger\Factory\LoggerFactory;

#[FactoryProvider(LoggerInterface::class)]
final readonly class AuditLoggerProvider
{
    public function __invoke(LoggerFactory $factory, BasePathInterface $basePath): LoggerInterface
    {
        return $factory->create(
            channel: 'audit',
            stream: $basePath . '/audit.log',
            minimumLevel: LogLevel::WARNING,
        );
    }
}
```

A script that writes to it, saved as `bin/audit.php`:

```php
<?php

declare(strict_types=1);

use Psr\Log\LoggerInterface;
use SuperKernel\Context\ApplicationContext;

require dirname(__DIR__) . '/vendor/autoload.php';

$audit = ApplicationContext::getContainer()->get(LoggerInterface::class);

$audit->info('Invoice INV-1001 viewed.');
$audit->warning('Invoice INV-1001 deleted.', ['user' => 'ada']);
```

Build the project and run the script:

```bash
skernel build
skernel php bin/audit.php
```

It prints nothing; `audit.log` in the project directory then holds one line such as:

```text
[2026-11-10T10:56:25.306140+00:00] audit.WARNING: Invoice INV-1001 deleted. {"user":"ada"} []
```

### Replace the standard output logger

Every SuperKernel package writes through the registered `StdoutLoggerInterface`, so a replacement sets the threshold, format, and stream of all of their records, and of the application's records that use the same service. Declare the replacement as a class with `#[Provider(StdoutLoggerInterface::class)]`; the package's own `#[FactoryProvider]` then stays unused. Do not declare a second `#[FactoryProvider]` for the interface: two factories for one identifier conflict. Inject configuration or environment services into the replacement when the level or stream depends on the deployment.

A replacement that writes `WARNING` and above to the standard error, saved as `src/Logger/AppLogger.php`:

```php
<?php

declare(strict_types=1);

namespace Src\Logger;

use Psr\Log\LoggerInterface;
use Psr\Log\LoggerTrait;
use Psr\Log\LogLevel;
use Stringable;
use SuperKernel\Attribute\Provider;
use SuperKernel\Contract\StdoutLoggerInterface;
use SuperKernel\Logger\Factory\LoggerFactory;
use SuperKernel\Logger\Formatter\ConsoleFormatter;

#[Provider(StdoutLoggerInterface::class)]
final readonly class AppLogger implements StdoutLoggerInterface
{
    use LoggerTrait;

    private LoggerInterface $logger;

    public function __construct(LoggerFactory $factory)
    {
        $this->logger = $factory->create(
            channel: 'application',
            stream: 'php://stderr',
            minimumLevel: LogLevel::WARNING,
            formatter: new ConsoleFormatter(),
        );
    }

    public function log(mixed $level, string|Stringable $message, array $context = []): void
    {
        $this->logger->log($level, $message, $context);
    }
}
```

Build the project and run the import script again:

```bash
skernel build
skernel php bin/import.php
```

It prints nothing: the `INFO` record is below the replacement's threshold. A `WARNING` record would appear on the standard error. To keep the default threshold and destination, use `LogLevel::INFO` and `php://stdout`.

To replace placeholders from the context, pass Monolog's `PsrLogMessageProcessor` as a processor of the replacement, `processors: [new PsrLogMessageProcessor()]`, with `use Monolog\Processor\PsrLogMessageProcessor;`. `$logger->info('User {id} signed in', ['id' => 42])` then writes `User 42 signed in`.

### Keep machine-readable output clean

The default logger writes to the standard output, so its lines can appear before or between a command's own output. When the standard output must be a machine-readable protocol, replace the logger with one that writes to `php://stderr` or a file, as above. There is no command-specific switch; the replacement applies to every record of the process.

## Relation to other packages

- [`super-kernel/contract`](contract.md) declares `StdoutLoggerInterface`; every package that logs depends on that interface, not on this package.
- [`super-kernel/exception-dispatcher`](exception-dispatcher.md) writes the exceptions that no handler takes, and handler failures, through the standard output logger.
- [`super-kernel/context`](context.md) keeps the diagnostic fields that the records show, and [`super-kernel/http-server`](http-server.md) sets `http.request.method` and `url.path` for each request.
- [`super-kernel/di`](di.md) creates the logger and keeps it; [`super-kernel/attribute`](attribute.md) declares the `#[Provider]` and `#[FactoryProvider]` used to replace or add loggers.
- Monolog provides the loggers, handlers, and formatters.

## What not to do

**Do not replace the standard output logger with a `#[FactoryProvider]`.** The package already declares one for `StdoutLoggerInterface`, so a second one makes every container lookup that needs a new definition fail with `Factory provider for SuperKernel\Contract\StdoutLoggerInterface is declared by both <class> and <class>.` Use `#[Provider(StdoutLoggerInterface::class)]` on the replacement class.

**Do not put secrets or personal data into diagnostic fields.** Unlike PSR-3 context, the fields appear in every record of the work that set them. Name the work, such as a job or a tenant, and leave its data out.

**Do not rely on placeholders in the console format.** `$logger->warning('Worker {workerId} stopped.', ['workerId' => 7])` prints `Worker {workerId} stopped.` literally, and the context is not shown. Put the values into the message, or replace the logger with one that adds `PsrLogMessageProcessor`.
