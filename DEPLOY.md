# 部署文档（DEPLOY.md）

本文档描述在线考试与题库管理系统的完整部署过程，目标是让没有参与开发的人也能照着重现一套可访问的环境。

## 1. 环境前提

| 组件 | 版本要求 | 本项目验证版本 |
| --- | --- | --- |
| 操作系统 | Windows 10/11、Linux 均可 | Windows 11 |
| JDK | 17 及以上 | JDK 25.0.1 |
| Maven | 3.8 及以上 | Maven 3.9.9 |
| Node.js | 18 及以上 | Node.js 24 |
| MySQL | 8.0 及以上 | MySQL 8.0.24 |
| 浏览器 | Chrome / Edge 等现代浏览器 | Edge |

说明：本项目使用 Spring Boot 3.5.6，内嵌 Tomcat 10.1，因此不需要单独安装 Tomcat。数据库账号默认为 `root/root`，可通过环境变量覆盖。

## 2. 获取代码

```powershell
git clone https://github.com/ypf319/exam-system.git
cd exam-system
```

## 3. 初始化数据库

确保 MySQL 已启动，然后执行：

```powershell
mysql -uroot -proot < sql/exam_system.sql
```

脚本会创建 `exam_system` 数据库、6 张表，并写入 3 门课程、15 道题和 6 个演示账号。

如果本机 MySQL 密码不是 `root`，请先设置环境变量：

```powershell
$env:DB_USERNAME = "root"
$env:DB_PASSWORD = "你的数据库密码"
```

## 4. 启动后端

```powershell
cd backend
mvn spring-boot:run
```

也可以先打包再运行：

```powershell
mvn clean package -DskipTests
java -jar target/exam-system-1.0.0.jar
```

后端默认监听 `http://localhost:8080`，接口前缀为 `/api`。

## 5. 启动前端

```powershell
cd frontend
npm install
npm run dev
```

前端默认监听 `http://localhost:5173`，开发服务器会把 `/api` 代理到 `http://localhost:8080`。

生产环境可执行 `npm run build`，将 `dist` 目录交给 Nginx 托管，并把 `/api` 反向代理到后端。

## 6. 一键启动（Windows）

项目根目录提供了 `start.ps1`：

```powershell
powershell -ExecutionPolicy Bypass -File .\start.ps1
```

脚本会检查 8080/5173 端口并分别启动后端和前端。

## 7. 验证访问

1. 打开 `http://localhost:5173`。
2. 使用演示账号登录：
   - 管理员：`admin / 123456`
   - 教师：`teacher1 / 123456`
   - 学生：`student1 / 123456`
3. 教师账号可以维护题库、组卷、发布试卷、查看成绩统计。
4. 学生账号可以参加已启用的试卷并查看成绩。

后端健康检查可直接访问 `http://localhost:8080/api/auth/me`，未登录时返回 401 业务码，说明服务已正常响应。

## 8. 常见问题

### 8.1 端口被占用

报错信息通常包含 `Port 8080 was already in use` 或 Vite 提示 5173 被占用。

```powershell
Get-NetTCPConnection -LocalPort 8080 -State Listen
Stop-Process -Id <PID> -Force
```

### 8.2 数据库连接失败

检查 MySQL 是否启动、账号密码是否正确、`exam_system` 数据库是否已创建。错误信息一般包含 `Access denied` 或 `Unknown database`。

### 8.3 登录后立即回到登录页

确认前端代理配置中的后端地址为 `http://localhost:8080`，并且浏览器允许保存 Cookie。跨域场景需要后端 `WebConfig` 中的 `allowCredentials(true)` 与前端 `withCredentials` 同时生效。

### 8.4 中文乱码

数据库连接串已包含 `useUnicode=true&characterEncoding=utf8`，响应统一使用 UTF-8。若仍乱码，检查 MySQL 服务端字符集是否为 `utf8mb4`。

### 8.5 依赖下载缓慢

可以为 Maven 配置国内镜像，或在 `settings.xml` 中增加阿里云仓库；前端可执行 `npm config set registry https://registry.npmmirror.com`。

## 9. 目录说明

```
exam-system/
├─ backend/                 Spring Boot 后端
│  ├─ src/main/java/        控制器、服务、Mapper、拦截器
│  └─ src/main/resources/   配置与 MyBatis XML
├─ frontend/                Vue 2 前端
├─ sql/exam_system.sql      数据库初始化脚本
├─ start.ps1                Windows 一键启动
└─ README.md                项目说明
```
