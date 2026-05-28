# 写操作执行策略（高风险）

适用于 `INSERT` / `UPDATE` / `DELETE` / `ALTER` / `DROP` / `TRUNCATE` 等写操作或 DDL。

---

## ⚠️ 核心原则

**禁止自动推断并执行写操作！遇不确定风险时宁可多询问。**

---

## 执行流程

### 1. 生成 SQL 并评估风险

生成 SQL 后，向用户复述以下内容：
- **操作类型**：INSERT / UPDATE / DELETE / DDL
- **影响范围**：预估影响行数（先执行 SELECT COUNT 确认）
- **可恢复性**：是否可回滚（DDL 通常不可逆）
- **备份建议**：是否建议先备份（大表修改必须备份）

### 2. 等待用户确认

必须等待用户明确回复以下语句之一才执行：
- "确认执行"
- "执行"
- "yes"
- "y"

否则只返回 SQL 示例，不执行。

### 3. 执行操作

使用 [模板 8](templates.md#模板-8带确认的写操作) 执行：

```powershell
# 读取配置（模板 1）
# ...

# 1. 预估影响范围
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "SELECT COUNT(*) AS affected_rows FROM table_name WHERE condition;" --default-character-set=utf8mb4

# 2. 等待用户确认（见上方）

# 3. 使用事务执行
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 -e "START TRANSACTION; YOUR_SQL_HERE; COMMIT;"
```

### 4. 返回结果

- 成功：返回受影响行数和执行时间
- 失败：返回完整错误信息，并提供回滚建议

---

## 安全保护措施

### 保护 1：事务包装

所有写操作必须用事务包装，以便失败时回滚：

```sql
START TRANSACTION;
-- 你的 SQL
COMMIT;  -- 或 ROLLBACK;
```

### 保护 2：执行前备份

对于以下操作，必须先提示用户备份：
- `DROP TABLE` / `DROP DATABASE`
- `ALTER TABLE`（修改列类型、删除列）
- `DELETE` 大量数据（超过 100 行）
- `UPDATE` 核心表（users、orders 等）

**备份命令**（使用 [模板 5](templates.md#模板-5数据库备份mysqldump)）：

```powershell
mysqldump -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName table_name --default-character-set=utf8mb4 | Out-File -Encoding UTF8 "e:/backup/table_name_backup.sql"
```

### 保护 3：影响范围预估

执行 `UPDATE` / `DELETE` 前，先执行对应的 `SELECT COUNT`：

```sql
-- 预估影响行数
SELECT COUNT(*) FROM users WHERE status = 'inactive' AND created_at < '2024-01-01';

-- 查看将要删除/更新的数据
SELECT * FROM users WHERE status = 'inactive' AND created_at < '2024-01-01' LIMIT 10;
```

### 保护 4：WHERE 子句检查

如果 `UPDATE` / `DELETE` 缺少 `WHERE` 子句，必须发出严重警告：

```
⚠️⚠️⚠️ 警告：此操作缺少 WHERE 子句，将影响全表！
表名：users
预估影响行数：10000
确认要继续吗？(y/n)
```

---

## 执行参数

使用 `run_in_terminal` 工具时：
- `has_risk=true`（写操作有风险）
- `is_background=false`（等待执行完成）

---

## 常见写操作示例

### INSERT（插入数据）

```powershell
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 -e "
    INSERT INTO users (username, email, status) 
    VALUES ('testuser', 'test@example.com', 'active');
"
```

### UPDATE（更新数据）

```powershell
# 先预估
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "
    SELECT COUNT(*) FROM users WHERE status = 'inactive';
" --default-character-set=utf8mb4

# 确认后执行
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 -e "
    START TRANSACTION;
    UPDATE users SET status = 'deleted' WHERE status = 'inactive';
    COMMIT;
"
```

### DELETE（删除数据）

```powershell
# 先备份
mysqldump -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName logs --default-character-set=utf8mb4 | Out-File -Encoding UTF8 "e:/backup/logs_before_delete.sql"

# 确认后执行
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 -e "
    START TRANSACTION;
    DELETE FROM logs WHERE created_at < '2024-01-01';
    COMMIT;
"
```

### DDL（修改表结构）

```powershell
# 先备份整表
mysqldump -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName users --default-character-set=utf8mb4 | Out-File -Encoding UTF8 "e:/backup/users_before_alter.sql"

# 执行 ALTER
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName --default-character-set=utf8mb4 -e "
    ALTER TABLE users ADD COLUMN phone VARCHAR(20) AFTER email;
"
```

---

> 💡 **提示**：所有模板代码已提取到 [templates.md](templates.md)，避免重复。
