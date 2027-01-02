<p align="right">
  <strong>English</strong> | <a href="../../zh-CN/guides/getting-started.md">中文文档</a>
</p>

# Getting started

This guide takes you from installing SKERNEL to a running SuperKernel application, then through changing it, building it, and packaging it. [Documentation index](../../../README.md)

## Before you start

- A Linux or macOS machine.
- Network access. Linking a managed PHP from prebuilt parts needs nothing else of your machine, no program besides SKERNEL. SKERNEL verifies its downloads against the CA certificates of php.ini, of `SSL_CERT_FILE` or `SSL_CERT_DIR`, or of the system, on a system without any against the Mozilla roots that it carries, and on macOS reads the system's from a file, usually `/etc/ssl/cert.pem`, not from the keychain. A managed PHP that is not offered as prebuilt parts is built on your machine, which needs build tools: a C compiler, `perl`, `re2c`, `autoconf`, `automake`, `cmake`, `libtool`, and `gettext`, and for an extension that the parts store does not offer, such as `snmp`, also `curl`, with which static-php-cli downloads its sources. SKERNEL never installs system packages; when a build fails, the output names what is missing.
- Nothing more. SKERNEL brings its own Composer 2, which `skernel new` uses when your machine has none and `skernel composer` uses for changing dependencies, so you need neither Composer nor PHP.

SKERNEL builds, runs, and packages a project with a static PHP of its own, the managed PHP, not with the PHP on your system. **The first command that needs a managed PHP on a machine downloads its prebuilt parts from [super-kernel-tools/parts](https://github.com/super-kernel-tools/parts), the parts store, and links the managed PHP from them with [Zig](https://ziglang.org), which SKERNEL downloads once from the same store, at its first link on the machine.** When the store offers no parts of the project's PHP version, or of one of its extensions at the version that the project takes, or cannot be reached, the managed PHP is built from source instead, which takes a while, needs the build tools above, and downloads its sources from the same store; a project whose `skernel.json` sets `"prebuilt": false` takes no parts of PHP from the store and gets its managed PHP built the same way, and only Zig, which a build on Linux needs too, and the sources of the build still come from the store. A build keeps its compiled objects as parts too, and a later managed PHP on the machine with the same PHP version whose extensions are all among the parts already there, downloaded or built, is linked from them in seconds without the network; the [SKERNEL README](https://github.com/super-kernel-tools/skernel#managed-php) says when parts serve. SKERNEL keeps a managed PHP in `~/.skernel`, or in the directory that `SKERNEL_HOME` names, a relative path counting from the directory that SKERNEL starts in, and reuses it for every later command that needs the same PHP version and extensions.

## Install SKERNEL

Download the binary for your platform, one of `linux-x86_64`, `linux-aarch64`, `macos-aarch64`, and `macos-x86_64`, from the [latest release](https://github.com/super-kernel-tools/skernel/releases/latest). It needs no PHP. For Linux on x86-64:

```bash
curl -fsSL -o skernel https://github.com/super-kernel-tools/skernel/releases/latest/download/skernel-linux-x86_64
chmod +x skernel
./skernel --version
```

`--version` prints `SKERNEL` followed by its version. The rest of this guide calls the binary `skernel`, so put it in a directory on your `PATH`. `skernel self-update` later replaces it with the latest release.

Instead of the binary, you can install the release's `.deb` or `.rpm` package with apt or dnf on Linux, or install SKERNEL from its Homebrew tap on macOS, and on Linux with Homebrew:

```bash
brew install super-kernel-tools/tap/skernel
```

That package manager then upgrades SKERNEL, and `self-update` says how instead of replacing it. The [SKERNEL README](https://github.com/super-kernel-tools/skernel#installation) gives the commands for apt and dnf, and shows how to verify a download with its build attestation.

Then enable shell completion, so that Tab completes SKERNEL's commands and their options. A package or Homebrew installs completion itself, so this step is only for the standalone binary. In bash, add its line to `~/.bashrc` once and start a new shell; the [SKERNEL README](https://github.com/super-kernel-tools/skernel#shell-completion) gives the lines for zsh and fish, and what each shell needs to load the completion that a package or Homebrew installs:

```bash
echo 'eval "$(skernel completion bash)"' >> ~/.bashrc
```

## Create a project

```bash
skernel new my-app
```

`new` creates the project in `my-app` from the `super-kernel/skeleton` template released with the same version as your SKERNEL, using Composer's `create-project` command, and installs its dependencies. Without a Composer 2 on your machine, it downloads one and runs it with a managed PHP, which it links from prebuilt parts the first time. On success it prints:

```text
Project created in /path/to/my-app.
```

The directory must not exist or must be empty.

In a terminal, the template asks whether to add a bootstrap entry script, `bin/bootstrap.php`. The answer defaults to no, and the rest of this guide assumes it: SKERNEL writes the project's entry itself when it builds, runs, or packages the project, so the project needs no entry script. `skernel new -n` answers no without asking.

## What the project contains

| Path | Content |
| --- | --- |
| `src/Controller/TestController.php` | An HTTP controller with two routes, `GET /index` and `GET /user`. |
| `src/Service/TestService.php` | The service that `/index` uses. |
| `src/Aspect/TestAspect.php` | An aspect that logs before and after `TestService::getA()`. |
| `src/Config/SwooleConfig.php`, `src/Config/SwooleServerConfig.php` | The Swoole settings and the HTTP listener on `127.0.0.1:9600`. |
| `src/ExceptionHandler/Http/HttpServerExceptionHandler.php` | Turns HTTP errors, such as an unknown route, into a JSON `error` response. |
| `src/Process/TestProcess.php` | A background process example, disabled by default. |
| `tests/` | PHPUnit tests. |
| `composer.lock` | The locked dependency versions. Commit it: `skernel package` installs from it, and the build metadata is bound to it. |
| `composer.json` | The SuperKernel packages and the `Src\` namespace under `src/`. |
| `skernel.json.dist` | The commands that SKERNEL runs for the project: `start`, `test`, `format`, and `format:check`. |

The project requires PHP `>=8.4.27 <8.5` and `ext-swoole >=6.2.3 <6.3`; SKERNEL's managed PHP includes every extension the project requires. The project has no environment class of its own: the container's environment reads `.env` in the project directory below the process environment, as the [`super-kernel/environment`](../components/environment.md) page describes.

Change `name` in `composer.json` to your own package name, such as `acme/my-app`, before you go further: the application takes its console name from it, and `skernel package` names its output after it. Until you do, the name is `super-kernel/skeleton`.

## Run the application

```bash
cd my-app
skernel start
```

`start` runs the steps that the project declares for it in `skernel.json.dist`. Its step `run swoole:start` builds the project, then starts it with the managed PHP and passes `swoole:start` to the application, which starts the Swoole HTTP server. The first run on a machine also links the managed PHP from prebuilt parts. The log shows the listener:

```text
[NOTICE] Swoole main server started in base mode.
[INFO] Swoole server process started with PID 12345.
[INFO] Swoole listener "http" started on 127.0.0.1:9600 (http).
```

Each line starts with a timestamp. In another terminal, request the two routes:

```bash
curl http://127.0.0.1:9600/index
curl http://127.0.0.1:9600/user
```

The first prints `1`, a counter that grows with each request, and the server logs `Before Src\Service\TestService::getA().` and `After Src\Service\TestService::getA().` from the aspect. The second prints `{"id":1,"name":"Example"}`. An unknown path, such as `/missing`, returns status 404 with `{"error":"Not Found"}`.

Press Ctrl+C to stop the application; SKERNEL stops it before it exits. `skernel run swoole:start` builds and starts the application the same way, once, without watching the project.

## Change a class

The application does not scan the project when it starts: it loads the metadata that the last build collected from your classes and their Attributes. `skernel start` watches the project: after each change it stops the application, builds the project again, and starts it over, so the running application picks up your changes.

Add a controller. Save it as `src/Controller/HelloController.php`:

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

Every build also regenerates Composer's autoloader, so a new class needs nothing but its file. A moment after you save it, the log shows `The project changed; starting over.` and then the listener again, and `curl http://127.0.0.1:9600/hello/world` prints `Hello, world!`. A change to an existing class works the same way.

`start` checks once a second for changes to the files whose name matches a pattern of its `watch-files`, by default `*.php`, `.env`, `.env.*`, `composer.json`, and `composer.lock`. It never watches the vendor directory, `target/`, or directories whose name starts with a dot.

SKERNEL reads a project's settings from `skernel.json.dist`, which the project commits, and from `skernel.json` over it, which one machine keeps out of version control: objects merge key by key, and a list or a single value replaces the shared one. The settings have no command-line options. To start the project without watching on your machine, save this as `skernel.json`:

```json
{
    "commands": {
        "start": {"watch": false}
    }
}
```

## Change the dependencies

`skernel composer` runs Composer in the project with the arguments you give it, using SKERNEL's own Composer on a managed PHP, so your machine needs neither. Options for Composer go after `--`:

```bash
skernel composer require monolog/monolog
skernel composer -- update 'super-kernel/*' -W
```

Composer checks the PHP version that the project requires but not its extensions, because SKERNEL builds the managed PHP with the extensions that the dependencies require. Composer says so on STDERR with `COMPOSER_IGNORE_PLATFORM_REQ is set to ignore ext-*. You may experience unexpected errors.` `skernel composer` does not build: a running `skernel start` sees the changed `composer.json` and `composer.lock` and starts over with a new build, `skernel run` builds before it starts the application, and `skernel build` builds without starting it. Commit `composer.json` and `composer.lock` afterwards.

## Build without starting

`skernel start` and `skernel run` build before they start the application. `skernel build` builds without starting it:

```bash
skernel build
```

`skernel build` writes the build artifacts to `vendor/.cache` and prints on success:

```text
Build artifacts written to /path/to/my-app/vendor/.cache.
```

Before that line it lists the classes of your project whose Attributes it could not collect; a new project has none.

Run `skernel build` again after `skernel composer install` or `skernel composer update`, or the same commands of a Composer of your own, after changing autoload rules, and after adding or changing annotated classes. An application started without a build, or with a build made for a different `composer.lock`, stops with a message that ends with ``Run `skernel build` to generate the project metadata.`` A project that has the bootstrap entry starts with your own PHP after a build, as in `php bin/bootstrap.php swoole:start`; that PHP must satisfy the project's requirements, including `ext-swoole`.

[Building and metadata](building-and-metadata.md) explains what the build generates and every message it can produce.

## Run a script on the managed PHP

`skernel php` runs the project's managed PHP in the project directory, with the extensions and the `ini` setting that the project is built with, so a script needs no PHP on your machine. The first argument that is not an option is the script, as in `skernel php bin/import.php users.csv`; options of PHP go after `--`:

```bash
skernel php -- -m
skernel php -- -r 'echo PHP_VERSION, PHP_EOL;'
```

The first lists the extensions of the managed PHP, the second prints its version. `skernel php` does not build, so a script that needs the build artifacts runs after `skernel build`. A project that has the bootstrap entry starts on the managed PHP with `skernel php bin/bootstrap.php swoole:start`.

## Test the project

```bash
skernel test
```

`test` runs the steps that the project declares for it: `build`, then `exec phpunit`, which runs PHPUnit from the project's dependencies on the managed PHP, so the tests have the extensions that the project requires. Arguments after `--` go to PHPUnit, as in `skernel test -- --filter=TestService`. `skernel format:check` checks the format of the code with PHP-CS-Fixer, and `skernel format` corrects it.

## Package the application

```bash
skernel package
```

`package` turns the project into a standalone executable that needs no PHP on the target machine. It works on a temporary copy, so the project itself is not changed: it installs the copy's dependencies from `composer.lock` without development dependencies, builds the copy, and archives it with the managed PHP's micro runtime. On success it prints:

```text
Package written to /path/to/my-app/target/my-app.
```

The file is named after the last part of the root package's name, so `target/my-app` for `acme/my-app` and `target/skeleton` until you rename the package. It runs the application directly:

```bash
./target/my-app swoole:start
```

The package leaves out `.env` and `.env.*` in the project directory, and `skernel.json` and `skernel.json.dist`; a packaged application reads its environment from the process environment. It also leaves out what `export-ignore` in the root `.gitattributes` and `archive.exclude` in `composer.json` keep out of a Composer archive, such as your tests, though `composer.json` and `composer.lock` always stay; a new project sets neither, and the [SKERNEL README](https://github.com/super-kernel-tools/skernel#package) says how the files are selected. The `package` settings change what it writes: `package.phar` set to `true` writes a PHAR instead of an executable, `package.dev` set to `true` includes development dependencies, `package.output` names another path, relative to the project directory, and `package.runtime` names a micro runtime of your own instead of the managed one. For example, this configuration makes `skernel package` write a PHAR to `dist/my-app.phar` instead. Save it as `skernel.json`, or add its `package` to the `skernel.json` that you have:

```json
{
    "package": {
        "output": "dist/my-app.phar",
        "phar": true
    }
}
```

`skernel clean` removes `target/` and the build artifacts in `vendor/.cache`; a package written elsewhere through `package.output` stays, and so does a link in place of either directory.

## Next steps

- [Building and metadata](building-and-metadata.md): what the build writes, and how a missing or outdated build is reported.
- [SuperKernel DI](../components/di.md): declaring services and injecting them.
- [SuperKernel Event](../components/event.md): acting when the application starts or is built.
- The [SKERNEL README](https://github.com/super-kernel-tools/skernel#readme): every command, the commands that a project declares, and every setting of `skernel.json` and `skernel.json.dist` with its default.
