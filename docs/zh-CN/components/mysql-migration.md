<p align="right">
  <a href="../../en/components/mysql-migration.md">English</a> | <strong>中文文档</strong>
</p>

# SuperKernel MySQL Migration

包：[`super-kernel/mysql-migration`](https://github.com/super-kernel/mysql-migration) · [Packagist](https://packagist.org/packages/super-kernel/mysql-migration) · [文档索引](../../../README.zh-CN.md)

## 用途

`super-kernel/mysql-migration` 按步骤修改 MySQL 数据库的结构，并且在每个环境中都以同样的方式进行。每一步是一个带版本号的 SQL 文件；命令按版本顺序执行数据库还没有执行过的文件，并把执行的每一条语句记录到该数据库的历史表中。

本包只支持 MySQL 8.0.19 或更高版本，即 [`super-kernel/mysql`](mysql.md) 所要求的服务器；从 MySQL 8.0 起，修改数据库结构的 InnoDB 语句要么完整生效，要么完全不生效。迁移通过控制台命令执行，绝不会在服务启动时执行；本包没有回滚迁移：错误要用一个新的迁移来改正。

## 能力

### 声明迁移

`SuperKernel\MysqlMigration\Config\MysqlMigrationConfig` 是一个 final readonly 类，它的公开属性描述一套迁移：

| 属性 | 默认值 | 含义 |
| --- | --- | --- |
| `connection` | 必填 | 执行这些迁移的 `super-kernel/mysql` 中 `MysqlConfig` 条目的名称。历史表保存在它的 `database` 中，因此它必须指定数据库。 |
| `directory` | `'migrations'` | 迁移文件所在的目录，相对于项目根目录，也可以是绝对路径。在打包后的二进制程序中，项目根目录就是其 PHAR 的根目录。 |
| `table` | `'super_kernel_migrations'` | 历史表，由 1 到 64 个字母、数字、下划线或美元符号组成。 |
| `lockWaitTimeout` | `10` | 运行中的一条语句等待元数据锁的最长秒数，取值 `1` 到 `31536000`；运行时会把它设为 MySQL 的 `lock_wait_timeout`，运行结束后恢复。 |

迁移按其所指定的 MySQL 条目的设置执行：使用它的用户、时区和 `statementTimeout`。请为迁移单独声明一个条目，使用可以修改数据库结构的用户，并且不设语句超时；服务则继续使用只能读写数据的用户。一个连接就足够了：

```php
<?php

declare(strict_types=1);

namespace Src\Config;

use SuperKernel\Attribute\Configuration;
use SuperKernel\Contract\MultipleConfigInterface;
use SuperKernel\Mysql\Config\MysqlConfig;
use SuperKernel\Mysql\Factory\MysqlConnectionFactory;
use SuperKernel\Pool\Capacity\CoroutineCapacity;
use SuperKernel\Pool\Config\PoolOption;

#[Configuration(MysqlConfig::class)]
final class MysqlConfigurations implements MultipleConfigInterface
{
    #[Configuration]
    public function migration(): MysqlConfig
    {
        return new MysqlConfig(
            poolOption: new PoolOption(
                factory: new MysqlConnectionFactory(),
                capacity: new CoroutineCapacity(1),
            ),
            host: '127.0.0.1',
            port: 3306,
            database: 'app',
            username: 'app_migrator',
            password: 'secret',
        );
    }
}
```

在一个标记了 `#[Configuration(MysqlMigrationConfig::class)]` 并实现 `MultipleConfigInterface` 的类中声明迁移；每个标记了 `#[Configuration]` 的方法返回一个条目，条目以方法名命名：

```php
<?php

declare(strict_types=1);

namespace Src\Config;

use SuperKernel\Attribute\Configuration;
use SuperKernel\Contract\MultipleConfigInterface;
use SuperKernel\MysqlMigration\Config\MysqlMigrationConfig;

#[Configuration(MysqlMigrationConfig::class)]
final class MysqlMigrationConfigurations implements MultipleConfigInterface
{
    #[Configuration]
    public function primary(): MysqlMigrationConfig
    {
        return new MysqlMigrationConfig(connection: 'migration');
    }
}
```

唯一的条目就是默认条目。有多个数据库的应用为每个数据库声明一个条目，并用 `default: true` 标记默认条目；命令以其他条目的名称作为参数，例如 `mysql:migration:run reporting`：

```php
<?php

declare(strict_types=1);

namespace Src\Config;

use SuperKernel\Attribute\Configuration;
use SuperKernel\Contract\MultipleConfigInterface;
use SuperKernel\MysqlMigration\Config\MysqlMigrationConfig;

#[Configuration(MysqlMigrationConfig::class)]
final class MysqlMigrationConfigurations implements MultipleConfigInterface
{
    #[Configuration(default: true)]
    public function primary(): MysqlMigrationConfig
    {
        return new MysqlMigrationConfig(connection: 'migration');
    }

    #[Configuration]
    public function reporting(): MysqlMigrationConfig
    {
        return new MysqlMigrationConfig(
            connection: 'reporting_migration',
            directory: 'migrations/reporting',
            lockWaitTimeout: 30,
        );
    }
}
```

Config 从构建元数据中发现这些条目，因此添加、删除或修改它们之后，请重新运行 `skernel build`，或者使用会先构建的 `skernel run`。

### 编写迁移文件

迁移是位于其条目目录中、名为 `<version>_<description>.sql` 的文件。版本是正整数，按数值比较，因此 `1`、`0001` 和 `20261219083000` 这样的时间戳都是版本，而 `01` 和 `1` 是同一个版本。描述由字母、数字、`_` 和 `-` 组成。以点开头的文件和其他类型的文件（例如 `README.md`）会被忽略；其他名称的 `.sql` 文件和子目录都是问题，会让 `run` 拒绝运行。

一个文件可以包含多条语句，按 `mysql` 命令行客户端的规则拆分：

- `;` 结束一条语句，但位于 `'…'`、`"…"` 或 `` `…` `` 之内以及注释之内的除外；反斜杠或成对的引号用于转义引号；
- 语句之间的一行 `DELIMITER //` 会更换分隔符，使触发器、存储过程、函数或事件的语句体中的 `;` 保留在语句体中，`DELIMITER ;` 则恢复默认分隔符；
- `-- `、`#` 和 `/* */` 注释不会发送给服务器，而 `/*! */` 和 `/*+ */` 会发送，因为 MySQL 会读取它们；
- 最后一条语句不需要分隔符；只含空白和注释的文本不算语句。

```sql
-- Count how often a note changes.
ALTER TABLE notes ADD COLUMN revisions INT UNSIGNED NOT NULL DEFAULT 0;

DELIMITER //
CREATE TRIGGER notes_revise BEFORE UPDATE ON notes FOR EACH ROW
BEGIN
    SET NEW.revisions = OLD.revisions + 1;
END//
DELIMITER ;
```

文件按 UTF-8 读取；字节顺序标记会被去掉，Windows 或旧式 Mac 的换行符在拆分之前会变成 `\n`，因此用其他换行符检出不会改变任何东西。

每条语句都必须能独立执行，因为中途停止的文件会在新的会话中从之后的语句继续执行。改变会话或其事务的语句会在执行任何语句之前被拒绝：会话变量或用户变量的 `SET`、`SET NAMES`、`USE`、`START TRANSACTION`、`BEGIN`、`COMMIT`、`ROLLBACK`、`SAVEPOINT`、`RELEASE SAVEPOINT`、`XA`、`LOCK` 和 `UNLOCK`、`PREPARE`、`EXECUTE`、`DEALLOCATE PREPARE`、`HANDLER`，以及 `CREATE` 或 `DROP TEMPORARY TABLE`。`SET GLOBAL`、`SET PERSIST`、`SET PASSWORD` 和 `SET DEFAULT ROLE` 修改的是服务器或账号，因此允许使用。每条语句各自提交。

### 执行与查看

`mysql:migration:run` 取得历史表的锁，在历史表不存在时创建它，比较文件与记录，然后执行待执行的文件，每条语句执行一次：

```text
Migrating database app: 1 file pending.
 1_create_notes.sql  2 statements  done in 0.03 s
Database app is at version 1.
```

没有可执行的内容时，它输出 `Database app is at version 1; nothing to migrate.`；从未执行过任何文件时输出 `Database app has no migrations to apply.`。

`mysql:migration:status` 显示文件与记录的比较结果，不写入任何内容，连历史表也不创建：

```text
MySQL migrations of database app (table super_kernel_migrations)

Version Description   State          Finished at
1       create_notes  applied        2026-12-19 08:59:47
2       add_revisions failed at 2 of 2
3       add_tags      pending

2_add_revisions.sql failed at statement 2: SQLSTATE[42000]: Syntax error or access violation: 1064 ...
```

文件的状态可能是：`applied`；`pending`；`failed at` 或 `stopped at` 某条语句，下一次运行从这条语句继续；`interrupted at` 某条无法确定是否生效的语句；另一次运行持有锁时 `running at` 某条语句；`changed`；`missing`；以及文件无法拆分或包含被拒绝的语句时的 `invalid`。当 `run` 会拒绝运行时，`status` 以状态 1 退出，否则以 0 退出，存在待执行文件时也是 0，因此部署可以在启动新版本之前先检查它。

在以下情况下，`run` 会在执行任何语句之前拒绝运行，输出所有问题并以状态 1 退出：

- 某个文件中已生效的语句被修改了；语句之间的注释和空行可以修改；
- 某个已记录的文件不见了，或者它的描述被修改了；
- 某个待执行文件的版本低于已执行的最高版本，例如在较新的版本执行之后，又合并了一个带有较旧版本的分支；
- 两个文件版本相同、某个 `.sql` 文件命名不合规、目录中有子目录，或者某个文件无法读取、不是 UTF-8、无法拆分、不含语句或包含被拒绝的语句；
- 某个文件停在一条无法确定是否生效的语句上。

### 失败与修复

语句失败会让运行以状态 1 结束。该文件被记录为在这条语句处失败，同时记下错误：

```text
Migrating database app: 2 files pending.
 2_add_revisions.sql  2 statements
2_add_revisions.sql failed at statement 2 of 2, line 5: SQLSTATE[42000]: Syntax error or access violation: 1064 ...
Statement 1 of it is applied. Correct statement 2 or a later one and run the migrations again; statement 1 must stay as it is.
```

它之前的语句已经生效并保持生效；失败的那条语句会被 MySQL 8.0 完整撤销。改正这条语句或之后的语句后再次运行：运行会检查已生效的语句没有被修改，然后从失败的语句继续。

```text
Migrating database app: 2 files pending.
 2_add_revisions.sql  resumed at statement 2 of 2  done in 0.02 s
 3_add_tags.sql       1 statement                  done in 0.03 s
Database app is at version 3.
```

当连接断开，或者一条语句的执行时间超过条目的 `statementTimeout` 时，就无法确定这条语句是否已经生效。运行会停止，文件保持 `interrupted` 状态，之后的运行都会拒绝它，直到你查看数据库并记录下实际情况：

```text
The MySQL item migration ends statements after 30 s; a longer one leaves its file waiting for mysql:migration:repair.
Migrating database app: 1 file pending.
 4_backfill_tags.sql  3 statements
4_backfill_tags.sql stopped during statement 2 of 3, line 4: A MySQL statement took longer than its timeout of 30 s; its connection is closed.
Whether statement 2 took effect is unknown. Check the database, then record it with mysql:migration:repair --applied or --not-applied.
```

```text
$ skernel run mysql:migration:repair --applied
4_backfill_tags.sql: statement 2 recorded as applied; the next run continues at statement 3.

$ skernel run mysql:migration:repair --not-applied
4_backfill_tags.sql: statement 2 recorded as not applied; the next run continues with it.
```

当有运行持有锁、没有处于中断状态的文件，或者文件不见了或在该语句开始之后被修改时，`repair` 会拒绝执行。如果记录的是最后一条语句，文件就变为已执行。

### 并发运行与元数据锁

运行会持有一把命名锁，即对 `mysql-migration:<database>.<table>` 的 `GET_LOCK`，因此同一套迁移的第二次运行（例如部署中另一个容器发起的运行）会输出 `Another migration run holds the lock of app; waiting.` 并不限时地等待；之后它会发现文件都已执行。持有锁的会话结束时，服务器会释放这把锁。如果需要限时，请在部署中加上限制，例如 `timeout`。

修改表的语句需要这张表的元数据锁，而元数据锁要等待所有使用过这张表、仍未结束的事务。MySQL 默认等待一年，这张表上之后的所有查询都会排在这条正在等待的语句后面。运行期间，`lock_wait_timeout` 等于条目的 `lockWaitTimeout`，因此这样的语句会在这么多秒之后失败；文件被记录为失败，下一次运行会重试这条语句。

### 打包后的二进制程序

`skernel package` 会把项目连同其 `migrations/` 目录复制进二进制程序，命令从那里读取文件：`./target/app mysql:migration:run` 会执行构建时打包进去的迁移，无论程序在哪里运行。根目录 `.gitattributes` 中的 `export-ignore` 和 `composer.json` 中的 `archive.exclude` 排除的文件不会进入包中，所以不要让这两项排除迁移目录。二进制程序必须能用其条目的设置连接到 MySQL。

命令在自己的协程调度器中运行，只挂钩 MySQL 需要的 TCP 和 Unix 套接字；Swoole 的文件钩子会让打包后的二进制程序从自身的 PHAR 中读到错误的字节。

## 错误

文件和历史的问题会被输出，`run` 和 `status` 以状态 1 退出：

| 情况 | 消息 |
| --- | --- |
| 其他名称的 `.sql` 文件 | `add_tags.sql is not named <version>_<description>.sql.` |
| 版本为 0 或超过最大整数 | `0_init.sql needs a version between 1 and 9223372036854775807.` |
| 子目录 | `The migration directory holds a subdirectory, 2026/; migrations are not read from subdirectories.` |
| 两个文件版本相同 | `01_b.sql and 1_a.sql share version 1.` |
| 无法拆分的文件 | `3_add_flags.sql, line 9: a quoted string is not closed.`，或者引号括起的标识符、注释未闭合，或者 `DELIMITER comes before the statement above it ends.`，或者 `DELIMITER needs a delimiter without a backslash.` |
| 被拒绝的语句 | `3_add_flags.sql, statement 2 at line 5: SET changes the session, which a resumed file would lose; each statement must stand on its own.` |
| 不含语句、无法读取或不是 UTF-8 的文件 | `5_empty.sql holds no statement.`、`5_empty.sql cannot be read.` 或 `5_empty.sql is not UTF-8.` |
| 已执行的文件被修改 | `1_a.sql changed after its statements took effect; restore it, and change the schema with a new migration instead.` |
| 已记录的文件被改名 | `3_d.sql was recorded as c; restore its name.` |
| 已记录的文件不见了 | `Version 3 (c) is recorded, but its file is missing; restore it.` |
| 版本低于已执行版本的待执行文件 | `2_b.sql is pending, but version 3 is already applied; give it a version above 3.` |
| 处于中断状态的文件 | `1_slow.sql stopped during statement 2 of 3; whether it took effect is unknown. Check the database, then record it with mysql:migration:repair --applied or --not-applied.` |

比较之前的失败会抛出异常，由控制台呈现：

| 情况 | 异常与消息 |
| --- | --- |
| 没有 `MysqlMigrationConfig` 条目 | `SuperKernel\Config\Exception\ConfigurationNotFoundException`：`No MySQL migration item is declared; declare a MysqlMigrationConfig with #[Configuration].` |
| 未知的条目名称 | `ConfigurationNotFoundException`：`No MySQL migration item is named reporting.` |
| 有多个条目但没有默认条目，且没有给出名称 | `ConfigurationNotFoundException`：`Configuration contract SuperKernel\MysqlMigration\Config\MysqlMigrationConfig has multiple items but no default item is declared.` |
| 无效的设置 | `SuperKernel\MysqlMigration\Exception\InvalidMysqlMigrationConfigurationException`，例如 `The MySQL migration table must be 1 to 64 letters, digits, underscores, or dollar signs.` 或 `The MySQL migration lock wait timeout must be between 1 and 31536000 seconds.` |
| 未声明的 MySQL 条目 | `InvalidMysqlMigrationConfigurationException`：`The MySQL migration item names the MySQL item migration, which is not declared.` |
| 没有指定数据库的 MySQL 条目 | `InvalidMysqlMigrationConfigurationException`：`The MySQL item migration names no database, which MySQL migrations need for their history table.` |
| 目录不存在 | `SuperKernel\MysqlMigration\Exception\MysqlMigrationException`：`The migration directory /srv/app/migrations does not exist.` |
| 低于 8.0.19 的 MySQL，或者 MariaDB | `MysqlMigrationException`：`MySQL migrations need MySQL 8.0.19 or later; the server reports 8.0.18.` |
| 在协程中运行命令 | `MysqlMigrationException`：`The MySQL migration commands need a coroutine scheduler of their own and cannot run in a coroutine.` |

## 与其他包的关系

- [`super-kernel/mysql`](mysql.md) 提供迁移所依据的 `MysqlConfig` 条目、连接和语句超时。
- [`super-kernel/config`](config.md) 找到两个包的 `#[Configuration]` 配置源，为它们的条目命名并保留，并选出默认条目。
- [`super-kernel/command`](command.md) 注册这三个命令，由 [`super-kernel/framework`](framework.md) 运行。
- SKERNEL 构建发现条目和命令所需的元数据，用 `skernel run` 运行命令，并用 `skernel package` 把迁移打包进二进制程序。

## 不要这样做

**不要修改已执行的迁移。** 每个执行过它的环境都保留着旧的语句，`run` 也会拒绝被修改的文件。请编写一个新的迁移进一步修改数据库结构。

**不要给已执行的文件重新编号或删除它们。** 历史表按版本和描述引用它们。只要历史还在，就把每个已执行的文件保留在目录中。

**不要在服务启动时执行迁移。** 多个实例会互相等待，失败时停下的是服务，而不是部署。请把 `mysql:migration:run` 作为部署的一个步骤运行，并用 `mysql:migration:status` 检查。

**不要用服务的用户或在服务的语句超时下执行迁移。** 可以修改数据库结构的用户超出了服务的需要，而超时的语句会让它所在的文件等待修复。请为迁移单独声明一个条目。

**不要不看数据库就修复一条语句。** `--applied` 和 `--not-applied` 记录的是你给出的结论。请先检查这条语句要修改的表、列、索引或数据行是否存在，再做选择。

**不要在迁移中依赖会话。** `SET` 和 `USE` 会被拒绝，而语句存放在用户变量中的值在文件继续执行时已经不存在。请把每条语句写成可以独立执行的形式，例如在语句中写明数据库名。

**不要在不能中途停止的迁移中修改 MyISAM 或其他非 InnoDB 表。** 这些表上修改结构的语句不是原子的，失败的语句可能留下部分修改，文件无法简单地从这里继续执行。
