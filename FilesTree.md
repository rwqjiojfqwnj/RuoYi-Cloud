# RuoYi-Cloud 项目结构说明

## 1. 宏观定位

本仓库是 **RuoYi-Cloud 3.6.8 Spring Boot 2 版本**，采用前后端分离的微服务架构。

- 后端：Java 8、Spring Boot 2.7.18、Spring Cloud 2021.0.9
- 微服务组件：Spring Cloud Alibaba、Nacos、Sentinel、Seata
- 数据与缓存：MySQL、Redis
- 前端：Vue 2.6、Vue Router 3、Vuex 3、Element UI
- 构建工具：后端 Maven，前端 Vue CLI
- 部署方式：Docker Compose、独立 Dockerfile、批处理脚本

## 2. 项目目录树

> 目录树聚焦架构和模块职责，省略 Java 包下的大量具体类、前端组件文件以及构建产物。

```text
RuoYi-Cloud/
├── pom.xml                              # Maven 根聚合工程与统一依赖版本管理
├── README.md                            # 项目介绍、版本分支与功能说明
├── LICENSE                              # 开源许可证
├── FilesTree.md                         # 项目结构分析文档
│
├── ruoyi-gateway/                       # API 网关服务，默认端口 8080
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/ruoyi/gateway/
│       │   ├── RuoYiGatewayApplication.java
│       │   ├── config/                  # 网关、验证码、OpenAPI 等配置
│       │   ├── filter/                  # 鉴权、验证码、黑名单、XSS 过滤器
│       │   ├── handler/                 # 异常、降级和验证码处理器
│       │   └── service/                 # 网关领域服务
│       └── resources/
│           ├── bootstrap.yml            # Nacos、服务名及启动配置
│           └── logback.xml              # 日志配置
│
├── ruoyi-auth/                          # 统一认证中心，默认端口 9200
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/ruoyi/auth/
│       │   ├── RuoYiAuthApplication.java
│       │   ├── controller/              # 登录、登出、刷新令牌等认证接口
│       │   ├── service/                 # 登录、密码校验、日志记录
│       │   └── form/                    # 登录、注册、解锁等请求模型
│       └── resources/
│           ├── bootstrap.yml
│           └── logback.xml
│
├── ruoyi-api/                           # 微服务间远程调用契约
│   ├── pom.xml
│   └── ruoyi-api-system/
│       ├── pom.xml
│       └── src/main/
│           ├── java/com/ruoyi/system/api/
│           │   ├── RemoteUserService.java
│           │   ├── RemoteLogService.java
│           │   ├── RemoteFileService.java
│           │   ├── domain/              # 跨服务传输的系统领域对象
│           │   ├── factory/             # Feign 降级工厂
│           │   └── model/               # 登录用户等远程调用模型
│           └── resources/META-INF/      # Spring Boot 自动配置声明
│
├── ruoyi-common/                        # 后端公共基础能力聚合模块
│   ├── pom.xml
│   ├── ruoyi-common-core/               # 核心工具、常量、异常、通用模型
│   ├── ruoyi-common-security/           # 鉴权上下文、令牌及安全工具
│   ├── ruoyi-common-redis/              # Redis 缓存封装
│   ├── ruoyi-common-log/                # 操作日志、登录日志与异步记录
│   ├── ruoyi-common-swagger/            # SpringDoc/OpenAPI 配置
│   ├── ruoyi-common-datascope/          # 数据权限范围控制
│   ├── ruoyi-common-datasource/         # 动态多数据源支持
│   ├── ruoyi-common-seata/              # Seata 分布式事务支持
│   └── ruoyi-common-sensitive/          # 敏感数据脱敏
│
├── ruoyi-modules/                       # 核心业务微服务聚合模块
│   ├── pom.xml
│   ├── ruoyi-system/                    # 系统管理服务，默认端口 9201
│   │   └── src/main/
│   │       ├── java/com/ruoyi/system/
│   │       │   ├── RuoYiSystemApplication.java
│   │       │   ├── controller/          # 用户、角色、菜单、部门等 REST 接口
│   │       │   ├── service/             # 业务接口
│   │       │   ├── service/impl/        # 业务实现
│   │       │   ├── mapper/              # MyBatis Mapper 接口
│   │       │   └── domain/              # 实体、VO 及关联模型
│   │       └── resources/
│   │           ├── mapper/system/       # MyBatis XML 映射
│   │           └── bootstrap.yml
│   ├── ruoyi-gen/                       # 代码生成服务，默认端口 9202
│   │   └── src/main/
│   │       ├── java/                    # 表结构解析与代码生成逻辑
│   │       └── resources/               # Mapper、模板和服务配置
│   ├── ruoyi-job/                       # Quartz 定时任务服务，默认端口 9203
│   │   └── src/main/
│   │       ├── java/                    # 任务管理、调度与执行日志
│   │       └── resources/
│   └── ruoyi-file/                      # 文件服务，默认端口 9300
│       └── src/main/
│           ├── java/                    # 本地、FastDFS、MinIO 文件处理
│           └── resources/
│
├── ruoyi-visual/                        # 可视化运维服务聚合模块
│   ├── pom.xml
│   └── ruoyi-monitor/                   # Spring Boot Admin 监控中心，端口 9100
│       └── src/main/
│           ├── java/com/ruoyi/modules/monitor/
│           │   ├── RuoYiMonitorApplication.java
│           │   └── config/              # 监控中心安全配置
│           └── resources/
│
├── ruoyi-ui/                            # Vue 2 管理后台
│   ├── package.json                     # 前端依赖和构建命令
│   ├── vue.config.js                    # Vue CLI、代理和打包配置
│   ├── babel.config.js
│   ├── public/                          # 静态公开资源
│   ├── build/                           # 前端构建辅助脚本
│   ├── bin/                             # Windows 启动与打包脚本
│   └── src/
│       ├── main.js                      # 前端应用入口
│       ├── App.vue                      # 根组件
│       ├── api/                         # 后端接口封装
│       │   ├── system/                  # 系统管理接口
│       │   ├── monitor/                 # 监控与任务接口
│       │   └── tool/                    # 代码生成接口
│       ├── views/                       # 页面视图
│       │   ├── system/                  # 用户、角色、菜单等系统页面
│       │   ├── monitor/                 # 在线用户、任务、日志页面
│       │   ├── tool/                    # 代码生成和表单构建页面
│       │   ├── dashboard/               # 首页仪表盘
│       │   └── error/                   # 401、404 页面
│       ├── components/                  # 通用业务组件
│       ├── layout/                      # 后台整体布局
│       ├── router/                      # 路由定义与动态路由
│       ├── store/                       # Vuex 状态管理
│       ├── directive/                   # 权限、拖拽等自定义指令
│       ├── plugins/                     # 全局插件
│       ├── utils/                       # 请求、权限、字典等工具
│       └── assets/                      # 样式、图片和 SVG 图标
│
├── docker/                              # 容器化部署资源
│   ├── docker-compose.yml               # 服务编排
│   ├── deploy.sh                        # 部署脚本
│   ├── copy.sh                          # 构建产物复制脚本
│   ├── mysql/                           # MySQL 镜像与初始化数据
│   ├── redis/                           # Redis 镜像与配置
│   ├── nacos/                           # Nacos 镜像与配置
│   ├── nginx/                           # Nginx 镜像与反向代理配置
│   └── ruoyi/                           # 各 Java 微服务 Dockerfile
│
├── sql/                                 # 数据库初始化与升级脚本
│   ├── ry_20260417.sql                  # RuoYi 业务数据库脚本
│   ├── ry_config_20250902.sql           # Nacos 配置数据库脚本
│   ├── ry_seata_20210128.sql            # Seata 数据库脚本
│   └── quartz.sql                       # Quartz 定时任务表结构
│
├── bin/                                 # Windows 本地运行与构建脚本
│   ├── package.bat
│   ├── clean.bat
│   ├── run-gateway.bat
│   ├── run-auth.bat
│   └── run-modules-*.bat
│
├── .github/                             # GitHub 工作流或仓库配置
└── .codegraph/                          # CodeGraph 本地索引数据
```

## 3. 拓扑映射

```mermaid
flowchart LR
    U["用户浏览器"] --> UI["ruoyi-ui<br/>Vue 2"]
    UI --> GW["ruoyi-gateway<br/>统一网关"]
    GW --> AUTH["ruoyi-auth<br/>认证中心"]
    GW --> SYS["ruoyi-system<br/>系统管理"]
    GW --> GEN["ruoyi-gen<br/>代码生成"]
    GW --> JOB["ruoyi-job<br/>定时任务"]
    GW --> FILE["ruoyi-file<br/>文件服务"]
    GW --> MON["ruoyi-monitor<br/>监控中心"]

    AUTH --> API["ruoyi-api-system<br/>Feign 契约"]
    SYS --> API
    GEN --> API
    JOB --> API
    FILE --> API

    AUTH --> COMMON["ruoyi-common-*<br/>公共基础能力"]
    SYS --> COMMON
    GEN --> COMMON
    JOB --> COMMON
    FILE --> COMMON

    GW --> NACOS["Nacos<br/>注册中心/配置中心"]
    AUTH --> NACOS
    SYS --> NACOS
    GEN --> NACOS
    JOB --> NACOS
    FILE --> NACOS

    COMMON --> REDIS["Redis"]
    SYS --> MYSQL["MySQL"]
    GEN --> MYSQL
    JOB --> MYSQL
    COMMON --> SEATA["Seata"]
```

## 4. 典型业务调用链

```text
浏览器页面
  → ruoyi-ui/src/api 中的接口封装
  → ruoyi-gateway 路由与安全过滤
  → ruoyi-auth 完成身份认证，或转发至具体业务服务
  → Controller 接收请求
  → Service / ServiceImpl 编排业务
  → Mapper + Mapper XML 访问数据库
  → 通过 ruoyi-api-system 调用其他微服务
  → 返回统一响应对象
```

后端业务模块通常遵循以下分层：

```text
Controller
  └── Service
      └── ServiceImpl
          └── Mapper
              └── MyBatis XML
                  └── MySQL
```

## 5. 业务解构

| 业务域 | 主要模块 | 核心职责 |
| --- | --- | --- |
| 访问入口 | `ruoyi-gateway` | 动态路由、统一鉴权、验证码、黑名单、限流降级 |
| 身份认证 | `ruoyi-auth` | 登录、注册、令牌生成、密码校验、登录日志 |
| 系统管理 | `ruoyi-system` | 用户、角色、部门、岗位、菜单、字典、参数、通知和日志 |
| 开发工具 | `ruoyi-gen` | 数据库表导入、代码模板生成、CRUD 代码下载 |
| 任务调度 | `ruoyi-job` | Quartz 任务配置、执行、暂停恢复和任务日志 |
| 文件管理 | `ruoyi-file` | 文件上传、下载及多存储实现 |
| 运维监控 | `ruoyi-monitor` | Spring Boot Admin 服务状态与运行指标监控 |
| 公共能力 | `ruoyi-common-*` | 安全、缓存、日志、事务、数据权限、数据源和文档 |
| 远程契约 | `ruoyi-api-system` | Feign 接口、跨服务 DTO 和降级策略 |
| 管理前端 | `ruoyi-ui` | 后台页面、路由、权限控制、状态管理和接口调用 |

## 6. 债务清单

1. 前端使用 Vue 2、Vue CLI 4 和 Element UI，生态已进入维护期，后续升级 Vue 3 的迁移成本较高。
2. Java 8 与 Spring Boot 2.7 已属于旧技术基线，新增依赖时需要重点检查兼容性和安全维护周期。
3. `README.md` 与部分 `pom.xml` 中文文本存在编码显示异常，应统一仓库文件为 UTF-8。
4. 微服务共享模块较多，需防止 `ruoyi-common-*` 演变为高耦合的公共业务层。
5. `ruoyi-api-system` 同时承载远程接口和领域模型，接口演进时应注意调用方兼容性。
6. Docker 配置中存在固定目录与构建产物约定，正式发布前应将环境差异配置外置。
7. 当前仓库中的 `.codegraph/` 属于本地索引数据，应确认是否需要提交版本库；通常只保留配置，不提交数据库文件。

## 7. 文档结论

该项目采用清晰的 Maven 聚合式微服务结构：

- `ruoyi-gateway` 和 `ruoyi-auth` 构成统一入口与认证边界。
- `ruoyi-modules` 承载可独立部署的业务服务。
- `ruoyi-api` 定义服务间契约。
- `ruoyi-common` 提供横切基础能力。
- `ruoyi-ui` 作为独立 Vue 2 前端，通过网关访问后端服务。
- `docker`、`sql` 和 `bin` 分别负责容器部署、数据初始化和本地运维。

阅读代码时，建议从 `pom.xml` 的模块聚合关系开始，再依次查看网关、认证、系统服务和前端权限路由，最后深入公共组件及各业务服务。
