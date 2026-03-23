# 智能任务管理App 技术方案

**文档版本**：V1.0
**编写人**：xiaoyang
**日期**：2026年3月

---

## 一、项目概述

本技术方案针对智能任务管理App的MVP版本，基于后端需求文档进行分析设计，采用前后端分离架构，聚焦核心功能实现，确保项目低成本快速上线。

---

## 二、MVP功能范围

### 2.1 一期核心功能

| 模块 | 功能点 | 优先级 |
|------|--------|--------|
| 账号与安全 | 用户注册、登录（Sa-Token）、密码修改、绑定手机号 | P0 |
| 任务管理 | 创建/更新/删除任务、设置提醒时间、重复周期、优先级 | P0 |
| AI智能创建 | 文本解析识别任务信息、时间表达式提取、关键词识别 | P0 |
| 任务列表 | 按时间/标签/状态筛选、搜索、排序展示 | P0 |
| 消息提醒 | 定时扫描待办、触发推送通知 | P0 |
| 个人主页 | 头像、昵称、等级、陪伴时长、完成任务数 | P1 |
| **后台管理** | 用户管理、任务管理、基础统计、系统配置 | P1 |

---

## 三、技术架构设计

### 3.1 整体架构

```
┌─────────────────────────────────────────────────────────────┐
│                       用户端 (App/Web)                        │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTPS
┌──────────────────────────▼──────────────────────────────────┐
│                 Nginx (负载均衡 + 静态资源 + SSL)               │
│              upstream backend { server ip:port; }             │
└──────────────────────────┬──────────────────────────────────┘
                           │
           ┌───────────────┴───────────────┐
           │                               │
┌──────────▼──────────┐         ┌─────────▼─────────┐
│   Spring Boot      │   ...   │  Spring Boot      │
│   后端实例1        │         │  后端实例N        │
│   (8080)           │         │  (8080)           │
│   - Sa-Token       │         │  - Sa-Token       │
│   - Redisson       │         │  - Redisson       │
│   - Scheduler      │         │  - Scheduler      │
└─────────┬───────────┘         └─────────┬─────────┘
          │                               │
          └───────────────┬───────────────┘
                          │
┌────────────────────────▼──────────────────────────────────┐
│                      Redis (Sentinel)                       │
│    Token存储 │ 分布式锁(Redisson) │ 缓存 │ Session         │
└──────────────────────────┬─────────────────────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
┌───────▼───────┐  ┌───────▼───────┐  ┌──────▼──────┐
│   MySQL 8.0   │  │    Druid      │  │ 第三方服务   │
│   主从集群    │  │  连接池监控   │  │ 通义千问AI  │
└───────────────┘  └───────────────┘  └─────────────┘
```

### 3.2 部署架构（多实例）

| 组件 | 配置 | 说明 |
|------|------|------|
| 云服务器 | 4核8G × 2-4台 | 弹性伸缩 |
| 系统 | CentOS 8 / Ubuntu 22.04 | - |
| Nginx | 1.24+ | 负载均衡、反向代理、静态资源 |
| Java | OpenJDK 17 | 运行Spring Boot多实例 |
| MySQL | 8.0 主从 | 主从复制，读写分离 |
| Redis | 6.0+ Sentinel | 高可用分布式缓存 + 分布式锁 |
| Druid | 1.2.x | 数据库连接池 + SQL监控 |

### 3.3 目录结构

```
/home/app/
├── backend/              # 后端项目（多实例部署）
│   ├── target/
│   ├── *.jar
│   └── logs/             # 日志目录
├── frontend/             # 前端构建产物
│   └── dist/
├── nginx/
│   ├── nginx.conf        # 负载均衡配置
│   ├── logs/             # Nginx日志
│   └── ssl/              # 证书
├── redis/                # Redis配置
│   └── sentinel.conf
└── scripts/
    └── start.sh          # 启动脚本
```

---

## 四、技术选型

### 4.1 后端技术栈

| 技术 | 版本 | 说明 |
|------|------|------|
| Spring Boot | 3.3.x | 主流Web框架 |
| Sa-Token | 1.39.x | 轻量级认证框架（支持分布式） |
| MyBatis Plus | 3.5.x | ORM框架 |
| Druid | 1.2.x | 数据库连接池（监控SQL） |
| MySQL Driver | 8.x | 数据库驱动 |
| Redis | 6.x | 缓存、Session |
| Redisson | 3.23.x | 分布式锁客户端 |
| Logback + SLF4J | 1.2.x / 2.0.x | 日志框架 |
| Lombok | 1.18.x | 简化代码 |
| Hutool | 5.x | 工具集 |
| Spring Scheduler | - | 定时任务（内置） |

### 4.2 前端技术栈

| 技术 | 版本 | 说明 |
|------|------|------|
| Vue | 3.4+ | 渐进式框架 |
| Vite | 5.x | 构建工具 |
| Vue Router | 4.x | 路由管理 |
| Pinia | 2.x | 状态管理 |
| Element Plus | 2.x | UI组件库 |
| Axios | 1.x | HTTP请求 |
| dayjs | 1.x | 日期处理 |

### 4.3 第三方服务

| 服务 | 用途 | 成本 |
|------|------|------|
| 阿里云通义千问 | AI文本解析 | 按调用量付费 |
| 极光/个推 | 消息推送 | 免费额度 |
| 阿里云OSS | 文件存储 | 按量付费 |

### 4.4 选型理由

1. **Spring Boot + MyBatis Plus**：Java生态成熟方案，开发效率高
2. **Vue3 + Vite**：现代前端框架，热更新快，开发体验好
3. **Redis**：单机部署成本低，满足缓存+Session+分布式锁需求
4. **Nginx**：轻量级反向代理，静态资源托管
5. **通义千问**：国内AI API，稳定可靠，成本可控

---

## 五、核心模块设计

### 5.1 用户模块

#### 5.1.1 认证方案（Sa-Token）

Sa-Token是一套轻量级的Java认证框架，主要特点：
- 支持Token认证、JWT、Session三种模式
- 内置Redis分布式Session
- 支持OAuth2.0、SSO单点登录
- 注解式权限验证
- 国产开源，文档完善

#### 5.1.2 业务流程

```
用户注册 → 验证码校验 → 创建用户 → 返回Token
用户登录 → 账号密码校验 → 返回Token（Sa-Token）
修改密码 → 旧密码校验 → 更新密码
绑定手机 → 验证码校验 → 更新手机号
```

#### 5.1.3 安全设计

- 密码使用BCrypt加密存储
- Sa-Token Token有效期：独立Token机制，支持自动续期
- 敏感操作需携带Token
- 接口限流：同一IP 60次/分钟
- 支持多实例部署：Token存储Redis，支持分布式Session

### 5.2 任务模块

#### 5.2.1 业务流程

```
创建任务 → 参数校验 → AI解析(可选) → 保存任务 → 返回结果
更新任务 → 参数校验 → 更新任务 → 同步状态 → 返回结果
删除任务 → 软删除(更新状态) → 返回结果
完成任务 → 状态变更 → 更新统计数据 → 返回结果
```

#### 5.2.2 AI解析流程

```
用户输入文本 → 调用AI API → 解析返回结果
                ↓
提取信息：标题、截止时间、优先级、标签
                ↓
生成结构化任务 → 保存到数据库
```

#### 5.2.3 AI提示词设计

```
你是一个任务解析助手，请从以下文本中提取任务信息：
文本：{userInput}
请返回JSON格式：
{
  "title": "任务标题",
  "dueDate": "截止日期(YYYY-MM-DD HH:mm)",
  "priority": "high/medium/low",
  "tags": ["标签1", "标签2"]
}
```

### 5.3 消息提醒模块

#### 5.3.1 业务流程

```
定时任务(每分钟) → 查询待提醒任务 → 过滤已提醒任务
    → 发送推送通知 → 记录提醒日志 → 更新任务状态
```

#### 5.3.2 分布式定时任务设计

使用Spring Scheduler + Redisson分布式锁实现：

```java
@Configuration
@EnableScheduling
public class TaskScheduleConfig {
    // 分布式锁配置
    @Bean
    public RedissonClient redissonClient() {
        Config config = new Config();
        config.useSingleServer().setAddress("redis://127.0.0.1:6379");
        return Redisson.create(config);
    }
}

// 定时任务示例
@Component
public class TaskRemindScheduler {
    
    @Autowired
    private RedissonClient redissonClient;
    
    @Scheduled(cron = "0 * * * * ?")
    public void processReminders() {
        // 获取分布式锁，确保多实例只有一个执行
        RLock lock = redissonClient.getLock("lock:task:remind");
        
        try {
            // 尝试获取锁，等待10秒，锁持有60秒
            if (lock.tryLock(10, 60, TimeUnit.SECONDS)) {
                try {
                    // 1. 查询待提醒任务
                    List<Task> tasks = taskService.findTasksToRemind();
                    
                    // 2. 遍历发送通知
                    for (Task task : tasks) {
                        pushService.send(task);
                        taskMapper.updateRemindSent(task.getId());
                    }
                } finally {
                    lock.unlock();
                }
            }
            // 未获取到锁的实例直接跳过
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

#### 5.3.3 分布式锁设计（Redisson）

使用Redisson实现分布式锁：

```java
@Service
public class DistributedLockService {
    
    @Autowired
    private RedissonClient redissonClient;
    
    /**
     * 执行分布式锁操作
     */
    public <T> T executeWithLock(String lockKey, long waitTime, long leaseTime, 
                                 TimeUnit unit, Callable<T> task) {
        RLock lock = redissonClient.getLock(lockKey);
        try {
            if (lock.tryLock(waitTime, leaseTime, unit)) {
                try {
                    return task.call();
                } finally {
                    if (lock.isHeldByCurrentThread()) {
                        lock.unlock();
                    }
                }
            }
            throw new RuntimeException("获取锁失败: " + lockKey);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new RuntimeException("获取锁被中断", e);
        }
    }
}
```

> Redisson特点：
> - 支持可重入锁、公平锁、读写锁
> - 自动续期（看门狗机制）
> - 底层使用Lua脚本，保证原子性
> - 完美支持Spring Boot自动配置

### 5.4 个人主页模块

#### 5.4.1 等级计算规则

```
陪伴时长 = 用户累计在线时间（分钟）
完成任务数 = 用户已完成任务总数

等级 = 陪伴时长 / 60 + 完成任务数 / 10 + 1
等级上限 = 10级

等级名称：
1-3: 初级陪伴
4-6: 中级陪伴
7-9: 高级陪伴
10: 至尊陪伴
```

---

## 五点五、后台管理系统设计

### 5.5.1 一期功能范围

基于需求文档分析，将以下后台管理功能纳入MVP一期：

| 模块 | 功能点 | 说明 |
|------|--------|------|
| **用户管理** | 查看用户列表、查看用户详情、禁用/启用账号、手动修改等级 | 核心用户管控 |
| **任务管理** | 查看任务列表、按条件筛选、编辑任务、删除任务 | 任务数据维护 |
| **基础统计** | 用户统计、任务统计、日活/周活/月活 | 运营数据看板 |
| **系统配置** | 等级规则配置、提醒模板配置、推送开关配置 | 基础运营配置 |

### 5.5.2 功能详情

#### 5.5.2.1 用户管理

| 功能 | 描述 |
|------|------|
| 用户列表 | 支持分页查询、按昵称/手机号搜索、按状态筛选 |
| 用户详情 | 查看用户ID、昵称、头像、等级、注册时间、最后登录时间、完成任务数、陪伴时长 |
| 账号状态 | 支持禁用/启用用户账号（禁用后用户无法登录） |
| 等级修改 | 管理员手动调整用户等级 |

#### 5.5.2.2 任务管理

| 功能 | 描述 |
|------|------|
| 任务列表 | 查看所有用户创建的任务，支持分页 |
| 条件筛选 | 按用户ID、任务状态（pending/completed/archived）、时间范围、来源类型筛选 |
| 任务编辑 | 修改任务标题、内容、截止时间、优先级、状态 |
| 任务删除 | 软删除/硬删除任务 |

#### 5.5.2.3 基础统计

| 指标 | 描述 |
|------|------|
| 用户总数 | 累计注册用户数 |
| 活跃用户 | 今日/本周/本月活跃用户数 |
| 任务统计 | 今日/本周/本月创建任务数、完成任务数 |
| AI使用 | AI创建任务占比 |

#### 5.5.2.4 系统配置

| 功能 | 描述 |
|------|------|
| 等级规则 | 配置各等级名称、经验值阈值 |
| 提醒模板 | 配置系统提醒文案模板 |
| 推送开关 | 全局开启/关闭推送通知 |

### 5.5.3 管理员账号

MVP一期采用简化的权限模型：
- 仅支持两种角色：**超级管理员** 和 **普通用户**
- 超级管理员默认账号：`admin`（初始密码由配置管理）
- 超级管理员拥有全部后台管理权限
- 无需复杂的RBAC，一期通过硬编码判断角色

```java
// 简化的权限判断示例
public boolean isAdmin(Long userId) {
    return adminService.isSuperAdmin(userId);
}
```

## 六、数据库设计

### 6.1 核心表结构

#### 6.1.1 用户表 (user)

```sql
CREATE TABLE `user` (
  `id` BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '用户ID',
  `username` VARCHAR(50) NOT NULL UNIQUE COMMENT '用户名',
  `password` VARCHAR(100) NOT NULL COMMENT '密码(Bcrypt加密)',
  `nickname` VARCHAR(50) COMMENT '昵称',
  `avatar_url` VARCHAR(500) COMMENT '头像URL',
  `phone` VARCHAR(20) UNIQUE COMMENT '手机号',
  `email` VARCHAR(100) COMMENT '邮箱',
  `level` TINYINT DEFAULT 1 COMMENT '等级(1-10)',
  `level_name` VARCHAR(50) DEFAULT '初级陪伴' COMMENT '等级名称',
  `status` TINYINT DEFAULT 1 COMMENT '状态:1正常 0禁用',
  `total_minutes` INT DEFAULT 0 COMMENT '总陪伴时长(分钟)',
  `completed_tasks` INT DEFAULT 0 COMMENT '已完成任务数',
  `active_days` INT DEFAULT 0 COMMENT '活跃天数',
  `register_time` DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '注册时间',
  `last_login_time` DATETIME COMMENT '最后登录时间',
  `create_time` DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  `deleted` TINYINT DEFAULT 0 COMMENT '逻辑删除:0未删除 1已删除',
  -- 约束
  CONSTRAINT `chk_user_level` CHECK (`level` BETWEEN 1 AND 10),
  CONSTRAINT `chk_user_status` CHECK (`status` IN (0, 1)),
  
  -- 索引
  INDEX `idx_username` (`username`),
  INDEX `idx_phone` (`phone`),
  INDEX `idx_register_time` (`register_time`),
  INDEX `idx_last_login` (`last_login_time`),
  INDEX `idx_status` (`status`),
  INDEX `idx_level` (`level`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='用户表';
```

#### 6.1.2 任务表 (task)

```sql
CREATE TABLE `task` (
  `id` BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '任务ID',
  `user_id` BIGINT NOT NULL COMMENT '创建者ID',
  `title` VARCHAR(200) NOT NULL COMMENT '任务标题',
  `content` TEXT COMMENT '任务正文',
  `category` VARCHAR(50) COMMENT '分类',
  `priority` ENUM('high', 'medium', 'low') DEFAULT 'medium' COMMENT '优先级',
  `due_date` DATETIME COMMENT '截止日期',
  `remind_time` DATETIME COMMENT '提醒时间',
  `repeat_rule` VARCHAR(50) COMMENT '重复规则',
  `status` ENUM('pending', 'in_progress', 'completed', 'archived') 
           DEFAULT 'pending' COMMENT '状态',
  `source_type` ENUM('AI', 'MANUAL') DEFAULT 'MANUAL' COMMENT '来源',
  `source_id` VARCHAR(100) COMMENT '来源ID',
  `tags` JSON COMMENT '标签(JSON数组)',
  `ai_parsed` TINYINT DEFAULT 0 COMMENT '是否AI解析',
  `ai_title` VARCHAR(200) COMMENT 'AI提取标题',
  `ai_time` DATETIME COMMENT 'AI识别时间',
  `remind_sent` TINYINT DEFAULT 0 COMMENT '是否已发送提醒',
  `create_time` DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  `deleted` TINYINT DEFAULT 0 COMMENT '逻辑删除:0未删除 1已删除',
 
 
  
  -- 索引
  INDEX `idx_user_id` (`user_id`),
  INDEX `idx_status` (`status`),
  INDEX `idx_due_date` (`due_date`),
  INDEX `idx_remind_time` (`remind_time`),
  INDEX `idx_category` (`category`),
  INDEX `idx_priority` (`priority`),
  INDEX `idx_create_time` (`create_time`),
  INDEX `idx_ai_parsed` (`ai_parsed`),
  INDEX `idx_source_type` (`source_type`),
  -- 复合索引优化常用查询
  INDEX `idx_user_status_due` (`user_id`, `status`, `due_date`),
  INDEX `idx_remind_scan` (`remind_time`, `remind_sent`, `status`),
  INDEX `idx_user_category` (`user_id`, `category`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='任务表';
```

#### 6.1.3 验证码表 (verify_code)

```sql
CREATE TABLE `verify_code` (
  `id` BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT 'ID',
  `phone` VARCHAR(20) NOT NULL COMMENT '手机号',
  `code` VARCHAR(10) NOT NULL COMMENT '验证码',
  `type` ENUM('login', 'bind', 'reset') DEFAULT 'login' COMMENT '类型',
  `expire_time` DATETIME NOT NULL COMMENT '过期时间',
  `used` TINYINT DEFAULT 0 COMMENT '是否使用:0未使用 1已使用',
  `create_time` DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  
  -- 索引
  INDEX `idx_phone_code` (`phone`, `code`, `used`),
  INDEX `idx_phone_type` (`phone`, `type`),
  INDEX `idx_expire_time` (`expire_time`),
  INDEX `idx_create_time` (`create_time`),
  INDEX `idx_used_expire` (`used`, `expire_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='验证码表';
```

#### 6.1.4 任务提醒日志表 (task_remind_log)

```sql
CREATE TABLE `task_remind_log` (
  `id` BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '日志ID',
  `task_id` BIGINT NOT NULL COMMENT '任务ID',
  `user_id` BIGINT NOT NULL COMMENT '用户ID',
  `remind_time` DATETIME COMMENT '提醒时间',
  `push_status` ENUM('SUCCESS', 'FAIL') COMMENT '推送状态',
  `error_msg` TEXT COMMENT '错误信息',
  `create_time` DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  
  
  -- 索引
  INDEX `idx_task_id` (`task_id`),
  INDEX `idx_user_id` (`user_id`),
  INDEX `idx_remind_time` (`remind_time`),
  INDEX `idx_push_status` (`push_status`),
  INDEX `idx_create_time` (`create_time`),
  -- 复合索引
  INDEX `idx_task_time` (`task_id`, `create_time`),
  INDEX `idx_user_time` (`user_id`, `create_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='任务提醒日志表';
```


### 6.2 缓存设计

| Key | Value | TTL | 说明 |
|-----|-------|-----|------|
| user:info:{id} | User对象 | 30分钟 | 用户信息缓存 |
| task:list:{userId} | 任务列表JSON | 5分钟 | 任务列表缓存 |
| code:{phone}:{type} | 验证码 | 5分钟 | 验证码缓存 |

---

## 七、API接口设计

### 7.1 接口规范

- 基础路径：`/api/v1`
- 认证方式：Bearer Token
- 请求格式：JSON
- 响应格式：`{code, message, data}`

### 7.2 核心接口列表

#### 7.2.1 用户模块

| 方法 | 路径 | 说明 | 认证 |
|------|------|------|------|
| POST | /user/register | 用户注册 | 否 |
| POST | /user/login | 用户登录 | 否 |
| POST | /user/logout | 用户登出 | 是 |
| GET | /user/info | 获取用户信息 | 是 |
| PUT | /user/info | 更新用户信息 | 是 |
| PUT | /user/password | 修改密码 | 是 |
| POST | /user/sendCode | 发送验证码 | 否 |
| POST | /user/bindPhone | 绑定手机号 | 是 |

#### 7.2.2 任务模块

| 方法 | 路径 | 说明 | 认证 |
|------|------|------|------|
| POST | /task/create | 创建任务 | 是 |
| PUT | /task/{id} | 更新任务 | 是 |
| DELETE | /task/{id} | 删除任务(软删除) | 是 |
| GET | /task/{id} | 获取任务详情 | 是 |
| GET | /task/list | 获取任务列表 | 是 |
| PUT | /task/{id}/status | 更新任务状态 | 是 |
| POST | /task/ai-parse | AI解析文本创建任务 | 是 |

#### 7.2.3 提醒模块

| 方法 | 路径 | 说明 | 认证 |
|------|------|------|------|
| GET | /remind/settings | 获取提醒设置 | 是 |
| PUT | /remind/settings | 更新提醒设置 | 是 |

#### 7.2.4 统计模块

| 方法 | 路径 | 说明 | 认证 |
|------|------|------|------|
| GET | /stats/homepage | 获取主页统计数据 | 是 |
| GET | /stats/tasks | 获取任务统计数据 | 是 |

#### 7.2.5 后台管理模块（需管理员权限）

| 方法 | 路径 | 说明 | 认证 |
|------|------|------|------|
| POST | /admin/login | 管理员登录 | 否 |
| GET | /admin/user/list | 用户列表查询 | 管理员 |
| GET | /admin/user/{id} | 用户详情 | 管理员 |
| PUT | /admin/user/{id}/status | 禁用/启用用户 | 管理员 |
| PUT | /admin/user/{id}/level | 修改用户等级 | 管理员 |
| GET | /admin/task/list | 任务列表查询 | 管理员 |
| PUT | /admin/task/{id} | 编辑任务 | 管理员 |
| DELETE | /admin/task/{id} | 删除任务 | 管理员 |
| GET | /admin/stats/overview | 运营概览统计 | 管理员 |
| GET | /admin/stats/users | 用户统计 | 管理员 |
| GET | /admin/stats/tasks | 任务统计 | 管理员 |
| GET | /admin/config/level | 获取等级配置 | 管理员 |
| PUT | /admin/config/level | 更新等级配置 | 管理员 |
| GET | /admin/config/remind | 获取提醒配置 | 管理员 |
| PUT | /admin/config/remind | 更新提醒配置 | 管理员 |

### 7.3 响应示例

```json
// 成功响应
{
  "code": 200,
  "message": "success",
  "data": {
    "id": 1,
    "nickname": "张三"
  }
}

// 失败响应
{
  "code": 400,
  "message": "参数错误",
  "data": null
}

// 分页响应
{
  "code": 200,
  "message": "success",
  "data": {
    "list": [],
    "total": 100,
    "page": 1,
    "pageSize": 20
  }
}
```

---

## 八、部署方案

### 8.1 环境准备

```bash
# 1. 安装Java
yum install -y java-17-openjdk java-17-openjdk-devel

# 2. 安装MySQL
yum install -y mysql-server

# 3. 安装Redis
yum install -y redis

# 4. 安装Nginx
yum install -y nginx
```

### 8.2 启动脚本

```bash
#!/bin/bash
# start.sh

# 后端多实例启动（示例：启动2个实例）
for port in 8080 8081; do
    nohup java -jar -Xms512m -Xmx1024m \
        -Dserver.port=$port \
        -Dspring.data.redis.host=127.0.0.1 \
        -Dspring.data.redis.port=6379 \
        /home/app/backend/backend.jar > /home/app/backend/logs/app-$port.log 2>&1 &
    echo "Started backend on port $port"
done

# Nginx负载均衡
nginx -c /home/app/nginx/nginx.conf
```

### 8.3 Nginx配置（负载均衡）

```nginx
upstream backend {
    server 127.0.0.1:8080 weight=1;
    server 127.0.0.1:8081 weight=1;
    # 可添加更多后端实例
    keepalive 32;
}

server {
    listen 80;
    server_name api.example.com;

    location / {
        root /home/app/frontend/dist;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_connect_timeout 30s;
        proxy_read_timeout 60s;
    }

    # 健康检查
    location /health {
        proxy_pass http://backend/health;
    }
}
```

---

## 九、高可用与扩展性设计

| 9.1 高可用设计

| 措施 | 说明 |
|------|------|
| 负载均衡 | Nginx多实例负载，避免单点 |
| 健康检查 | Spring Boot Actuator + Nginx健康探测 |
| 进程守护 | supervisor管理多实例进程 |
| 日志管理 | Logback日志轮转 + SLF4J统一日志 |
| 数据备份 | 每日凌晨自动备份MySQL |
| 接口限流 | Nginx层限流 + 分布式限流 |
| Redis高可用 | Redis Sentinel |
| Druid监控 | SQL监控、性能分析 |
| Redisson锁 | 分布式锁保证任务不重复 |

### 9.2 扩展性设计

| 方向 | 预留方案 |
|------|----------|
| 水平扩展 | Nginx负载多实例，Session入Redis |
| 数据库扩展 | 预留分库分表接口 |
| AI扩展 | 抽象AI服务接口，支持多提供商 |
| 消息队列 | 预留消息队列接入点（当前同步） |
| 缓存扩展 | Redis Cluster预留配置 |

### 9.3 性能优化

| 优化点 | 方案 |
|--------|------|
| 接口响应 | 热点数据Redis缓存 |
| 数据库 | 索引优化、SQL审查 |
| 前端资源 | CDN加速、Gzip压缩 |
| AI调用 | 结果缓存、异步处理 |

---


## 十、风险与应对

| 风险 | 影响 | 应对方案 |
|------|------|----------|
| AI调用超时 | 用户体验 | 增加超时限制，失败降级为手动输入 |
| 并发量超预期 | 服务不可用 | 快速扩容+限流降级 |
| 数据丢失 | 业务损失 | 每日备份+binlog恢复 |
| 接口被攻击 | 业务受损 | 限流+IP封禁 |

---

## 十一、总结

本技术方案基于MVP原则，采用Spring Boot + Vue3前后端分离架构，支持多实例部署。核心功能聚焦用户体系、任务管理、AI解析、消息提醒四大模块。

**技术亮点：**
- 认证：Sa-Token框架，Token存储于Redis，支持分布式Session
- 日志：Logback + SLF4J统一日志管理，支持日志轮转
- 数据库：Druid连接池，提供SQL监控和性能分析
- 分布式锁：Redisson客户端，保证多实例任务不重复执行
- 定时任务：Spring Scheduler + Redisson分布式锁，轻量级实现

架构设计充分考虑扩展性，为后续功能迭代和性能优化奠定基础。

---
