<p align="right">
  <a href="../../en/guides/getting-started.md">English</a> | <strong>中文文档</strong>
</p>

# 快速入门

本指南带你从安装 SKERNEL 走到一个运行中的 SuperKernel 应用，然后修改、构建并打包它。[文档索引](../../../README.zh-CN.md)

## 开始之前

- 一台 Linux 或 macOS 机器。
- 网络访问。用预构建的零件链接受管 PHP 只需要联网，你的机器上除 SKERNEL 之外不需要任何程序。SKERNEL 按 php.ini、`SSL_CERT_FILE` 或 `SSL_CERT_DIR`、或系统的 CA 证书校验它的下载，系统没有任何 CA 证书时按它自带的 Mozilla 根证书校验；在 macOS 上，它从一个文件读取系统的 CA 证书，通常是 `/etc/ssl/cert.pem`，而不读取钥匙串。没有预构建零件可用的受管 PHP 会在你的机器上构建，这需要构建工具：C 编译器、`perl`、`re2c`、`autoconf`、`automake`、`cmake`、`libtool` 和 `gettext`；零件仓库不提供的扩展（例如 `snmp`）还需要 `curl`，static-php-cli 用它下载这个扩展的源码。SKERNEL 从不安装系统软件包；构建失败时，输出会指出缺少什么。
- 不需要其他东西。SKERNEL 自带 Composer 2：你的机器上没有 Composer 时 `skernel new` 会使用它，修改依赖时 `skernel composer` 也使用它，因此你既不需要 Composer，也不需要 PHP。

SKERNEL 用它自己的静态 PHP（受管 PHP）来构建、运行和打包项目，而不是使用系统上的 PHP。**在一台机器上，第一个需要受管 PHP 的命令会从零件仓库 [super-kernel-tools/parts](https://github.com/super-kernel-tools/parts) 下载预构建的零件，再用 [Zig](https://ziglang.org) 把它们链接成受管 PHP；Zig 由 SKERNEL 在这台机器上第一次链接时从同一个零件仓库下载，只下载一次。** 如果零件仓库没有项目的 PHP 版本的零件，或者没有项目所需版本的某个扩展的零件，或者无法访问，受管 PHP 就改为从源码构建，这需要一段时间，也需要上面的构建工具，构建的源码同样从这个零件仓库下载；`skernel.json` 中设置了 `"prebuilt": false` 的项目不从零件仓库获取 PHP 的零件，它的受管 PHP 同样从源码构建，只有 Zig（Linux 上的构建也需要它）和构建的源码仍来自零件仓库。构建也会把编译出的目标文件保留为零件；之后这台机器上 PHP 版本相同、扩展又都在已有零件（无论是下载的还是构建留下的）中的受管 PHP，会在几秒内用这些零件链接出来，无需联网；零件何时可用，见 [SKERNEL 的 README](https://github.com/super-kernel-tools/skernel/blob/main/README.zh-CN.md#受管-php)。SKERNEL 把受管 PHP 保存在 `~/.skernel` 或 `SKERNEL_HOME` 指定的目录中（相对路径从 SKERNEL 启动时所在的目录算起），之后凡是需要相同 PHP 版本和扩展的命令都会复用它。

## 安装 SKERNEL

从[最新发布](https://github.com/super-kernel-tools/skernel/releases/latest)下载适合你平台的二进制文件，平台为 `linux-x86_64`、`linux-aarch64`、`macos-aarch64` 和 `macos-x86_64` 之一。它不需要 PHP。以 x86-64 架构的 Linux 为例：

```bash
curl -fsSL -o skernel https://github.com/super-kernel-tools/skernel/releases/latest/download/skernel-linux-x86_64
chmod +x skernel
./skernel --version
```

`--version` 会打印 `SKERNEL` 及其版本。本指南其余部分把该二进制文件称为 `skernel`，因此请把它放到 `PATH` 中的某个目录里。之后可以用 `skernel self-update` 把它替换为最新发布。

除了二进制文件，在 Linux 上也可以用 apt 或 dnf 安装发布中的 `.deb` 或 `.rpm` 安装包；在 macOS 上，以及装有 Homebrew 的 Linux 上，还可以从 SKERNEL 的 Homebrew tap 安装：

```bash
brew install super-kernel-tools/tap/skernel
```

这样安装的 SKERNEL 由相应的包管理器升级，`self-update` 不会替换它，而是说明如何升级。apt 和 dnf 的命令，以及如何用构建证明校验下载，见 [SKERNEL 的 README](https://github.com/super-kernel-tools/skernel/blob/main/README.zh-CN.md#安装)。

然后启用 shell 补全，这样按 Tab 就能补全 SKERNEL 的命令及其选项。安装包和 Homebrew 会自行安装补全，所以这一步只适用于独立二进制。bash 把这一行加入 `~/.bashrc`（只需一次），然后打开新的 shell；zsh 和 fish 的写法，以及各个 shell 加载安装包或 Homebrew 所装的补全需要什么，见 [SKERNEL 的 README](https://github.com/super-kernel-tools/skernel/blob/main/README.zh-CN.md#shell-补全)：

```bash
echo 'eval "$(skernel completion bash)"' >> ~/.bashrc
```

## 创建项目

```bash
skernel new my-app
```

`new` 使用 Composer 的 `create-project` 命令，从与你的 SKERNEL 同一版本发布的 `super-kernel/skeleton` 模板在 `my-app` 中创建项目，并安装它的依赖。如果你的机器上没有 Composer 2，它会下载一个，并用受管 PHP 运行它，第一次时会用预构建的零件链接出受管 PHP。成功时它会打印：

```text
Project created in /path/to/my-app.
```

目标目录必须不存在或为空。

在终端中，模板会询问是否添加引导入口脚本 `bin/bootstrap.php`。默认回答为否，本指南后文也按此假设：SKERNEL 在构建、运行或打包项目时会自行写入项目的入口，因此项目不需要入口脚本。`skernel new -n` 不提问，直接按否处理。

## 项目包含什么

| 路径 | 内容 |
| --- | --- |
| `src/Controller/TestController.php` | 一个带有两个路由 `GET /index` 和 `GET /user` 的 HTTP 控制器。 |
| `src/Service/TestService.php` | `/index` 使用的服务。 |
| `src/Aspect/TestAspect.php` | 一个在 `TestService::getA()` 前后记录日志的切面。 |
| `src/Config/SwooleConfig.php`、`src/Config/SwooleServerConfig.php` | Swoole 设置以及 `127.0.0.1:9600` 上的 HTTP 监听器。 |
| `src/ExceptionHandler/Http/HttpServerExceptionHandler.php` | 把 HTTP 错误（例如未知路由）转换为带 `error` 字段的 JSON 响应。 |
| `src/Process/TestProcess.php` | 一个后台进程示例，默认禁用。 |
| `tests/` | PHPUnit 测试。 |
| `composer.lock` | 锁定的依赖版本。请提交它：`skernel package` 从它安装依赖，构建元数据也与它绑定。 |
| `composer.json` | SuperKernel 各包，以及 `src/` 下的 `Src\` 命名空间。 |
| `skernel.json.dist` | SKERNEL 为项目运行的命令：`start`、`test`、`format` 和 `format:check`。 |

项目要求 PHP `>=8.4.27 <8.5` 和 `ext-swoole >=6.2.3 <6.3`；SKERNEL 的受管 PHP 包含项目要求的所有扩展。项目没有自己的环境类：容器的环境把项目目录中的 `.env` 放在进程环境之下读取，见 [`super-kernel/environment`](../components/environment.md) 页面。

继续之前，请把 `composer.json` 中的 `name` 改为你自己的包名，例如 `acme/my-app`：应用的控制台名称取自它，`skernel package` 也按它命名输出文件。在你修改之前，名称是 `super-kernel/skeleton`。

## 运行应用

```bash
cd my-app
skernel start
```

`start` 运行项目在 `skernel.json.dist` 中为它声明的步骤。它的步骤 `run swoole:start` 先构建项目，然后用受管 PHP 启动它，并把 `swoole:start` 传给应用，由应用启动 Swoole HTTP 服务器。在一台机器上第一次运行时，还会用预构建的零件链接出受管 PHP。日志会显示监听器：

```text
[NOTICE] Swoole main server started in base mode.
[INFO] Swoole server process started with PID 12345.
[INFO] Swoole listener "http" started on 127.0.0.1:9600 (http).
```

每一行都以时间戳开头。在另一个终端中请求这两个路由：

```bash
curl http://127.0.0.1:9600/index
curl http://127.0.0.1:9600/user
```

第一个请求打印 `1`，这是一个随每次请求递增的计数器，同时服务器会记录切面输出的 `Before Src\Service\TestService::getA().` 和 `After Src\Service\TestService::getA().`。第二个请求打印 `{"id":1,"name":"Example"}`。未知路径（例如 `/missing`）返回状态码 404 和 `{"error":"Not Found"}`。

按 Ctrl+C 停止应用；SKERNEL 会在退出之前先停止它。`skernel run swoole:start` 以同样的方式构建并启动应用，但只运行一次，不监视项目。

## 修改类

应用启动时不会扫描项目：它加载上一次构建从你的类及其注解中收集到的元数据。`skernel start` 会监视项目：每次变化之后，它停止应用、重新构建项目并从头再来，因此正在运行的应用会获得你的修改。

添加一个控制器。将它保存为 `src/Controller/HelloController.php`：

```php
<?php

declare(strict_types=1);

namespace Src\Controller;

use SuperKernel\HttpServer\Attribute\Controller;
use SuperKernel\HttpServer\Attribute\RequestMapping;

#[Controller('/hello')]
final readonly class HelloController
{
    #[RequestMapping('/world')]
    public function world(): string
    {
        return 'Hello, world!';
    }
}
```

每次构建都会重新生成 Composer 的自动加载器，因此新类只需要它的文件。保存之后片刻，日志会显示 `The project changed; starting over.`，随后再次显示监听器，`curl http://127.0.0.1:9600/hello/world` 会打印 `Hello, world!`。修改已有的类也是如此。

`start` 每秒检查一次名称与其 `watch-files` 中某个模式匹配的文件是否变化，默认模式为 `*.php`、`.env`、`.env.*`、`composer.json` 和 `composer.lock`。它从不监视依赖目录、`target/` 以及名称以点开头的目录。

SKERNEL 从项目提交的 `skernel.json.dist` 读取项目的设置，再读取叠加在其上的 `skernel.json`，后者只用于一台机器，不纳入版本控制：对象逐键合并，列表或单个值则替换共享的值。这些设置没有命令行选项。要在你的机器上启动项目而不监视，请将下面的内容保存为 `skernel.json`：

```json
{
    "commands": {
        "start": {"watch": false}
    }
}
```

## 修改依赖

`skernel composer` 在项目中用你给出的参数运行 Composer，使用的是 SKERNEL 自己的 Composer 和受管 PHP，因此你的机器上不需要这两者。给 Composer 的选项放在 `--` 之后：

```bash
skernel composer require monolog/monolog
skernel composer -- update 'super-kernel/*' -W
```

Composer 会检查项目要求的 PHP 版本，但不检查扩展，因为 SKERNEL 会用依赖所需的扩展构建受管 PHP。Composer 会在 STDERR 上说明这一点：`COMPOSER_IGNORE_PLATFORM_REQ is set to ignore ext-*. You may experience unexpected errors.` `skernel composer` 不会构建项目：正在运行的 `skernel start` 会察觉 `composer.json` 和 `composer.lock` 的变化，并重新构建、从头再来；`skernel run` 会在启动应用之前构建，`skernel build` 只构建而不启动。之后请提交 `composer.json` 和 `composer.lock`。

## 只构建，不启动

`skernel start` 和 `skernel run` 会在启动应用之前构建。`skernel build` 只构建而不启动：

```bash
skernel build
```

`skernel build` 把构建产物写入 `vendor/.cache`，成功时打印：

```text
Build artifacts written to /path/to/my-app/vendor/.cache.
```

在这一行之前，它会列出你的项目中无法收集其注解的类；新项目没有这样的类。

在 `skernel composer install` 或 `skernel composer update`（或你自己的 Composer 的同样命令）之后、修改自动加载规则之后，以及添加或修改带注解的类之后，请重新运行 `skernel build`。没有构建、或者构建所对应的 `composer.lock` 已经不同时，应用启动会停止，并给出以 ``Run `skernel build` to generate the project metadata.`` 结尾的消息。带有引导入口的项目在构建之后用你自己的 PHP 启动，例如 `php bin/bootstrap.php swoole:start`；这个 PHP 必须满足项目的要求，包括 `ext-swoole`。

[构建与元数据](building-and-metadata.md)说明了构建生成的内容以及它可能产生的每一条消息。

## 用受管 PHP 运行脚本

`skernel php` 在项目目录中运行项目的受管 PHP，带着项目构建时所用的扩展和 `ini` 设置，所以运行脚本不需要你的机器上有 PHP。第一个不是选项的参数就是脚本，例如 `skernel php bin/import.php users.csv`；PHP 的选项放在 `--` 之后：

```bash
skernel php -- -m
skernel php -- -r 'echo PHP_VERSION, PHP_EOL;'
```

第一条列出受管 PHP 的扩展，第二条打印它的版本。`skernel php` 不会构建，所以需要构建产物的脚本要在 `skernel build` 之后运行。带有引导入口的项目可以用 `skernel php bin/bootstrap.php swoole:start` 在受管 PHP 上启动。

## 测试项目

```bash
skernel test
```

`test` 运行项目为它声明的步骤：先 `build`，再 `exec phpunit`，后者在受管 PHP 上运行项目依赖中的 PHPUnit，因此测试具备项目要求的扩展。`--` 之后的参数交给 PHPUnit，例如 `skernel test -- --filter=TestService`。`skernel format:check` 用 PHP-CS-Fixer 检查代码格式，`skernel format` 则修正格式。

## 打包应用

```bash
skernel package
```

`package` 把项目变成一个独立的可执行文件，目标机器上不需要 PHP。它在一个临时副本上工作，因此项目本身不会被改动：它按 `composer.lock` 为副本安装依赖（不含开发依赖），构建该副本，再用受管 PHP 的 micro 运行时把它归档。成功时它会打印：

```text
Package written to /path/to/my-app/target/my-app.
```

文件以根包名称的最后一段命名，因此 `acme/my-app` 对应 `target/my-app`，在你重命名包之前则是 `target/skeleton`。它可以直接运行应用：

```bash
./target/my-app swoole:start
```

打包结果不包含项目目录中的 `.env` 和 `.env.*`，也不包含 `skernel.json` 和 `skernel.json.dist`；打包后的应用从进程环境读取它的环境。根目录 `.gitattributes` 中的 `export-ignore` 和 `composer.json` 中的 `archive.exclude` 不放进 Composer 归档的文件（例如你的测试），打包结果同样不包含，不过 `composer.json` 和 `composer.lock` 总会保留；新项目两项都没有设置，文件如何挑选见 [SKERNEL 的 README](https://github.com/super-kernel-tools/skernel/blob/main/README.zh-CN.md#package)。`package` 的设置决定写出什么：`package.phar` 为 `true` 时写出 PHAR 而不是可执行文件，`package.dev` 为 `true` 时包含开发依赖，`package.output` 指定另一个相对于项目目录的路径，`package.runtime` 用你自己的 micro 运行时代替受管的运行时。例如，下面的配置让 `skernel package` 改为把 PHAR 写到 `dist/my-app.phar`。将它保存为 `skernel.json`，或者把其中的 `package` 加入你已有的 `skernel.json`：

```json
{
    "package": {
        "output": "dist/my-app.phar",
        "phar": true
    }
}
```

`skernel clean` 会删除 `target/` 和 `vendor/.cache` 中的构建产物；通过 `package.output` 写到其他位置的包会保留，代替这两个目录之一的链接也会保留。

## 下一步

- [构建与元数据](building-and-metadata.md)：构建写出什么，以及缺失或过期的构建如何报告。
- [SuperKernel DI](../components/di.md)：声明服务并注入它们。
- [SuperKernel Event](../components/event.md)：在应用启动或构建时执行操作。
- [SKERNEL README](https://github.com/super-kernel-tools/skernel/blob/main/README.zh-CN.md)：每个命令、项目声明的命令，以及 `skernel.json` 和 `skernel.json.dist` 的每个设置及其默认值。
