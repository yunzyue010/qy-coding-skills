---
name: db-ops
description: 在 Windows PowerShell 中执行 MySQL 数据库操作，包括执行 SQL 脚本、查询数据、DDL/DML 操作、数据导入导出。当需要操作数据库、执行 SQL、迁移数据库、查看表结构、备份数据时使用此技能。确保正确处理 UTF-8 编码和 PowerShell 语法。
---

# PowerShell MySQL 数据库操作

## 核心规则（必读）

1. **多命令连接**：使用 `;` 不用 `&&`（PowerShell 不支持 `&&`）
2. **编码**：必须同时指定 `-Encoding UTF8`（读文件时）和 `--default-character-set=utf8mb4`（MySQL 连接时）
3. **路径**：使用正斜杠 `/` 或 `.Replace('\', '/')` 转换，路径必须是绝对路径
4. **⚠️ 禁止使用 `<` 重定向**：PowerShell 完全不支持，必须使用 `source` 命令
5. **安全**：写操作必须先确认，不确定时按写操作处理

## 快速开始

### 第一步：读取数据库配置

所有操作都需要先从项目 `.env` 文件读取配置，使用 [模板 1](templates.md#模板-1读取-env-数据库配置)。

### 第二步：选择操作类型

| 你要做什么 | 参考文档 | 使用模板 |
|-----------|---------|----------|
| 执行 SQL 文件/迁移 | [templates.md](templates.md#模板-2单个-sql-文件执行推荐) | 模板 2（单个）或 模板 3（批量） |
| 查询数据（只读） | [exec-read.md](exec-read.md) | 模板 4 |
| 修改数据/表结构（写操作） | [exec-write.md](exec-write.md) | 模板 8 |
| 备份数据库 | [templates.md](templates.md#模板-5数据库备份mysqldump) | 模板 5 |
| 导入备份 | [templates.md](templates.md#模板-6数据库导入) | 模板 6 |
| 测试连接 | [templates.md](templates.md#模板-7数据库连接测试) | 模板 7 |
| 查看表结构 | [templates.md](templates.md#模板-10表结构查询) | 模板 10 |

## ⚠️ 执行 SQL 文件的唯一方法：source 命令

**PowerShell 中执行 SQL 文件，必须且只能使用 source 命令**：

```powershell
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 -e "SET NAMES utf8mb4; source $filePath;"
```

**禁止使用其他方式**：
- ❌ 禁止使用 `<` 重定向（PowerShell 不支持）
- ❌ 禁止使用 Get-Content 管道（中文会乱码）
- ❌ 禁止使用其他任何方式

**原因**：
- ✅ source 命令 100% 可靠，经过实战验证
- ✅ 完美支持中文（ENUM、COMMENT 不会乱码）
- ✅ 支持大文件（无内存压力）
- ✅ 避免 PowerShell 变量传递导致的认证失败问题

**详细案例**：见 [lessons-learned.md](lessons-learned.md)

## 文档索引

- **[templates.md](templates.md)** - 10 个可复用的 PowerShell 脚本模板（核心资源）
- **[exec-read.md](exec-read.md)** - 只读查询执行策略
- **[exec-write.md](exec-write.md)** - 写操作执行策略（高风险）
- **[reference.md](reference.md)** - 进阶参考手册（完整示例和常见问题）
- **[lessons-learned.md](lessons-learned.md)** - 经验教训和踩坑记录

## 标准操作流程

### 执行单个 SQL 文件

```powershell
# 1. 读取配置（模板 1）
$envPath = "项目根目录/.env"
$envContent = Get-Content $envPath -Encoding UTF8
$dbHost = ($envContent | Select-String "^MYSQL_HOST=") -replace "MYSQL_HOST=", ""
$dbPort = ($envContent | Select-String "^MYSQL_PORT=") -replace "MYSQL_PORT=", ""
$dbUser = ($envContent | Select-String "^MYSQL_USERNAME=") -replace "MYSQL_USERNAME=", ""
$dbPassword = ($envContent | Select-String "^MYSQL_PASSWORD=") -replace "MYSQL_PASSWORD=", ""
$dbName = ($envContent | Select-String "^MYSQL_DATABASE=") -replace "MYSQL_DATABASE=", ""

# 2. 执行文件（模板 2）
$filePath = "e:/path/to/migration.sql"  # 使用正斜杠
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 -e "SET NAMES utf8mb4; source $filePath;"
```

### 批量执行迁移文件

直接使用 [模板 3](templates.md#模板-3批量执行迁移文件)（包含错误处理和进度显示）。

---

> 💡 **提示**：所有模板都已提取到 [templates.md](templates.md)，避免重复复制粘贴。优先使用模板文件！

