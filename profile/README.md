<p align="right">
  <strong>English</strong> | <a href="README.zh-CN.md">中文文档</a>
</p>

<div align="center">

# SuperKernel

[![PHP](https://img.shields.io/badge/php-%3E%3D8.4.27%20%3C8.5-blue)](https://www.php.net/)
[![Swoole](https://img.shields.io/badge/swoole-%3E%3D6.2.3%20%3C6.3-green)](https://www.swoole.com/)
[![Platform](https://img.shields.io/badge/platform-linux-lightgrey.svg?logo=linux)](https://www.kernel.org)
[![License](https://img.shields.io/badge/license-MIT-orange)](https://github.com/super-kernel/.github/blob/main/LICENSE)
[![Code Style](https://img.shields.io/badge/code%20style-PSR--12-lightgrey)](https://www.php-fig.org/psr/psr-12/)

</div>

SuperKernel is a component-oriented PHP framework for long-running Swoole applications. Each component is an independent Composer package under `super-kernel/*`, built on native PHP attributes, a PSR-11 container, and standard PSR interfaces.

> [!NOTE]
> SuperKernel is in its release candidate stage and has no stable release yet. The components and SKERNEL are released together under one version number as `1.0.0-rc.N` pre-releases. The contracts are frozen; only fixes land before `1.0.0`. Each repository's `main` branch is the current development line.

## Highlights

- **Swoole runtime**: server startup, main-process supervision, attribute-driven HTTP serving, background processes, and connection pools on `ext-swoole`.
- **Build before run**: SKERNEL collects a project's packages, classes, and attributes when it builds the project, and the application restores that metadata at start instead of scanning.
- **Dependency injection**: a PSR-11 shared-service container with constructor autowiring, typed lazy configuration, and strict typed environment access.
- **Aspect-oriented programming**: aspect declarations, method weaving, join points, and interceptor dispatch on top of source transformation with hash-validated file proxies.
- **PSR interoperability**: PSR-3 logging, PSR-7 HTTP messages, PSR-11 containers, PSR-14 events, and PSR-15 request handlers and middleware.
- **Console**: a Symfony Console application runtime with lazy command registration.

## Requirements

- PHP `>=8.4.27 <8.5`
- `ext-swoole >=6.2.3 <6.3` for the Swoole-based components: `http-server`, `mysql`, `mysql-migration`, `pool`, `process`, `redis`, `server`, `skeleton`, and `swoole`
- `ext-pdo` and `ext-pdo_mysql` for `mysql`
- `ext-redis >=6.3.0 <6.4` for `redis`
- Linux; some components also require `ext-pcntl`, `ext-posix`, or `ext-sockets`. Each repository's `composer.json` lists its exact requirements.

## Documentation

The [developer documentation](https://github.com/super-kernel/.github/blob/main/README.md) has a getting-started guide, a guide to building and build metadata, and one page per component with complete examples. Its [list of components](https://github.com/super-kernel/.github/blob/main/README.md#components) names every component by area, with its repository and its page.

## Tools

SuperKernel's tools live in the [super-kernel-tools](https://github.com/super-kernel-tools) organization.

| Tool | Description |
| --- | --- |
| [skernel](https://github.com/super-kernel-tools/skernel) | Command-line project tool for SuperKernel applications: it creates, runs, builds, and packages a project. Published as a standalone binary through [GitHub Releases](https://github.com/super-kernel-tools/skernel/releases) for Linux and macOS, with `.deb` and `.rpm` packages for Linux, and through its Homebrew tap [super-kernel-tools/homebrew-tap](https://github.com/super-kernel-tools/homebrew-tap) for macOS and Linux: `brew install super-kernel-tools/tap/skernel`; it needs no PHP. |

## Repositories

Each component is published here as an individual repository, and each tool in the [super-kernel-tools](https://github.com/super-kernel-tools) organization. Repositories here without a current component are archived.

## License

Every component and tool is released under the [MIT License](https://github.com/super-kernel/.github/blob/main/LICENSE). AOP and Mimic also include a `NOTICE` file with their source attribution.
