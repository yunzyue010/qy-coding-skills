# db-ops 进阶参考手册

> 本文档提供进阶示例和常见问题排查。基础模板请参考 [templates.md](templates.md)。

---

## 复杂场景示例

### 场景 1：初始化新数据库（完整流程）

```powershell
# 1. 读取配置（模板 1）
$envPath = "项目根目录/.env"
$envContent = Get-Content $envPath -Encoding UTF8
$dbHost = ($envContent | Select-String "^MYSQL_HOST=") -replace "MYSQL_HOST=", ""
$dbPort = ($envContent | Select-String "^MYSQL_PORT=") -replace "MYSQL_PORT=", ""
$dbUser = ($envContent | Select-String "^MYSQL_USERNAME=") -replace "MYSQL_USERNAME=", ""
$dbPassword = ($envContent | Select-String "^MYSQL_PASSWORD=") -replace "MYSQL_PASSWORD=", ""
$dbName = ($envContent | Select-String "^MYSQL_DATABASE=") -replace "MYSQL_DATABASE=", ""

# 2. 创建数据库
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword -e "CREATE DATABASE IF NOT EXISTS $dbName CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;" --default-character-set=utf8mb4

# 3. 批量执行迁移（模板 3）
$migrationPath = "项目根目录/migrations"
$migrationFiles = (Get-ChildItem -Path $migrationPath -Filter "*.sql" | Sort-Object Name)

foreach ($file in $migrationFiles) {
    Write-Host "执行: $($file.Name)" -ForegroundColor Yellow
    $filePath = $file.FullName.Replace('\', '/')
    mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 -e "SET NAMES utf8mb4; source $filePath;" 2>&1 | Out-Null
    
    if ($LASTEXITCODE -eq 0) {
        Write-Host "[SUCCESS] $($file.Name)" -ForegroundColor Green
    } else {
        Write-Host "[FAILED] $($file.Name)" -ForegroundColor Red
        break
    }
}

# 4. 验证
Write-Host "`n验证表结构:" -ForegroundColor Cyan
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "SHOW TABLES;" --default-character-set=utf8mb4
```

### 场景 2：数据迁移前的完整备份

```powershell
# 1. 读取配置（模板 1）
# ... （同上）

# 2. 创建带时间戳的备份
$timestamp = Get-Date -Format "yyyyMMdd_HHmmss"
$backupFile = "e:/backup/${dbName}_$timestamp.sql"

Write-Host "创建备份: $backupFile" -ForegroundColor Yellow
mysqldump -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 --routines --triggers --single-transaction | Out-File -Encoding UTF8 $backupFile

if ($LASTEXITCODE -eq 0) {
    Write-Host "[SUCCESS] 备份完成: $backupFile" -ForegroundColor Green
    
    # 显示文件大小
    $fileSize = (Get-Item $backupFile).Length / 1MB
    Write-Host "文件大小: $([math]::Round($fileSize, 2)) MB" -ForegroundColor Gray
} else {
    Write-Host "[FAILED] 备份失败" -ForegroundColor Red
    return
}

# 3. 执行迁移操作
# ... （执行你的迁移脚本）

# 4. 验证数据完整性
Write-Host "`n对比关键表记录数:" -ForegroundColor Cyan
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "
    SELECT 'table1' AS table_name, COUNT(*) AS row_count FROM table1
    UNION ALL
    SELECT 'table2', COUNT(*) FROM table2
    UNION ALL
    SELECT 'table3', COUNT(*) FROM table3
;" --default-character-set=utf8mb4
```

### 场景 3：安全的数据清理（带事务和回滚）

```powershell
# 1. 读取配置（模板 1）
# ... （同上）

# 2. 预估影响范围
Write-Host "预估影响行数:" -ForegroundColor Yellow
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "
    SELECT COUNT(*) AS affected_rows FROM logs WHERE created_at < '2025-01-01';
" --default-character-set=utf8mb4

# 3. 等待确认
$confirm = Read-Host "`n确认删除？此操作不可逆！(y/n)"
if ($confirm -notmatch '^[Yy]$') {
    Write-Host "已取消操作" -ForegroundColor Red
    return
}

# 4. 创建备份点
Write-Host "`n创建备份点..." -ForegroundColor Yellow
$backupFile = "e:/backup/logs_before_cleanup.sql"
mysqldump -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName logs --default-character-set=utf8mb4 | Out-File -Encoding UTF8 $backupFile

# 5. 使用事务执行（注意：DELETE 大表可能需要拆分）
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 -e "
    START TRANSACTION;
    DELETE FROM logs WHERE created_at < '2025-01-01';
    COMMIT;
"

if ($LASTEXITCODE -eq 0) {
    Write-Host "[SUCCESS] 清理完成" -ForegroundColor Green
} else {
    Write-Host "[FAILED] 清理失败，可从备份恢复: $backupFile" -ForegroundColor Red
}
```

---

## 常见问题排查

### 问题 1：中文乱码

**症状**：ENUM 值显示 `????` 或 COMMENT 乱码

**原因**：编码不一致

**解决**：
```powershell
# 必须同时指定两处编码
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 -e "SET NAMES utf8mb4; source $filePath;"
```

### 问题 2：source 找不到文件

**症状**：`ERROR: Failed to open file '...', error: 2`

**原因**：路径格式错误或相对路径问题

**解决**：
```powershell
# 1. 使用绝对路径
# 2. 将反斜杠替换为正斜杠
$filePath = $file.FullName.Replace('\', '/')
# 3. 验证文件存在
if (-not (Test-Path $filePath)) {
    Write-Host "文件不存在: $filePath" -ForegroundColor Red
    return
}
```

### 问题 3：PowerShell `<` 重定向报错

**症状**：`The '<' operator is reserved for future use.`

**原因**：PowerShell 不支持 Bash 风格的 `<` 重定向

**解决**：改用 `source` 命令（见模板 2）

### 问题 4：大文件执行超时

**症状**：执行大 SQL 文件时卡住或超时

**解决**：
```powershell
# 1. 增加超时时间
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --connect-timeout=60 --default-character-set=utf8mb4 -e "SET NAMES utf8mb4; source $filePath;"

# 2. 分批执行（按表拆分）
# 3. 检查 MySQL 配置（max_allowed_packet、innodb_buffer_pool_size）
```

### 问题 5：.env 解析失败

**症状**：变量为空或包含注释

**解决**：
```powershell
# 使用 ^ 锚点匹配行首，避免匹配注释
$dbHost = ($envContent | Select-String "^MYSQL_HOST=") -replace "MYSQL_HOST=", ""

# 或者过滤注释行
$envContent = Get-Content $envPath -Encoding UTF8 | Where-Object { $_ -notmatch '^\s*#' -and $_ -ne '' }
```

### 问题 6：管道方式中文 ENUM 报错

**症状**：`ERROR 1291 (HY000): Column 'type' has duplicated value '????' in ENUM`

**原因**：PowerShell 管道传输时 UTF-8 编码被破坏

**解决**：**绝对不要用管道**，改用 `source` 命令

```powershell
# ❌ 错误
Get-Content -Path "file.sql" -Encoding UTF8 | mysql ...

# ✅ 正确
mysql ... -e "SET NAMES utf8mb4; source $filePath;"
```

---

## 性能优化建议

### 1. 批量插入优化

```powershell
# 单条插入（慢）
INSERT INTO users (name) VALUES ('user1');
INSERT INTO users (name) VALUES ('user2');

# 批量插入（快）
INSERT INTO users (name) VALUES ('user1'), ('user2'), ('user3');
```

### 2. 禁用索引检查（仅用于大量数据导入）

```sql
SET foreign_key_checks = 0;
SET unique_checks = 0;
-- 执行导入
SET foreign_key_checks = 1;
SET unique_checks = 1;
```

### 3. 使用 LOAD DATA（比 INSERT 快 20 倍）

```powershell
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 -e "
    LOAD DATA INFILE 'e:/data/users.csv'
    INTO TABLE users
    FIELDS TERMINATED BY ','
    ENCLOSED BY '"'
    LINES TERMINATED BY '\n'
    IGNORE 1 ROWS;
"
```

---

## 速查表

| 操作 | 命令 | 参考 |
|------|------|------|
| 读取配置 | 模板 1 | [templates.md](templates.md#模板-1读取-env-数据库配置) |
| 执行 SQL 文件 | 模板 2 | [templates.md](templates.md#模板-2单个-sql-文件执行推荐) |
| 批量迁移 | 模板 3 | [templates.md](templates.md#模板-3批量执行迁移文件) |
| 单条查询 | 模板 4 | [templates.md](templates.md#模板-4单条-sql-查询) |
| 备份 | 模板 5 | [templates.md](templates.md#模板-5数据库备份mysqldump) |
| 导入 | 模板 6 | [templates.md](templates.md#模板-6数据库导入) |
| 测试连接 | 模板 7 | [templates.md](templates.md#模板-7数据库连接测试) |
| 安全写操作 | 模板 8 | [templates.md](templates.md#模板-8带确认的写操作) |
| 路径转换 | 模板 9 | [templates.md](templates.md#模板-9路径转换工具) |
| 表结构 | 模板 10 | [templates.md](templates.md#模板-10表结构查询) |
