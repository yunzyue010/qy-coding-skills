---
name: sql-executor
description: 在 Windows PowerShell 中执行 MySQL SQL 文件。当需要执行 SQL 脚本、数据库迁移、导入数据时使用此技能。
---

# MySQL SQL 文件执行

## 核心规则

1. **唯一方法**：必须使用 `source` 命令,禁止其他方式
2. **密码直接写明**：不要用变量传递密码
3. **路径**：使用正斜杠 `/` 的绝对路径
4. **编码**：`--default-character-set=utf8mb4` + `SET NAMES utf8mb4`
5. **PowerShell**：用 `;` 连接命令,不用 `&&`

## 执行单个 SQL 文件

```powershell
mysql -h 127.0.0.1 -P 3306 -u root -p密码 数据库名 --default-character-set=utf8mb4 -e "SET NAMES utf8mb4; source D:/path/to/file.sql;"
```

**示例**：
```powershell
mysql -h 127.0.0.1 -P 3306 -u root -p123456 quchong --default-character-set=utf8mb4 -e "SET NAMES utf8mb4; source D:/my_project/myskills/quchong-go/migrations/001_init_core_tables.sql;"
```

## 批量执行 SQL 文件

```powershell
$files = Get-ChildItem -Path "D:/migrations" -Filter "*.sql" | Sort-Object Name
foreach ($f in $files) {
    Write-Host "执行: $($f.Name)" -ForegroundColor Yellow
    $path = $f.FullName.Replace('\', '/')
    mysql -h 127.0.0.1 -P 3306 -u root -p密码 数据库名 --default-character-set=utf8mb4 -e "SET NAMES utf8mb4; source $path;"
    if ($LASTEXITCODE -eq 0) {
        Write-Host "✓ 成功" -ForegroundColor Green
    } else {
        Write-Host "✗ 失败" -ForegroundColor Red
        break
    }
}
```

## 严格禁止

- ❌ `<` 重定向：`mysql < file.sql`
- ❌ Get-Content 管道：`Get-Content file.sql | mysql`
- ❌ 变量传递密码：`-p$Password`
- ❌ 相对路径

## 从 .env 读取配置

```powershell
$envPath = "项目路径/.env"
$env = Get-Content $envPath -Encoding UTF8
$host = ($env | Select-String "^MYSQL_HOST=") -replace "MYSQL_HOST=", ""
$port = ($env | Select-String "^MYSQL_PORT=") -replace "MYSQL_PORT=", ""
$user = ($env | Select-String "^MYSQL_USERNAME=") -replace "MYSQL_USERNAME=", ""
$pass = ($env | Select-String "^MYSQL_PASSWORD=") -replace "MYSQL_PASSWORD=", ""
$db = ($env | Select-String "^MYSQL_DATABASE=") -replace "MYSQL_DATABASE=", ""

mysql -h $host -P $port -u $user -p$pass $db --default-character-set=utf8mb4 -e "SET NAMES utf8mb4; source 文件路径;"
```

## 验证执行结果

```powershell
# 查看表
mysql -h 127.0.0.1 -P 3306 -u root -p密码 数据库名 -e "SHOW TABLES;" --default-character-set=utf8mb4

# 查看记录数
mysql -h 127.0.0.1 -P 3306 -u root -p密码 数据库名 -e "SELECT COUNT(*) FROM 表名;" --default-character-set=utf8mb4
```
