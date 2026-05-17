# AGENTS.md

## Cursor Cloud specific instructions

### 项目概述

尚医通（ShangYiTong）- 网上预约挂号系统，基于 Spring Cloud 微服务架构。

### 技术栈

- **后端**: Java 8 + Spring Boot 2.2.1 + Spring Cloud (Hoxton) + MyBatis-Plus
- **前端 Admin**: Vue 2.5 + Element UI + Webpack 4（端口 9528）
- **前端 User**: Nuxt.js 2.x + Element UI（端口 3000）
- **基础设施**: MySQL 8, MongoDB 7, Redis 7, Nacos 2.1, RabbitMQ

### 关键注意事项

1. **Java 版本**: 必须使用 Java 8（`JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64`），项目不兼容更高版本。

2. **Node 版本**: 前端使用 `node-sass 4.7.2`，需要 Node.js 14（`nvm use 14`）。

3. **Gateway 配置加载问题**: `service_gateway` 的 `application.properties` 无法通过 `mvn spring-boot:run -pl service_gateway` 正确加载（父 POM 的 resources 配置未包含 `src/main/resources`）。启动时需要手动指定配置路径：
   ```
   mvn spring-boot:run -pl service_gateway -DskipTests \
     -Dspring-boot.run.arguments="--spring.config.location=file:./service_gateway/src/main/resources/application.properties"
   ```

4. **MongoDB/RabbitMQ 地址**: 原始配置中部分服务指向 `192.168.1.105`（开发者局域网 IP），本地开发需改为 `127.0.0.1`。涉及文件：
   - `service/service_hosp/src/main/resources/application.properties`
   - `service/service_order/src/main/resources/application.properties`
   - `service/service_msm/src/main/resources/application.properties`
   - `service/service_task/src/main/resources/application.properties`

5. **MySQL**: root 密码为 `root`，需创建数据库: `yygh_hosp`, `yygh_cmn`, `yygh_user`, `yygh_order`, `yygh_manage`。SQL 脚本在 `appointment-register/sql/` 目录下。

6. **编译修复**: 项目中有两个编译错误需修复：
   - `service_user/WeixinApiController.java`: `com.sun.deploy.net.URLEncoder` → `java.net.URLEncoder`
   - `service_order/OrderConfig.java`: 移除无用的 `import javafx.scene.image.Image`

### 服务端口

| 服务 | 端口 |
|------|------|
| service_gateway | 80 |
| service_hosp | 8201 |
| service_cmn | 8202 |
| service_msm | 8204 |
| service_user | 8150 |
| service_order | 8206 |
| service_task | 8207 |
| service_statistics | 8208 |
| hospital-manage | 9998 |
| admin frontend | 9528 |
| user frontend | 3000 |

### 启动基础设施服务

```bash
# MySQL
sudo mysqld_safe --user=mysql &

# MongoDB
mongod --bind_ip_all &

# Redis
redis-server --bind 0.0.0.0 --protected-mode no &

# RabbitMQ
sudo rabbitmq-server &

# Nacos（单机模式）
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
/opt/nacos/nacos/bin/startup.sh -m standalone
```

### 构建与启动后端

```bash
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
cd appointment-register
mvn clean install -DskipTests

# 启动各微服务
mvn spring-boot:run -pl service/service_cmn -DskipTests
mvn spring-boot:run -pl service/service_hosp -DskipTests
mvn spring-boot:run -pl service/service_user -DskipTests
mvn spring-boot:run -pl service/service_order -DskipTests

# Gateway 需要特殊处理
mvn spring-boot:run -pl service_gateway -DskipTests \
  -Dspring-boot.run.arguments="--spring.config.location=file:./service_gateway/src/main/resources/application.properties"

# Hospital-manage (单独模块)
cd hospital-manage && mvn spring-boot:run -DskipTests
```

### 启动前端

```bash
source $HOME/.nvm/nvm.sh && nvm use 14
cd appointment-register/hospital && npm install && npm run dev
cd appointment-register/user && npm install && npm run dev
```

### Lint 与测试

- admin 前端 lint: `cd appointment-register/hospital && npm run lint`（项目有预存 lint 警告）
- Maven 编译检查: `cd appointment-register && mvn compile -DskipTests`
- 无自动化测试套件
