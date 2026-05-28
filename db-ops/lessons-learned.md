# 数据库操作经验教训

> 本文档记录实战中遇到的核心问题。可复用代码参考 [templates.md](templates.md)。

---

## 🚨 问题 1：PowerShell 执行 SQL 文件的编码灾难

### 失败尝试

```powershell
# ❌ < 重定向：PowerShell 不支持
mysql -u root -p密码 数据库名 < file.sql

# ❌ Get-Content 管道：中文 ENUM 乱码
Get-Content -Path "file.sql" -Encoding UTF8 | mysql -u root -p密码 数据库名
```

### ✅ 唯一正确方法

```powershell
# source 命令 + 直接写明密码
mysql -h 127.0.0.1 -P 3306 -u root -p123456 数据库名 --default-character-set=utf8mb4 -e "SET NAMES utf8mb4; source 文件路径;"
```

**关键要点**：
1. 必须使用 `source` 命令
2. 密码直接写明,不用变量
3. 路径使用正斜杠 `/` 和绝对路径

---

## 🚨 问题 2：PowerShell 变量传递密码导致认证失败

### 问题

```powershell
# ❌ 变量传递密码：全部失败
$dbPassword = "123456"
mysql -h $dbHost -u root -p$dbPassword db -e "source file.sql;"
# ERROR 1045: Access denied
```

### ✅ 解决

直接在命令行写明密码,或使用 .bat 脚本。

---

## 📋 核心规则

### 执行 SQL 文件

```powershell
# ✅ 唯一方法
mysql -h 主机 -P 端口 -u 用户名 -p密码 数据库 --default-character-set=utf8mb4 -e "SET NAMES utf8mb4; source 绝对路径;"
```

**严格禁止**：
- ❌ `<` 重定向
- ❌ Get-Content 管道  
- ❌ 变量传递密码

### 路径处理

```powershell
# Windows 路径必须转换
$filePath = "d:\path\file.sql".Replace('\', '/')
```

### 字符集

必须同时指定：
1. `--default-character-set=utf8mb4`
2. `SET NAMES utf8mb4;`
