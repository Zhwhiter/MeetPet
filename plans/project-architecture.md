# MeetPet 项目架构设计文档

## 1. 项目概述

MeetPet 是一个基于前后端分离架构的宠物应用，采用现代化技术栈构建，确保代码规范化和团队协作效率。

### 1.1 技术栈

- **后端**: Spring Boot 2.7.x + MyBatis Plus + JDK 1.8/17
- **前端**: Vue 3 + Vite + Element Plus + npm
- **数据库**: Supabase (PostgreSQL)
- **包管理**: Maven (后端) + npm (前端)

## 2. 系统架构

### 2.1 整体架构图

```mermaid
graph TB
    A[用户界面层 - Vue 3 + Element Plus] --> B[API网关层]
    B --> C[业务逻辑层 - Spring Boot]
    C --> D[数据访问层 - MyBatis Plus]
    D --> E[数据库 - Supabase PostgreSQL]
    
    F[静态资源 - 图片存储] --> G[Supabase Storage Bucket]
    
    subgraph "开发环境"
        H[本地开发]
        I[代码规范检查]
        J[自动化测试]
    end
    
    subgraph "部署环境"
        K[前端构建部署]
        L[后端服务部署]
        M[数据库监控]
    end
```

### 2.2 分层架构设计

```
┌─────────────────────────────────────┐
│           前端层 (Vue 3)              │
│  ┌─────────────┐ ┌─────────────┐    │
│  │  页面组件    │ │  公共组件    │    │
│  └─────────────┘ └─────────────┘    │
│  ┌─────────────┐ ┌─────────────┐    │
│  │  状态管理    │ │  API服务    │    │
│  └─────────────┘ └─────────────┘    │
└─────────────────────────────────────┘
                      │ HTTPS/REST API
┌─────────────────────────────────────┐
│         后端层 (Spring Boot)          │
│  ┌─────────────┐ ┌─────────────┐    │
│  │  Controller │ │  Service    │    │
│  └─────────────┘ └─────────────┘    │
│  ┌─────────────┐ ┌─────────────┐    │
│  │ MyBatis Plus│ │   工具类    │    │
│  └─────────────┘ └─────────────┘    │
└─────────────────────────────────────┘
                      │
┌─────────────────────────────────────┐
│        数据层 (Supabase)             │
│  ┌─────────────┐ ┌─────────────┐    │
│  │ PostgreSQL  │ │  文件存储   │    │
│  └─────────────┘ └─────────────┘    │
└─────────────────────────────────────┘
```

## 3. 项目目录结构

### 3.1 后端目录结构

```
meet-pet-backend/
├── src/main/java/com/meetpet/
│   ├── controller/          # 控制层
│   │   ├── PetController.java
│   │   ├── UserController.java
│   │   └── AuthController.java
│   ├── service/             # 业务逻辑层
│   │   ├── impl/
│   │   ├── PetService.java
│   │   ├── UserService.java
│   │   └── AuthService.java
│   ├── entity/              # 实体类
│   │   ├── Pet.java
│   │   ├── User.java
│   │   └── dto/
│   ├── mapper/              # DAO层
│   │   ├── PetMapper.java
│   │   ├── UserMapper.java
│   │   └── xml/
│   ├── config/              # 配置类
│   │   ├── WebConfig.java
│   │   └── SecurityConfig.java
│   ├── common/              # 公共类
│   │   ├── Result.java
│   │   ├── Constants.java
│   │   └── Utils.java
│   └── MeetPetApplication.java
├── src/main/resources/
│   ├── application.properties
│   ├── mapper/              # MyBatis XML文件
│   └── static/
├── pom.xml
└── README.md
```

### 3.2 前端目录结构

```
meet-pet-frontend/
├── src/
│   ├── components/          # 公共组件
│   │   ├── pet-list/
│   │   │   ├── PetCard.vue
│   │   │   └── index.vue
│   │   ├── user-profile/
│   │   └── common/
│   ├── views/               # 页面组件
│   │   ├── PetListView.vue
│   │   ├── PetDetailView.vue
│   │   ├── LoginView.vue
│   │   └── ProfileView.vue
│   ├── router/              # 路由配置
│   │   ├── index.js
│   │   └── routes.js
│   ├── store/               # 状态管理
│   │   ├── modules/
│   │   └── index.js
│   ├── api/                 # API服务
│   │   ├── pet.js
│   │   ├── user.js
│   │   └── auth.js
│   ├── utils/               # 工具类
│   │   ├── request.js
│   │   ├── auth.js
│   │   └── constants.js
│   ├── assets/              # 静态资源
│   │   ├── images/
│   │   └── styles/
│   ├── App.vue
│   └── main.js
├── public/
├── package.json
├── vite.config.js
└── README.md
```

## 4. 核心技术规范

### 4.1 版本统一要求

- **JDK**: 必须统一使用 JDK 1.8 或 JDK 17，禁止混用
- **Spring Boot**: 严格使用 2.7.x 版本
- **Vue**: 使用 Vue 3，不兼容 Vue 2

### 4.2 数据库设计原则

- 所有表名和字段名使用 snake_case 命名
- 统一使用 Supabase 作为数据库服务
- 图片存储使用 meetpet-public bucket

### 4.3 安全考虑

- API 响应统一使用 JSON 包装格式
- 数据库连接信息使用环境变量管理
- 禁止在代码中硬编码敏感信息

## 5. 开发环境要求

### 5.1 后端环境

- Java JDK 1.8 或 17
- Maven 3.6+
- IDE: IntelliJ IDEA (推荐)

### 5.2 前端环境

- Node.js 16+
- npm 8+ (禁止使用 cnpm/yarn)
- IDE: VSCode (推荐)

### 5.3 外部服务

- Supabase 账户和项目
- Git 仓库 (推荐 GitHub/GitLab)

## 6. 性能考虑

### 6.1 后端优化

- MyBatis Plus 缓存配置
- 数据库连接池优化
- RESTful API 设计

### 6.2 前端优化

- Vite 构建优化
- Element Plus 按需导入
- 图片懒加载和压缩

## 7. 可扩展性设计

### 7.1 模块化设计

- 前后端完全分离
- API 优先设计
- 组件化前端架构

### 7.2 微服务准备

- 服务接口标准化
- 配置文件外部化
- 日志统一管理

---

*文档版本: v1.0*  
*创建时间: 2025-12-18*  
*最后更新: 2025-12-18*