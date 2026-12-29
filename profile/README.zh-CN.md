<p align="right">
  <a href="README.md">English</a> | <strong>中文文档</strong>
</p>

<div align="center">

# SuperKernel

[![PHP](https://img.shields.io/badge/php-%3E%3D8.4.27%20%3C8.5-blue)](https://www.php.net/)
[![Swoole](https://img.shields.io/badge/swoole-%3E%3D6.2.3%20%3C6.3-green)](https://www.swoole.com/)
[![Platform](https://img.shields.io/badge/platform-linux-lightgrey.svg?logo=linux)](https://www.kernel.org)
[![License](https://img.shields.io/badge/license-MIT-orange)](https://github.com/super-kernel/.github/blob/main/LICENSE)
[![Code Style](https://img.shields.io/badge/code%20style-PSR--12-lightgrey)](https://www.php-fig.org/psr/psr-12/)

</div>

SuperKernel 是一个面向组件的 PHP 框架，用于常驻运行的 Swoole 应用。每个组件都是 `super-kernel/*` 下独立的 Composer 包，基于原生 PHP 注解（Attribute）、PSR-11 容器和标准 PSR 接口构建。

> [!NOTE]
> SuperKernel 处于候选发布（rc）阶段，尚未发布稳定版。各组件和 SKERNEL 以统一的版本号发布 `1.0.0-rc.N` 预发布版本。契约已冻结，`1.0.0` 之前只接受修复。每个仓库的 `main` 分支就是当前的开发线。

## 特性

- **Swoole 运行时**：基于 `ext-swoole` 的服务启动、主进程监管、注解驱动的 HTTP 服务、后台进程和连接池。
- **先构建，后运行**：SKERNEL 在构建项目时收集项目的包、类和注解，应用启动时只还原这些元数据，不再扫描。
- **依赖注入**：支持构造函数自动装配的 PSR-11 共享服务容器、类型化的延迟配置，以及严格类型的环境变量访问。
- **面向切面编程**：在源码转换和带哈希校验的文件代理之上，提供切面声明、方法织入、连接点和拦截器调度。
- **PSR 互操作**：PSR-3 日志、PSR-7 HTTP 消息、PSR-11 容器、PSR-14 事件，以及 PSR-15 请求处理器和中间件。
- **命令行**：基于 Symfony Console 的应用运行时，命令延迟注册。

## 环境要求

- PHP `>=8.4.27 <8.5`
- 基于 Swoole 的组件需要 `ext-swoole >=6.2.3 <6.3`：`http-server`、`mysql`、`mysql-migration`、`pool`、`process`、`redis`、`server`、`skeleton` 和 `swoole`
- `mysql` 需要 `ext-pdo` 和 `ext-pdo_mysql`
- `redis` 需要 `ext-redis >=6.3.0 <6.4`
- Linux；部分组件还需要 `ext-pcntl`、`ext-posix` 或 `ext-sockets`。确切要求以各仓库的 `composer.json` 为准。

## 文档

[开发者文档](https://github.com/super-kernel/.github/blob/main/README.zh-CN.md)包含入门指南、构建与构建元数据指南，以及每个组件一页、带完整示例的说明。其中的[组件清单](https://github.com/super-kernel/.github/blob/main/README.zh-CN.md#组件)按分类列出全部组件，并给出各自的仓库和文档页。

## 工具

SuperKernel 的工具位于 [super-kernel-tools](https://github.com/super-kernel-tools) 组织。

| 工具 | 说明 |
| --- | --- |
| [skernel](https://github.com/super-kernel-tools/skernel) | SuperKernel 应用的命令行项目工具，用于创建、运行、构建和打包项目。以独立的二进制文件通过 [GitHub Releases](https://github.com/super-kernel-tools/skernel/releases) 发布，支持 Linux 和 macOS，并为 Linux 提供 `.deb` 和 `.rpm` 安装包；也可以通过 SKERNEL 的 Homebrew tap [super-kernel-tools/homebrew-tap](https://github.com/super-kernel-tools/homebrew-tap) 在 macOS 和 Linux 上安装：`brew install super-kernel-tools/tap/skernel`。不需要 PHP。 |

## 仓库说明

每个组件都作为独立仓库发布在这里，工具则发布在 [super-kernel-tools](https://github.com/super-kernel-tools) 组织。这里没有对应当前组件的仓库已归档。

## 许可证

所有组件和工具都以 [MIT 许可证](https://github.com/super-kernel/.github/blob/main/LICENSE) 发布。AOP 和 Mimic 另附 `NOTICE` 文件，说明其源码来源。
