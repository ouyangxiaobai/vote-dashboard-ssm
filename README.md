# 在线投票管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/48135) · [GitHub](https://github.com/ouyangxiaobai/vote-dashboard-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/vote-dashboard-ssm)

系统通过 SSM 组织投票主题、候选项与投票记录。前台以卡片展示选项和比例，后台提供图表统计。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 投票主题与选项

![投票主题与选项](docs/topics.png)

### 各选项得票占比

![各选项得票占比](docs/results.png)

### 后台票数统计

![后台票数统计](docs/statistics.png)

### 管理端登录

![管理端登录](docs/admin-login.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 6 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE db_vote_system CHARACTER SET utf8mb4;
USE db_vote_system;
SOURCE schema.sql;
~~~

## 部署应用

将项目导入为动态 Web 工程，添加 src 到构建路径，将 WebContent 设为 Web 根目录。在 [连接池配置](src/config/db.properties) 中填写 datasource.connection.username 和 datasource.connection.password。保留 src/config 的原始结构。登录视图位于 WEB-INF/views，由控制器转发。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/VoteSystemBySSM`，访问 `http://localhost:8080/VoteSystemBySSM/`。请勿将本机数据库口令提交到仓库。

## 功能检查

为 manager 和 user 分别准备管理和参与账号。发布包含两个选项的主题，投一票后对照 subject_item、vote 和后台统计结果。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
aspectjweaver-1.8.9.jar
c3p0-0.9.1.jar
commons-beanutils-1.7.0.jar
commons-collections-3.2.jar
commons-fileupload-1.2.1.jar
commons-fileupload-1.3.3.jar
commons-io-1.4.jar
commons-io-2.2.jar
commons-lang-2.3.jar
commons-logging-1.1.jar
ezmorph-1.0.4.jar
gson-1.6.jar
hamcrest-core-1.3.jar
jackson-annotations-2.8.0.jar
jackson-core-2.8.9.jar
jackson-databind-2.8.9.jar
javax.servlet-api-3.1.0.jar
json-lib-2.2.1-jdk15.jar
json-simple-1.1.1.jar
json_simple-1.1.jar
jsp-api-2.2.jar
jsqlparser-1.0.jar
jstl-1.2.jar
junit-4.12.jar
log4j.jar
mybatis-3.4.4.jar
mybatis-generator-core-1.3.5.jar
mybatis-spring-1.3.1.jar
mysql-connector-java-8.0.11.jar
pagehelper-5.0.3.jar
spring-aop-4.3.9.RELEASE.jar
spring-aspects-4.3.9.RELEASE.jar
spring-beans-4.3.9.RELEASE.jar
spring-context-4.3.9.RELEASE.jar
spring-core-4.3.9.RELEASE.jar
spring-expression-4.3.9.RELEASE.jar
spring-jdbc-4.3.9.RELEASE.jar
spring-test-4.3.9.RELEASE.jar
spring-tx-4.3.9.RELEASE.jar
spring-web-4.3.9.RELEASE.jar
spring-webmvc-4.3.9.RELEASE.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
