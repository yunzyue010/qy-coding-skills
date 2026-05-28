# 执行策略（只读查询）

适用于 `SELECT` / `SHOW` / `DESCRIBE` 等只读语句。

---

## 执行流程

1. **构造 SQL**：根据用户描述生成明确的查询语句。

2. **读取配置**：使用 [模板 1](templates.md#模板-1读取-env-数据库配置) 从项目 `.env` 文件读取数据库配置。

3. **执行查询**：使用 [模板 4](templates.md#模板-4单条-sql-查询) 或 [模板 10](templates.md#模板-10表结构查询) 执行。

4. **返回结果**：
   - 成功：原样输出结果并简要说明
   - 失败：贴出错误信息并分析原因

5. **安全约束**：不确定是否只读时，一律按写操作处理（见 [exec-write.md](exec-write.md)）。

---

## 常见只读操作

### 查询数据

```powershell
# 读取配置（模板 1）
# ...

# 执行查询（模板 4）
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "SELECT * FROM users LIMIT 10;" --default-character-set=utf8mb4
```

### 查看表结构

```powershell
# 查看表列表（模板 10）
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "SHOW TABLES;" --default-character-set=utf8mb4

# 查看表结构
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "DESCRIBE users;" --default-character-set=utf8mb4

# 查看建表语句
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "SHOW CREATE TABLE users\G" --default-character-set=utf8mb4
```

### 统计数据

```powershell
# 统计记录数
mysql -h $dbHost -P $dbPort -u $dbUser -p$dbPassword $dbName -e "
    SELECT 
        TABLE_NAME,
        TABLE_ROWS
    FROM information_schema.TABLES
    WHERE TABLE_SCHEMA = '$dbName'
    ORDER BY TABLE_ROWS DESC;
" --default-character-set=utf8mb4
```

---

## 执行参数

使用 `run_in_terminal` 工具时：
- `has_risk=false`（只读操作无风险）
- `is_background=false`（等待执行完成）

---

> 💡 **提示**：所有模板代码已提取到 [templates.md](templates.md)，避免重复。
