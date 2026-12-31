<p align="right">
  <a href="README.md">English</a> | <strong>中文文档</strong>
</p>

<div align="center">

# SuperKernel 文档

[![PHP](https://img.shields.io/badge/php-%3E%3D8.4.27%20%3C8.5-blue)](https://www.php.net/)
[![Swoole](https://img.shields.io/badge/swoole-%3E%3D6.2.3%20%3C6.3-green)](https://www.swoole.com/)
[![Platform](https://img.shields.io/badge/platform-linux-lightgrey.svg?logo=linux)](https://www.kernel.org)
[![License](https://img.shields.io/badge/license-MIT-orange)](https://github.com/super-kernel/.github/blob/main/LICENSE)
[![Code Style](https://img.shields.io/badge/code%20style-PSR--12-lightgrey)](https://www.php-fig.org/psr/psr-12/)

</div>

这里是 SuperKernel 及其命令行工具 SKERNEL 的开发者文档。SuperKernel 是一个面向长期运行的 Swoole 应用、以组件为中心的 PHP 框架。[组织主页](https://github.com/super-kernel/.github/blob/main/profile/README.zh-CN.md)介绍框架本身，包括它的特性和环境要求。

## 如何阅读本文档

- 初次接触 SuperKernel：按照[快速入门](docs/zh-CN/guides/getting-started.md)从安装 SKERNEL 一直走到运行中的应用。
- 部署或打包之前：阅读[构建与元数据](docs/zh-CN/guides/building-and-metadata.md)，它说明 `skernel build` 生成什么以及何时必须重新运行。
- 使用某一个包：打开下面它的页面。每个页面都有相同的组成部分：包的用途、带完整示例的各项能力、与其他包的关系，以及在误用代价较高时列出的不要这样做的事情。
- 每个仓库的 README 都是一个简短的入口，包含安装、快速开始和包的公开接口；它会链接回这里的包页面。

示例使用由 `super-kernel/skeleton` 创建的项目的布局：应用类位于 `src/` 下的 `Src\` 命名空间中，脚本位于 `bin/` 下。

## 指南

- [快速入门](docs/zh-CN/guides/getting-started.md)：安装 SKERNEL，创建项目，运行、修改、构建并打包它。
- [构建与元数据](docs/zh-CN/guides/building-and-metadata.md)：`skernel build` 生成什么，为什么应用启动时不扫描，以及缺失或过期的构建如何报告。

## 组件

每一行分别链接到该组件在本文档中的页面和它的仓库。

### 应用

| 组件 | 仓库 | 用途 |
| --- | --- | --- |
| [framework](docs/zh-CN/components/framework.md) | [super-kernel/framework](https://github.com/super-kernel/framework) | Symfony Console 应用运行时及其 PSR-14 分发器适配。 |
| [context](docs/zh-CN/components/context.md) | [super-kernel/context](https://github.com/super-kernel/context) | 进程的应用容器和透明的执行作用域上下文。 |
| [command](docs/zh-CN/components/command.md) | [super-kernel/command](https://github.com/super-kernel/command) | Symfony Console 命令的延迟注册。 |
| [event](docs/zh-CN/components/event.md) | [super-kernel/event](https://github.com/super-kernel/event) | 在启动时和构建时发布的应用生命周期事件。 |
| [event-dispatcher](docs/zh-CN/components/event-dispatcher.md) | [super-kernel/event-dispatcher](https://github.com/super-kernel/event-dispatcher) | PSR-14 事件分发，监听器通过注解发现。 |
| [exception-dispatcher](docs/zh-CN/components/exception-dispatcher.md) | [super-kernel/exception-dispatcher](https://github.com/super-kernel/exception-dispatcher) | 通过注解发现异常处理器并向其分发。 |

### 容器

| 组件 | 仓库 | 用途 |
| --- | --- | --- |
| [di](docs/zh-CN/components/di.md) | [super-kernel/di](https://github.com/super-kernel/di) | PSR-11 容器，创建、注入并共享类用注解声明的服务。 |
| [testing](docs/zh-CN/components/testing.md) | [super-kernel/testing](https://github.com/super-kernel/testing) | 根据选定的类构建容器，用于在不运行 `skernel build` 的情况下测试应用和包。 |
| [config](docs/zh-CN/components/config.md) | [super-kernel/config](https://github.com/super-kernel/config) | 带类型、延迟加载的配置源注册表。 |
| [environment](docs/zh-CN/components/environment.md) | [super-kernel/environment](https://github.com/super-kernel/environment) | 有序的外部属性源和严格类型化的环境访问。 |
| [contract](docs/zh-CN/components/contract.md) | [super-kernel/contract](https://github.com/super-kernel/contract) | 应用、基础设施、反射和事件的共享接口。 |
| [support](docs/zh-CN/components/support.md) | [super-kernel/support](https://github.com/super-kernel/support) | 无依赖的辅助函数，用于调用方持有的短生命周期实例。 |

### 注解

| 组件 | 仓库 | 用途 |
| --- | --- | --- |
| [attribute](docs/zh-CN/components/attribute.md) | [super-kernel/attribute](https://github.com/super-kernel/attribute) | 用于配置、依赖注入、事件和集成的原生 PHP 注解。 |
| [annotator](docs/zh-CN/components/annotator.md) | [super-kernel/annotator](https://github.com/super-kernel/annotator) | 恢复并查询 `skernel build` 生成的注解记录。 |
| [reflector](docs/zh-CN/components/reflector.md) | [super-kernel/reflector](https://github.com/super-kernel/reflector) | 进程内带缓存的反射服务。 |
| [metadata](docs/zh-CN/components/metadata.md) | [super-kernel/metadata](https://github.com/super-kernel/metadata) | 只读地恢复 `skernel build` 生成的包元数据。 |
| [autoloader](docs/zh-CN/components/autoloader.md) | [super-kernel/autoloader](https://github.com/super-kernel/autoloader) | 由工厂创建的类映射自动加载与拦截。 |
| [composer-source-reference-plugin](docs/zh-CN/components/composer-source-reference-plugin.md) | [super-kernel/composer-source-reference-plugin](https://github.com/super-kernel/composer-source-reference-plugin) | 为 Composer 路径包提供确定的源引用。 |

### AOP

| 组件 | 仓库 | 用途 |
| --- | --- | --- |
| [aop](docs/zh-CN/components/aop.md) | [super-kernel/aop](https://github.com/super-kernel/aop) | 切面声明、方法织入、连接点和拦截器分发。 |
| [mimic](docs/zh-CN/components/mimic.md) | [super-kernel/mimic](https://github.com/super-kernel/mimic) | 源码转换，带哈希校验的文件代理和流回退。 |

### Swoole

| 组件 | 仓库 | 用途 |
| --- | --- | --- |
| [server](docs/zh-CN/components/server.md) | [super-kernel/server](https://github.com/super-kernel/server) | 所配置的 Swoole 服务器的创建和启动、其创建和回调的事件，以及用户进程。 |
| [swoole](docs/zh-CN/components/swoole.md) | [super-kernel/swoole](https://github.com/super-kernel/swoole) | `swoole:start` 命令和主进程监管。 |
| [http-server](docs/zh-CN/components/http-server.md) | [super-kernel/http-server](https://github.com/super-kernel/http-server) | 用注解声明、由 Swoole 提供服务的 HTTP 路由和中间件。 |
| [http-message](docs/zh-CN/components/http-message.md) | [super-kernel/http-message](https://github.com/super-kernel/http-message) | PSR-7 消息以及对当前 HTTP 消息的作用域访问。 |
| [process](docs/zh-CN/components/process.md) | [super-kernel/process](https://github.com/super-kernel/process) | 受监管的后台进程和直接的进程间通信。 |
| [pool](docs/zh-CN/components/pool.md) | [super-kernel/pool](https://github.com/super-kernel/pool) | 在协程、进程和线程之间协调的连接池。 |

### 集成

| 组件 | 仓库 | 用途 |
| --- | --- | --- |
| [logger](docs/zh-CN/components/logger.md) | [super-kernel/logger](https://github.com/super-kernel/logger) | 基于 Monolog 的 PSR-3 日志器工厂，以及具名的标准输出日志。 |
| [mysql](docs/zh-CN/components/mysql.md) | [super-kernel/mysql](https://github.com/super-kernel/mysql) | MySQL 集成，支持 SQL 与查询构造器。 |
| [mysql-migration](docs/zh-CN/components/mysql-migration.md) | [super-kernel/mysql-migration](https://github.com/super-kernel/mysql-migration) | 通过控制台命令执行的 MySQL 数据库结构迁移。 |
| [orm](docs/zh-CN/components/orm.md) | [super-kernel/orm](https://github.com/super-kernel/orm) | 映射到数据表的实体，基于 MySQL。 |
| [redis](docs/zh-CN/components/redis.md) | [super-kernel/redis](https://github.com/super-kernel/redis) | Redis 集成。 |
| [filesystem](docs/zh-CN/components/filesystem.md) | [super-kernel/filesystem](https://github.com/super-kernel/filesystem) | 生命周期安全的可读文件系统资源。 |

## 项目模板与工具

- [skeleton](https://github.com/super-kernel/skeleton)：`skernel new` 用来创建应用的项目模板；[快速入门](docs/zh-CN/guides/getting-started.md)会逐步介绍它。
- [SKERNEL](https://github.com/super-kernel-tools/skernel)：各篇指南使用的命令行工具；它的 README 说明如何安装、每一条命令、配置文件以及受管 PHP。

## 许可证

SuperKernel 基于 [MIT 许可证](https://github.com/super-kernel/.github/blob/main/LICENSE)发布。
