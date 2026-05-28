# db-ops 脚本模板

> 所有模板均经过实战验证，复制即用。详细使用说明见各模块文档。

---

## 模板 1：读取 .env 数据库配置

```powershell
# 从项目 .env 文件读取数据库配置
$envPath = "项目根目录/.env"  # 根据实际项目修改
$envContent = Get-Content $envPath -Encoding UTF8

$dbHost = ($envContent | Select-String "^MYSQL_HOST=") -replace "MYSQL_HOST=", ""
$dbPort = ($envContent | Select-String "^MYSQL_PORT=") -replace "MYSQL_PORT=", ""
$dbUser = ($envContent | Select-String "^MYSQL_USERNAME=") -replace "MYSQL_USERNAME=", ""
$dbPassword = ($envContent | Select-String "^MYSQL_PASSWORD=") -replace "MYSQL_PASSWORD=", ""
$dbName = ($envContent | Select-String "^MYSQL_DATABASE=") -replace "MYSQL_DATABASE=", ""
```

**关键点**：
- 使用 `^` 锚点避免匹配到注释行（如 `# MYSQL_HOST=old_value`）
- 同时支持 `MYSQL_*` 和 `DB_*` 前缀（根据实际 .env 调整）

---

## 模板 2：单个 SQL 文件执行（唯一方法）

```powershell
# 前提：已执行模板 1 读取配置
$filePath = "e:/path/to/file.sql"  # 使用正斜杠的绝对路径

# 必须使用 source 命令，禁止使用其他方式
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 -e "SET NAMES utf8mb4; source $filePath;"
```

**重要说明**：
- ✅ 这是 PowerShell 中执行 SQL 文件的**唯一正确方法**
- ❌ 禁止使用 `<` 重定向、Get-Content 管道等其他方式
- ✅ 路径必须使用正斜杠 `/` 或经过 `.Replace('\', '/')` 转换

---

## 模板 3：批量执行迁移文件

```powershell
# 前提：已执行模板 1 读取配置
$migrationPath = "项目根目录/migrations"  # 根据实际项目修改
$migrationFiles = (Get-ChildItem -Path $migrationPath -Filter "*.sql" | Sort-Object Name)

$successCount = 0
$failCount = 0

foreach ($file in $migrationFiles) {
    Write-Host "执行: $($file.Name)" -ForegroundColor Yellow
    
    # 关键：将反斜杠替换为正斜杠
    $filePath = $file.FullName.Replace('\', '/')
    
    # 使用 source 命令执行
    mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 -e "SET NAMES utf8mb4; source $filePath;" 2>&1 | Out-Null
    
    if ($LASTEXITCODE -eq 0) {
        Write-Host "[SUCCESS] $($file.Name)" -ForegroundColor Green
        $successCount++
    } else {
        Write-Host "[FAILED] $($file.Name)" -ForegroundColor Red
        $failCount++
        break  # 失败时停止执行
    }
}

Write-Host "`n成功: $successCount 个文件" -ForegroundColor Green
Write-Host "失败: $failCount 个文件" -ForegroundColor $(if($failCount -gt 0){'Red'}else{'Green'})
```

---

## 模板 4：单条 SQL 查询

```powershell
# 前提：已执行模板 1 读取配置
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "SQL语句;" --default-character-set=utf8mb4
```

**示例**：
```powershell
# 查看表结构
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "DESCRIBE users;" --default-character-set=utf8mb4

# 查询数据
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "SELECT * FROM users LIMIT 10;" --default-character-set=utf8mb4

# 事务操作
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 -e "START TRANSACTION; INSERT INTO users (username) VALUES ('u1'),('u2'); COMMIT;"
```

---

## 模板 5：数据库备份（mysqldump）

```powershell
# 前提：已执行模板 1 读取配置

# 导出整库
mysqldump -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 --routines --triggers --single-transaction | Out-File -Encoding UTF8 "e:/backup/$dbName`_backup.sql"

# 导出指定表
mysqldump -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName users --default-character-set=utf8mb4 | Out-File -Encoding UTF8 "e:/backup/users.sql"

# 仅导出结构
mysqldump -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --no-data --default-character-set=utf8mb4 | Out-File -Encoding UTF8 "e:/backup/schema.sql"
```

**关键参数**：
- `--routines`：包含存储过程和函数
- `--triggers`：包含触发器
- `--single-transaction`：保证一致性（InnoDB）
- `--no-data`：仅导出表结构

---

## 模板 6：数据库导入

```powershell
# 前提：已执行模板 1 读取配置
$backupPath = "e:/backup/backup.sql"  # 使用正斜杠

# 必须使用 source 命令导入
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 -e "SET NAMES utf8mb4; source $backupPath;"
```

---

## 模板 7：数据库连接测试

```powershell
# 前提：已执行模板 1 读取配置
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword -e "SELECT 'Connection successful!' AS status;" --default-character-set=utf8mb4

if ($LASTEXITCODE -eq 0) {
    Write-Host "[SUCCESS] 数据库连接正常" -ForegroundColor Green
} else {
    Write-Host "[FAILED] 数据库连接失败，请检查 .env 配置" -ForegroundColor Red
}
```

---

## 模板 8：带确认的写操作

```powershell
# 前提：已执行模板 1 读取配置

# 1. 预估影响范围
Write-Host "预估影响行数:" -ForegroundColor Yellow
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "SELECT COUNT(*) AS affected_rows FROM table_name WHERE condition;" --default-character-set=utf8mb4

# 2. 等待用户确认
$confirm = Read-Host "确认执行？(y/n)"
if ($confirm -notmatch '^[Yy]$') {
    Write-Host "已取消执行" -ForegroundColor Red
    return
}

# 3. 使用事务执行
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 -e "START TRANSACTION; UPDATE table_name SET field=value WHERE condition; COMMIT;"

if ($LASTEXITCODE -eq 0) {
    Write-Host "[SUCCESS] 操作完成" -ForegroundColor Green
} else {
    Write-Host "[FAILED] 操作失败" -ForegroundColor Red
}
```

---

## 模板 9：路径转换工具

```powershell
# Windows 路径转 MySQL 兼容路径
function Convert-ToMySQLPath {
    param([string]$WindowsPath)
    return $WindowsPath.Replace('\', '/')
}

# 使用示例
$winPath = "e:\my_project\migrations\001_init.sql"
$mysqlPath = Convert-ToMySQLPath $winPath
# 结果：e:/my_project/migrations/001_init.sql
```

---

## 模板 10：表结构查询

```powershell
# 前提：已执行模板 1 读取配置

# 查看所有表
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "SHOW TABLES;" --default-character-set=utf8mb4

# 查看表结构
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "DESCRIBE table_name;" --default-character-set=utf8mb4

# 查看建表语句
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "SHOW CREATE TABLE table_name\G" --default-character-set=utf8mb4

# 查看索引
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "SHOW INDEX FROM table_name;" --default-character-set=utf8mb4
```

---

## 使用建议

1. **基础操作**：先执行模板 1（读取配置），再选择对应模板
2. **写操作**：优先使用模板 8（带确认和事务）
3. **批量迁移**：直接使用模板 3
4. **备份**：使用模板 5（包含完整参数）
5. **路径处理**：使用模板 9 或手动 `.Replace('\', '/')`
