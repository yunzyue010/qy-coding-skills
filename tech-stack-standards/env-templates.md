# 环境变量模板

> 根据用户确认的后端语言，选择对应模板。

---

## 一、后端环境变量

### 1.1 Go 后端

创建文件：`.env` 和 `.env.production`

```env
# Server Configuration
SERVER_PORT=8080
SERVER_MODE=debug

# MySQL Configuration
MYSQL_HOST=127.0.0.1
MYSQL_PORT=3306
MYSQL_USERNAME=root
MYSQL_PASSWORD=123456
MYSQL_DATABASE=

# Redis Configuration
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=5

# JWT Configuration
JWT_SECRET=your-jwt-secret-key
JWT_EXPIRE=7200
JWT_REFRESH_EXPIRE=604800
```

### 1.2 Python 后端（FastAPI）

创建文件：`.env` 和 `.env.production`

```env
# Server Configuration
SERVER_PORT=8080
SERVER_MODE=debug

# MySQL Configuration
MYSQL_HOST=127.0.0.1
MYSQL_PORT=3306
MYSQL_USERNAME=root
MYSQL_PASSWORD=123456
MYSQL_DATABASE=

# Redis Configuration
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=5

# JWT Configuration
JWT_SECRET=your-jwt-secret-key
JWT_EXPIRE=7200
JWT_REFRESH_EXPIRE=604800

# Python 特有
DATABASE_URL=mysql+aiomysql://root:123456@127.0.0.1:3306/
LOG_LEVEL=INFO
```

### 1.3 Java 后端（Spring Boot）

Spring Boot 使用 `application.yml` + `application-prod.yml`，不直接使用 `.env`。

**application.yml**（开发环境）：

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:mysql://127.0.0.1:3306/your_db?useUnicode=true&characterEncoding=utf8mb4&serverTimezone=Asia/Shanghai
    username: root
    password: 123456
    driver-class-name: com.mysql.cj.jdbc.Driver
  data:
    redis:
      host: 127.0.0.1
      port: 6379
      password:
      database: 5

jwt:
  secret: your-jwt-secret-key
  expire: 7200
  refresh-expire: 604800

mybatis-plus:
  mapper-locations: classpath:mapper/*.xml
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
```

**application-prod.yml**（生产环境）：

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:mysql://${MYSQL_HOST}:${MYSQL_PORT}/${MYSQL_DATABASE}?useUnicode=true&characterEncoding=utf8mb4&serverTimezone=Asia/Shanghai
    username: ${MYSQL_USERNAME}
    password: ${MYSQL_PASSWORD}
  data:
    redis:
      host: ${REDIS_HOST}
      port: ${REDIS_PORT}
      password: ${REDIS_PASSWORD}
      database: ${REDIS_DB}

jwt:
  secret: ${JWT_SECRET}
  expire: ${JWT_EXPIRE}
  refresh-expire: ${JWT_REFRESH_EXPIRE}

mybatis-plus:
  configuration:
    log-impl: org.apache.ibatis.logging.nologging.NoLoggingImpl
```

生产环境通过系统环境变量或 `.env` 注入：

```env
MYSQL_HOST=127.0.0.1
MYSQL_PORT=3306
MYSQL_USERNAME=root
MYSQL_PASSWORD=123456
MYSQL_DATABASE=
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=5
JWT_SECRET=your-jwt-secret-key
JWT_EXPIRE=7200
JWT_REFRESH_EXPIRE=604800
```

### 1.4 PHP 后端（Laravel）

Laravel 原生使用 `.env`，创建 `.env` 和 `.env.production`：

```env
APP_NAME=YourApp
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8080

# Server
SERVER_PORT=8080

# MySQL
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=
DB_USERNAME=root
DB_PASSWORD=123456

# Redis
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=5

# JWT
JWT_SECRET=your-jwt-secret-key
JWT_EXPIRE=7200
JWT_REFRESH_EXPIRE=604800

# Cache & Session
CACHE_DRIVER=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis
```

---

## 二、前端环境变量

### 2.1 Vue 项目（Vite）

创建文件：`.env` 和 `.env.production`

```env
VITE_API_BASE_URL=http://127.0.0.1:8080
```

生产环境（`.env.production`）：

```env
VITE_API_BASE_URL=https://your-api-domain.com
```

---

## 三、小程序环境变量

创建文件：`env.js`

```javascript
module.exports = {
  // 后端 API 基础地址
  baseUrl: 'http://localhost:8080',
  // baseUrl: 'https://your-api-domain.com',

  // 环境标识
  env: 'development'
  // env: 'production'
}
```

> 切换环境时，注释/取消注释对应配置行

---

## 四、shared 层配置常量

shared 中不存储环境相关配置，只存储业务常量：

```typescript
// shared/constants/config.ts
export const ORDER_STATUS = {
  PENDING: 'pending',
  PAID: 'paid',
  SHIPPED: 'shipped',
  COMPLETED: 'completed',
  CANCELLED: 'cancelled',
} as const

export const MAX_RETRY_COUNT = 3
export const PAGE_SIZE = 20
```

环境相关配置由各端自行管理，shared 只关心业务规则。
