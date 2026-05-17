# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

This is **尚医通 (SYT)** — a hospital appointment registration system with a Java/Spring Cloud microservices backend, two Vue.js/Nuxt.js frontends, and a standalone hospital simulator. The main project code is under `appointment-register/`.

### System Dependencies

- **JDK 8** (OpenJDK): Required. Set `JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64` before building or running Java services.
- **Maven 3.x**: For building all Java modules.
- **Node.js 14** (via nvm): Required for the `hospital` admin frontend (`node-sass@4.7.2` compatibility). Also works for the `user` Nuxt.js frontend.
- **MySQL 8**: Databases: `yygh_cmn`, `yygh_hosp`, `yygh_order`, `yygh_user`, `yygh_manage`. Root password: `root`.
- **MongoDB**: Used by `service_hosp` and `service_order` for document storage.
- **Redis**: Used by `service_cmn`, `service_user`, and others for caching.
- **Nacos 1.4.2**: Service registry at `127.0.0.1:8848`. Installed at `/workspace/nacos/`.

### Important Gotchas

1. **OpenJDK import fixes**: Two files had Oracle JDK-specific imports that don't compile with OpenJDK:
   - `WeixinApiController.java`: `com.sun.deploy.net.URLEncoder` → `java.net.URLEncoder`
   - `OrderConfig.java`: unused `javafx.scene.image.Image` import removed

2. **MongoDB URI override**: `service_hosp` and `service_order` configs point to `192.168.1.105:27017`. Override at runtime with `-Dspring.data.mongodb.uri=mongodb://127.0.0.1:27017/yygh_hosp`.

3. **Gateway port**: The gateway config sets `server.port=80` but requires root. Run on port 8080 and use `socat TCP-LISTEN:80,fork,reuseaddr TCP:127.0.0.1:8080` to forward.

4. **Gateway resources**: The parent POM's `<build><resources>` only includes `*.xml` from `src/main/java`, so `application.properties` is NOT packaged into the gateway jar. Run gateway with `mvn spring-boot:run -Dspring-boot.run.folders=src/main/resources -Dspring-boot.run.jvmArguments="-Dserver.port=8080"` from the `service_gateway/` directory.

5. **RabbitMQ**: Configs reference `192.168.1.105`. Override with `-Dspring.rabbitmq.host=127.0.0.1` if RabbitMQ is running locally. This is optional for core functionality.

### Starting Services

All Java services must run with `JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64`.

**Infrastructure (start first):**
```bash
sudo mysqld --user=mysql --datadir=/var/lib/mysql &
redis-server --daemonize yes
mongod --dbpath ~/mongodb-data --bind_ip 127.0.0.1 --fork --logpath ~/mongodb-data/mongod.log
bash /workspace/nacos/bin/startup.sh -m standalone
```

**Backend services:**
```bash
java -jar service/service_cmn/target/service_cmn-1.0-SNAPSHOT.jar
java -jar -Dspring.data.mongodb.uri=mongodb://127.0.0.1:27017/yygh_hosp -Dspring.rabbitmq.host=127.0.0.1 service/service_hosp/target/service-hosp.jar
java -jar service/service_user/target/service_user-1.0-SNAPSHOT.jar
```

**Gateway (from `appointment-register/service_gateway/`):**
```bash
mvn spring-boot:run -Dspring-boot.run.folders=src/main/resources -Dspring-boot.run.jvmArguments="-Dserver.port=8080"
```

**Port forwarding:**
```bash
sudo socat TCP-LISTEN:80,fork,reuseaddr TCP:127.0.0.1:8080
```

**Frontends (use Node 14 via nvm):**
```bash
cd appointment-register/hospital && npm run dev   # port 9528
cd appointment-register/user && npm run dev        # port 3000
```

### Service Ports

| Service | Port |
|---------|------|
| Gateway | 80 (→8080) |
| service_hosp | 8201 |
| service_cmn | 8202 |
| service_user | 8150 |
| Nacos | 8848 |
| Hospital admin UI | 9528 |
| User UI | 3000 |

### Build

```bash
cd appointment-register && mvn clean install -DskipTests
cd appointment-register/hospital-manage && mvn clean install -DskipTests
```

### Lint

- Hospital admin: `cd appointment-register/hospital && npm run lint` (has pre-existing style issues)
- User frontend: `cd appointment-register/user && npm run lint`

### SQL Init

SQL scripts are in `appointment-register/sql/`:
- `yygh表结构.sql` — creates all database schemas
- `yygh初始化数据.sql` — dict data (import into `yygh_cmn`)
- `yygh_manage表结构.sql` — hospital-manage tables
