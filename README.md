<p align="right">
  <strong>English</strong> | <a href="README.zh-CN.md">中文文档</a>
</p>

<div align="center">

# SuperKernel documentation

[![PHP](https://img.shields.io/badge/php-%3E%3D8.4.27%20%3C8.5-blue)](https://www.php.net/)
[![Swoole](https://img.shields.io/badge/swoole-%3E%3D6.2.3%20%3C6.3-green)](https://www.swoole.com/)
[![Platform](https://img.shields.io/badge/platform-linux-lightgrey.svg?logo=linux)](https://www.kernel.org)
[![License](https://img.shields.io/badge/license-MIT-orange)](https://github.com/super-kernel/.github/blob/main/LICENSE)
[![Code Style](https://img.shields.io/badge/code%20style-PSR--12-lightgrey)](https://www.php-fig.org/psr/psr-12/)

</div>

This is the developer documentation of SuperKernel, a component-oriented PHP framework for long-running Swoole applications, and of SKERNEL, its command-line tool. The [organization profile](https://github.com/super-kernel) introduces the framework, with its highlights and its requirements.

## How to read this documentation

- New to SuperKernel: follow [Getting started](docs/en/guides/getting-started.md) from installing SKERNEL to a running application.
- Before deploying or packaging: read [Building and metadata](docs/en/guides/building-and-metadata.md), which explains what `skernel build` generates and when it must run again.
- Working with one package: open its page below. Every page has the same parts: the package's purpose, its capabilities with complete examples, its relation to other packages, and, where misuse is costly, what not to do.
- Each repository's README is a short entry point with installation, a quick start, and the package's public surface; it links back to the package's page here.

Examples use the layout of a project created from `super-kernel/skeleton`: application classes under `src/` in the `Src\` namespace, and scripts under `bin/`.

## Guides

- [Getting started](docs/en/guides/getting-started.md): install SKERNEL, create a project, run it, change it, build it, and package it.
- [Building and metadata](docs/en/guides/building-and-metadata.md): what `skernel build` generates, why an application does not scan at start, and how a missing or outdated build is reported.

## Components

Each row leads to a component's page in this documentation and to its repository.

### Application

| Component | Repository | Purpose |
| --- | --- | --- |
| [framework](docs/en/components/framework.md) | [super-kernel/framework](https://github.com/super-kernel/framework) | The Symfony Console application runtime and its PSR-14 dispatcher adaptation. |
| [context](docs/en/components/context.md) | [super-kernel/context](https://github.com/super-kernel/context) | The process's application container and transparent execution-scope context. |
| [command](docs/en/components/command.md) | [super-kernel/command](https://github.com/super-kernel/command) | Lazy registration of Symfony Console commands. |
| [event](docs/en/components/event.md) | [super-kernel/event](https://github.com/super-kernel/event) | The application lifecycle events published at start and at build time. |
| [event-dispatcher](docs/en/components/event-dispatcher.md) | [super-kernel/event-dispatcher](https://github.com/super-kernel/event-dispatcher) | PSR-14 event dispatching with listeners discovered from Attributes. |
| [exception-dispatcher](docs/en/components/exception-dispatcher.md) | [super-kernel/exception-dispatcher](https://github.com/super-kernel/exception-dispatcher) | Exception handlers discovered from Attributes and dispatch to them. |

### Container

| Component | Repository | Purpose |
| --- | --- | --- |
| [di](docs/en/components/di.md) | [super-kernel/di](https://github.com/super-kernel/di) | The PSR-11 container that creates, injects, and shares the services classes declare with Attributes. |
| [testing](docs/en/components/testing.md) | [super-kernel/testing](https://github.com/super-kernel/testing) | Containers built from chosen classes, for testing applications and packages without `skernel build`. |
| [config](docs/en/components/config.md) | [super-kernel/config](https://github.com/super-kernel/config) | A registry of typed, lazily loaded configuration sources. |
| [environment](docs/en/components/environment.md) | [super-kernel/environment](https://github.com/super-kernel/environment) | Ordered external property sources and strictly typed environment access. |
| [contract](docs/en/components/contract.md) | [super-kernel/contract](https://github.com/super-kernel/contract) | The shared interfaces of applications, infrastructure, reflection, and events. |
| [support](docs/en/components/support.md) | [super-kernel/support](https://github.com/super-kernel/support) | Dependency-free helpers for short-lived instances that the caller owns. |

### Attributes

| Component | Repository | Purpose |
| --- | --- | --- |
| [attribute](docs/en/components/attribute.md) | [super-kernel/attribute](https://github.com/super-kernel/attribute) | The native PHP Attributes for configuration, dependency injection, events, and integrations. |
| [annotator](docs/en/components/annotator.md) | [super-kernel/annotator](https://github.com/super-kernel/annotator) | Restoration and lookup of the Attribute records that `skernel build` generates. |
| [reflector](docs/en/components/reflector.md) | [super-kernel/reflector](https://github.com/super-kernel/reflector) | A process-local cached reflection service. |
| [metadata](docs/en/components/metadata.md) | [super-kernel/metadata](https://github.com/super-kernel/metadata) | Read-only restoration of the package metadata that `skernel build` generates. |
| [autoloader](docs/en/components/autoloader.md) | [super-kernel/autoloader](https://github.com/super-kernel/autoloader) | Class-map autoloading and interception, created by a factory. |
| [composer-source-reference-plugin](docs/en/components/composer-source-reference-plugin.md) | [super-kernel/composer-source-reference-plugin](https://github.com/super-kernel/composer-source-reference-plugin) | Deterministic source references for Composer path packages. |

### AOP

| Component | Repository | Purpose |
| --- | --- | --- |
| [aop](docs/en/components/aop.md) | [super-kernel/aop](https://github.com/super-kernel/aop) | Aspect declarations, method weaving, join points, and interceptor dispatch. |
| [mimic](docs/en/components/mimic.md) | [super-kernel/mimic](https://github.com/super-kernel/mimic) | Source transformation with hash-validated file proxies and a stream fallback. |

### Swoole

| Component | Repository | Purpose |
| --- | --- | --- |
| [server](docs/en/components/server.md) | [super-kernel/server](https://github.com/super-kernel/server) | Creation and startup of the configured Swoole server, events for its creation and callbacks, and user processes. |
| [swoole](docs/en/components/swoole.md) | [super-kernel/swoole](https://github.com/super-kernel/swoole) | The `swoole:start` command and main process supervision. |
| [http-server](docs/en/components/http-server.md) | [super-kernel/http-server](https://github.com/super-kernel/http-server) | HTTP routing and middleware declared with Attributes, served by Swoole. |
| [http-message](docs/en/components/http-message.md) | [super-kernel/http-message](https://github.com/super-kernel/http-message) | PSR-7 messages and scoped access to the current HTTP message. |
| [process](docs/en/components/process.md) | [super-kernel/process](https://github.com/super-kernel/process) | Supervised background processes and direct inter-process communication. |
| [pool](docs/en/components/pool.md) | [super-kernel/pool](https://github.com/super-kernel/pool) | Connection pools coordinated across coroutines, processes, and threads. |

### Integrations

| Component | Repository | Purpose |
| --- | --- | --- |
| [logger](docs/en/components/logger.md) | [super-kernel/logger](https://github.com/super-kernel/logger) | PSR-3 logger factories backed by Monolog, and named stdout logging. |
| [mysql](docs/en/components/mysql.md) | [super-kernel/mysql](https://github.com/super-kernel/mysql) | MySQL integration, with SQL and a query builder. |
| [mysql-migration](docs/en/components/mysql-migration.md) | [super-kernel/mysql-migration](https://github.com/super-kernel/mysql-migration) | MySQL schema migrations through console commands. |
| [orm](docs/en/components/orm.md) | [super-kernel/orm](https://github.com/super-kernel/orm) | Entities mapped to database tables, on MySQL. |
| [redis](docs/en/components/redis.md) | [super-kernel/redis](https://github.com/super-kernel/redis) | Redis integration. |
| [filesystem](docs/en/components/filesystem.md) | [super-kernel/filesystem](https://github.com/super-kernel/filesystem) | Readable filesystem resources with a safe lifecycle. |

## Project template and tool

- [skeleton](https://github.com/super-kernel/skeleton): the project template that `skernel new` creates an application from; [Getting started](docs/en/guides/getting-started.md) walks through it.
- [SKERNEL](https://github.com/super-kernel-tools/skernel): the command-line tool that the guides use; its README documents its installation, every command, the configuration file, and the managed PHP.

## License

SuperKernel is released under the [MIT License](https://github.com/super-kernel/.github/blob/main/LICENSE).
