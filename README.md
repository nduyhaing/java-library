# Java Libraries

A curated list of 372 Java libraries, frameworks and tools in 46 categories, grouped by the feature you need. Every entry says whether it is open source or commercial, and how mature it is.

Contributions are welcome: read the [contribution guidelines](contributing.md) first.

Licenses and maturity scores were checked on 1 January 2027, against the latest version of each library. Licenses change, so confirm the terms of the version you install. This list is not legal advice.

## Contents

* [How to read the list](#how-to-read-the-list)
  * [License types](#license-types)
  * [Maturity score](#maturity-score)
* [Recent license changes](#recent-license-changes)
* [Libraries by feature](#libraries-by-feature)

## How to read the list

### License types

| Type | Entries | Meaning |
| --- | :-: | --- |
| 🟢 Open source | 338 | Under an open source license, with no paid edition needed. Check the License column for copyleft licenses such as LGPL and GPL. |
| 🔵 Open core | 18 | The core is open source. Extra features, tools or editions are paid. |
| 🟡 Conditional | 6 | The same library is free for some users and paid for others, depending on revenue, type of use, or whether your code is closed source. |
| 🔴 Commercial | 8 | Proprietary. Full production use needs a paid license, even if a trial or limited free edition exists. |
| ⚪ Free, not OSS | 2 | No cost, but the license is not an open source license. |

For client libraries, the type describes the library and not the service behind it. Bold text in a description points out costs and conditions.

### Maturity score

The score goes from 1 to 5 and adds up these points:

| Points | Criterion |
| :-: | --- |
| 1 | The first release was at least 5 years ago |
| 1 or 2 | 1 point for 1,000 dependent public repositories or 5,000 GitHub stars, 2 points for 10,000 dependents or 20,000 stars |
| 1 | The latest stable version is 1.0 or higher |
| 1 | There was a release, including previews, in the last 12 months |

Two limits apply. A library with no release in 24 months gets at most 3, and one with an archived repository gets at most 2. The lowest score is 1.

Maven Central does not publish download counts, so adoption uses the number of dependent repositories from [ecosyste.ms](https://packages.ecosyste.ms). The count is for the most used artifact of the project, such as a Spring Boot starter. Stars help tools that few projects declare as a dependency.

A library inherits the age and dependents of its older Maven coordinates, such as `mysql:mysql-connector-java` for MySQL Connector/J. A fork by other maintainers starts from zero.

A score with an asterisk (\*) is an estimate. Those products are not distributed mainly through Maven Central, so their age and adoption points are a judgment and not a measurement.

The score measures age, adoption and activity. It does not measure code quality, performance or fit for your project.

## Recent license changes

These projects changed their terms in the last few years. Check this table before you upgrade.

| Library | Last version under the old terms | What changed |
| --- | --- | --- |
| Smile | 2.6.0 (LGPL-3.0) | GPL-3.0 since 3.0.0, December 2022. A [commercial license](https://github.com/haifengl/smile) is offered for closed-source use. |
| Liquibase | 4.33.0 (Apache-2.0) | [Functional Source License](https://www.liquibase.com/blog/liquibase-community-for-the-future-fsl) since 5.0, September 2025. Free in production, but not for competing products. |
| Spring Statemachine | 4.0.x (Apache-2.0) | Later versions are [only for Tanzu Spring customers](https://spring.io/blog/2025/04/21/spring-cloud-data-flow-commercial), announced April 2025. |
| SonarQube analyzers | 8.6 of the Java analyzer (LGPL-3.0) | [Sonar Source-Available License](https://www.sonarsource.com/license/) since the end of 2024. SonarQube Community Build itself stays LGPL-3.0. |
| Camunda 8 | 8.5 | Self-managed production use needs a [paid license](https://camunda.com/blog/2024/04/licensing-update-camunda-8-self-managed/) since 8.6, October 2024. |
| Akka | 2.6.21 (Apache-2.0) | [Business Source License](https://akka.io/bsl-license-faq) since 2.7.0, October 2022. Apache Pekko is the open source fork. |

Some changes made a library easier to use in closed-source software:

| Library | Last version under the old terms | What changed |
| --- | --- | --- |
| Hibernate ORM | 6.6 (LGPL-2.1) | [Apache-2.0](https://hibernate.org/community/license/) since 7.0, 2025. |
| Hibernate Search | 7.1 (LGPL-2.1) | [Apache-2.0](https://hibernate.org/community/license/) since 7.2, August 2024. |
| WildFly | 29.0.1 (LGPL-2.1) | Apache-2.0 since 30.0.0, October 2023. |

## Libraries by feature

* [Application Frameworks](#application-frameworks)
* [Web Frameworks and Servers](#web-frameworks-and-servers)
* [API: REST, OpenAPI and GraphQL](#api-rest-openapi-and-graphql)
* [HTTP Clients](#http-clients)
* [API Gateway and Service Discovery](#api-gateway-and-service-discovery)
* [Authentication and Authorization](#authentication-and-authorization)
* [Security and Cryptography](#security-and-cryptography)
* [ORM and Data Access](#orm-and-data-access)
* [Database Drivers and Connection Pools](#database-drivers-and-connection-pools)
* [Embedded and In-Memory Databases](#embedded-and-in-memory-databases)
* [Database Migrations](#database-migrations)
* [Caching](#caching)
* [Messaging and Event Streaming](#messaging-and-event-streaming)
* [Integration and Stream Processing](#integration-and-stream-processing)
* [CQRS and Event Sourcing](#cqrs-and-event-sourcing)
* [Background Jobs and Scheduling](#background-jobs-and-scheduling)
* [Workflow, State Machine and Rules](#workflow-state-machine-and-rules)
* [Distributed Systems and Concurrency](#distributed-systems-and-concurrency)
* [Reactive Programming](#reactive-programming)
* [Resilience and Rate Limiting](#resilience-and-rate-limiting)
* [Dependency Injection](#dependency-injection)
* [Object Mapping](#object-mapping)
* [Validation](#validation)
* [Boilerplate Reduction and Code Generation](#boilerplate-reduction-and-code-generation)
* [Bytecode and AOP](#bytecode-and-aop)
* [Logging](#logging)
* [Monitoring and Observability](#monitoring-and-observability)
* [Configuration and Feature Flags](#configuration-and-feature-flags)
* [JSON, XML and Serialization](#json-xml-and-serialization)
* [CSV, Excel and Office](#csv-excel-and-office)
* [PDF and Reporting](#pdf-and-reporting)
* [Images, Barcodes and OCR](#images-barcodes-and-ocr)
* [Desktop and Charts](#desktop-and-charts)
* [Command Line](#command-line)
* [AI and Machine Learning](#ai-and-machine-learning)
* [Search](#search)
* [Email, SMS and Payments](#email-sms-and-payments)
* [Files, Storage and Networking](#files-storage-and-networking)
* [Templates, HTML and Markdown](#templates-html-and-markdown)
* [CMS and E-commerce](#cms-and-e-commerce)
* [General Utilities](#general-utilities)
* [Date, Money, Math and Geospatial](#date-money-math-and-geospatial)
* [Unit Testing](#unit-testing)
* [Integration, UI and Load Testing](#integration-ui-and-load-testing)
* [Code Quality and Performance](#code-quality-and-performance)
* [Build and Packaging](#build-and-packaging)

### Application Frameworks

Foundations for a whole application.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Dropwizard](https://github.com/dropwizard/dropwizard) | 🟢 Open source | Apache-2.0 | 5/5 | Bundles proven libraries for RESTful services. |
| [Quarkus](https://github.com/quarkusio/quarkus) | 🟢 Open source | Apache-2.0 | 5/5 | Kubernetes-native stack built for fast startup and GraalVM. |
| [Spring Boot](https://github.com/spring-projects/spring-boot) | 🟢 Open source | Apache-2.0 | 5/5 | Opinionated, production-ready Spring applications. |
| [Spring Framework](https://github.com/spring-projects/spring-framework) | 🟢 Open source | Apache-2.0 | 5/5 | Dependency injection, web, data access and transactions. |
| [Vert.x](https://github.com/eclipse-vertx/vert.x) | 🟢 Open source | EPL-2.0 or Apache-2.0 | 5/5 | Toolkit for reactive applications on the JVM. |
| [Grails](https://github.com/apache/grails-core) | 🟢 Open source | Apache-2.0 | 4/5 | Convention-over-configuration framework based on Groovy. |
| [Micronaut](https://github.com/micronaut-projects/micronaut-core) | 🟢 Open source | Apache-2.0 | 4/5 | Compile-time dependency injection for services and serverless. |
| [Helidon](https://github.com/helidon-io/helidon) | 🟢 Open source | Apache-2.0 | 3/5 | Oracle's microservice framework on virtual threads. |
| [Open Liberty](https://github.com/OpenLiberty/open-liberty) | 🟢 Open source | EPL-2.0 | 3/5 | Jakarta EE and MicroProfile runtime from IBM. |
| [WildFly](https://github.com/wildfly/wildfly) | 🟢 Open source | Apache-2.0 | 3/5 | Jakarta EE application server. |

### Web Frameworks and Servers

Serving HTTP.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache Tomcat](https://github.com/apache/tomcat) | 🟢 Open source | Apache-2.0 | 5/5 | The most widely used servlet container. |
| [Javalin](https://github.com/javalin/javalin) | 🟢 Open source | Apache-2.0 | 5/5 | Small web framework for Java and Kotlin. |
| [Jetty](https://github.com/jetty/jetty.project) | 🟢 Open source | EPL-2.0 or Apache-2.0 | 5/5 | Embeddable web server and servlet container. |
| [Netty](https://github.com/netty/netty) | 🟢 Open source | Apache-2.0 | 5/5 | Asynchronous network framework behind many servers and clients. |
| [PrimeFaces](https://github.com/primefaces/primefaces) | 🟢 Open source | MIT | 5/5 | Component suite for Jakarta Faces. |
| [Apache Wicket](https://github.com/apache/wicket) | 🟢 Open source | Apache-2.0 | 4/5 | Component-based server-side web framework. |
| [Play Framework](https://github.com/playframework/playframework) | 🟢 Open source | Apache-2.0 | 4/5 | Reactive full-stack framework for Java and Scala. |
| [Undertow](https://github.com/undertow-io/undertow) | 🟢 Open source | Apache-2.0 | 4/5 | Lightweight web server used by WildFly. |
| [Vaadin](https://github.com/vaadin/platform) | 🔵 Open core | Apache-2.0 (core) | 4/5 | Web UIs written in Java. **Some components and tools need a paid plan.** |
| [Jooby](https://github.com/jooby-project/jooby) | 🟢 Open source | Apache-2.0 | 3/5 | Modular web framework for Java and Kotlin. |
| [Spark Java](https://github.com/perwendel/spark) | 🟢 Open source | Apache-2.0 | 3/5 | Minimal web framework with a Sinatra-like API. |

### API: REST, OpenAPI and GraphQL

Building and documenting APIs.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache CXF](https://github.com/apache/cxf) | 🟢 Open source | Apache-2.0 | 5/5 | SOAP and REST web services. |
| [gRPC-Java](https://github.com/grpc/grpc-java) | 🟢 Open source | Apache-2.0 | 5/5 | Official gRPC implementation. |
| [Jersey](https://github.com/eclipse-ee4j/jersey) | 🟢 Open source | EPL-2.0 or GPL-2.0 with Classpath Exception | 5/5 | Reference implementation of Jakarta REST. |
| [OpenAPI Generator](https://github.com/OpenAPITools/openapi-generator) | 🟢 Open source | Apache-2.0 | 5/5 | Generates clients, servers and docs from OpenAPI. |
| [RESTEasy](https://github.com/resteasy/resteasy) | 🟢 Open source | Apache-2.0 | 5/5 | Jakarta REST implementation from Red Hat. |
| [springdoc-openapi](https://github.com/springdoc/springdoc-openapi) | 🟢 Open source | Apache-2.0 | 5/5 | OpenAPI documents and Swagger UI for Spring Boot. |
| [Swagger Core](https://github.com/swagger-api/swagger-core) | 🟢 Open source | Apache-2.0 | 5/5 | Generates OpenAPI from annotated Java code. |
| [Armeria](https://github.com/line/armeria) | 🟢 Open source | Apache-2.0 | 4/5 | Microservice framework for gRPC, Thrift and HTTP. |
| [GraphQL Java](https://github.com/graphql-java/graphql-java) | 🟢 Open source | MIT | 4/5 | GraphQL engine most Java servers build on. |
| [Netflix DGS](https://github.com/Netflix/dgs-framework) | 🟢 Open source | Apache-2.0 | 3/5 | GraphQL server framework for Spring Boot. |

### HTTP Clients

Calling other services.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache HttpClient](https://github.com/apache/httpcomponents-client) | 🟢 Open source | Apache-2.0 | 5/5 | Full-featured classic HTTP client. |
| [OkHttp](https://github.com/lysine-dev/okhttp) | 🟢 Open source | Apache-2.0 | 5/5 | HTTP client with connection pooling and HTTP/2. |
| [OpenFeign](https://github.com/OpenFeign/feign) | 🟢 Open source | Apache-2.0 | 5/5 | Declarative HTTP client based on annotations. |
| [AsyncHttpClient](https://github.com/AsyncHttpClient/async-http-client) | 🟢 Open source | Apache-2.0 | 4/5 | Asynchronous HTTP and WebSocket client on Netty. |
| [Retrofit](https://github.com/lysine-dev/retrofit) | 🟢 Open source | Apache-2.0 | 4/5 | Turns an HTTP API into a typed interface. |
| [Unirest](https://github.com/Kong/unirest-java) | 🟢 Open source | MIT | 4/5 | Simple fluent HTTP client. |
| [Methanol](https://github.com/mizosoft/methanol) | 🟢 Open source | MIT | 2/5 | Extends the JDK HTTP client with caching and interceptors. |

### API Gateway and Service Discovery

Routing and locating services.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Eureka](https://github.com/Netflix/eureka) | 🟢 Open source | Apache-2.0 | 5/5 | Service registry for load balancing and failover. |
| [Nacos](https://github.com/alibaba/nacos) | 🟢 Open source | Apache-2.0 | 5/5 | Service discovery and dynamic configuration. |
| [Spring Cloud Gateway](https://github.com/spring-cloud/spring-cloud-gateway) | 🟢 Open source | Apache-2.0 | 5/5 | API gateway for Spring applications. |
| [Zuul](https://github.com/Netflix/zuul) | 🟢 Open source | Apache-2.0 | 5/5 | Netflix's edge gateway. |

### Authentication and Authorization

Identity, tokens and access control.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache Shiro](https://github.com/apache/shiro) | 🟢 Open source | Apache-2.0 | 5/5 | Security framework with a simple API. |
| [Auth0 java-jwt](https://github.com/auth0/java-jwt) | 🟢 Open source | MIT | 5/5 | JWT signing and verification. |
| [Keycloak](https://github.com/keycloak/keycloak) | 🟢 Open source | Apache-2.0 | 5/5 | Identity and access management server. |
| [Nimbus JOSE + JWT](https://connect2id.com/products/nimbus-jose-jwt) | 🟢 Open source | Apache-2.0 | 5/5 | JOSE, JWT and JWK library. |
| [Spring Security](https://github.com/spring-projects/spring-security) | 🟢 Open source | Apache-2.0 | 5/5 | Authentication and authorization for Spring. |
| [Sa-Token](https://github.com/dromara/sa-token) | 🟢 Open source | Apache-2.0 | 4/5 | Lightweight login and permission framework, popular in China. |
| [Spring Authorization Server](https://github.com/spring-projects/spring-security) | 🟢 Open source | Apache-2.0 | 4/5 | OAuth 2.1 and OpenID Connect server, part of Spring Security since 7.0. |
| [FusionAuth](https://fusionauth.io/) | 🔴 Commercial | Proprietary | 3/5 | Self-hosted or managed identity server. **The self-hosted Community plan is free. Other plans are paid.** |
| [Java JWT (JJWT)](https://github.com/jwtk/jjwt) | 🟢 Open source | Apache-2.0 | 3/5 | Creates and verifies JWTs with a fluent API. |
| [jCasbin](https://github.com/apache/casbin-jcasbin) | 🟢 Open source | Apache-2.0 | 3/5 | Policy engine for ACL, RBAC and ABAC models. |
| [pac4j](https://github.com/pac4j/pac4j) | 🟢 Open source | Apache-2.0 | 3/5 | Security engine for many frameworks and protocols. |
| [WebAuthn4J](https://github.com/webauthn4j/webauthn4j) | 🟢 Open source | Apache-2.0 | 2/5 | Server-side WebAuthn and passkey verification. |

### Security and Cryptography

Encryption, hashing and hardening.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Bouncy Castle](https://github.com/bcgit/bc-java) | 🟢 Open source | Bouncy Castle License (MIT style) | 5/5 | Broad set of cryptographic algorithms and protocols. |
| [Google Tink](https://github.com/tink-crypto/tink-java) | 🟢 Open source | Apache-2.0 | 4/5 | Cryptography API designed to be hard to misuse. |
| [OWASP Dependency-Check](https://github.com/dependency-check/DependencyCheck) | 🟢 Open source | Apache-2.0 | 4/5 | Finds known vulnerabilities in dependencies. |
| [OWASP Encoder](https://github.com/OWASP/owasp-java-encoder) | 🟢 Open source | BSD-3-Clause | 4/5 | Contextual output encoding. |
| [OWASP Java HTML Sanitizer](https://github.com/OWASP/java-html-sanitizer) | 🟢 Open source | Apache-2.0 or BSD-2-Clause | 4/5 | Cleans HTML to prevent XSS. |
| [Jasypt](https://github.com/jasypt/jasypt) | 🟢 Open source | Apache-2.0 | 2/5 | Simple encryption for properties and data. **No longer maintained.** |
| [Password4j](https://github.com/Password4j/password4j) | 🟢 Open source | Apache-2.0 | 2/5 | Argon2, bcrypt, scrypt and PBKDF2 hashing. |

### ORM and Data Access

Mapping objects to relational data.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [EclipseLink](https://github.com/eclipse-ee4j/eclipselink) | 🟢 Open source | EPL-2.0 or BSD-3-Clause | 5/5 | JPA, MOXy and other persistence services. |
| [Hibernate ORM](https://github.com/hibernate/hibernate-orm) | 🟢 Open source | Apache-2.0 | 5/5 | The most widely used JPA implementation. |
| [MyBatis](https://github.com/mybatis/mybatis-3) | 🟢 Open source | Apache-2.0 | 5/5 | SQL mapper with XML or annotations. |
| [MyBatis-Plus](https://github.com/baomidou/mybatis-plus) | 🟢 Open source | Apache-2.0 | 5/5 | CRUD and query helpers for MyBatis. |
| [Spring Data JPA](https://github.com/spring-projects/spring-data-jpa) | 🟢 Open source | Apache-2.0 | 5/5 | Repositories on top of JPA. |
| [Exposed](https://github.com/JetBrains/Exposed) | 🟢 Open source | Apache-2.0 | 4/5 | SQL DSL and DAO library for Kotlin. |
| [Hypersistence Utils](https://github.com/vladmihalcea/hypersistence-utils) | 🟢 Open source | Apache-2.0 | 4/5 | Extra types and utilities for Hibernate. |
| [Jdbi](https://github.com/jdbi/jdbi) | 🟢 Open source | Apache-2.0 | 4/5 | Convenience layer over JDBC. |
| [jOOQ](https://github.com/jOOQ/jOOQ) | 🔵 Open core | Apache-2.0 | 4/5 | Type-safe SQL with code generation. **Commercial databases such as Oracle and SQL Server need a paid edition.** |
| [Blaze-Persistence](https://github.com/Blazebit/blaze-persistence) | 🟢 Open source | Apache-2.0 | 3/5 | Advanced criteria queries and entity views for JPA. |
| [Ebean](https://github.com/ebean-orm/ebean) | 🟢 Open source | Apache-2.0 | 3/5 | ORM with several levels of query abstraction. |
| [Hypersistence Optimizer](https://vladmihalcea.com/hypersistence-optimizer/) | 🔴 Commercial | Proprietary | 3/5\* | Detects JPA and Hibernate performance problems. |
| [Querydsl](https://github.com/querydsl/querydsl) | 🟢 Open source | Apache-2.0 | 3/5 | Type-safe queries for JPA, SQL and more. **The original is quiet. [OpenFeign maintains a fork](https://github.com/OpenFeign/querydsl).** |
| [Apache Cayenne](https://github.com/apache/cayenne) | 🟢 Open source | Apache-2.0 | 2/5 | ORM with a graphical modeler. |

### Database Drivers and Connection Pools

Talking to a specific database.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache Cassandra Java Driver](https://github.com/apache/cassandra-java-driver) | 🟢 Open source | Apache-2.0 | 5/5 | Apache Cassandra. |
| [Druid](https://github.com/alibaba/druid) | 🟢 Open source | Apache-2.0 | 5/5 | JDBC pool with built-in monitoring. |
| [HikariCP](https://github.com/brettwooldridge/HikariCP) | 🟢 Open source | Apache-2.0 | 5/5 | Fast and small JDBC connection pool. |
| [Jedis](https://github.com/redis/jedis) | 🟢 Open source | MIT | 5/5 | Synchronous Redis client. |
| [MariaDB Connector/J](https://github.com/mariadb-corporation/mariadb-connector-j) | 🟢 Open source | LGPL-2.1 | 5/5 | MariaDB and MySQL. |
| [Microsoft JDBC Driver](https://github.com/microsoft/mssql-jdbc) | 🟢 Open source | MIT | 5/5 | SQL Server and Azure SQL. |
| [MongoDB Java Driver](https://github.com/mongodb/mongo-java-driver) | 🟢 Open source | Apache-2.0 | 5/5 | MongoDB. |
| [MySQL Connector/J](https://github.com/mysql/mysql-connector-j) | 🟡 Conditional | GPL-2.0 with FOSS exception, or commercial | 5/5 | Oracle's official MySQL driver. **Closed-source distribution may need Oracle's commercial license.** |
| [Oracle JDBC](https://www.oracle.com/database/technologies/appdev/jdbc.html) | ⚪ Free, not OSS | Oracle Free Use Terms | 5/5 | Oracle Database. |
| [PostgreSQL JDBC](https://github.com/pgjdbc/pgjdbc) | 🟢 Open source | BSD-2-Clause | 5/5 | PostgreSQL. |
| [SQLite JDBC](https://github.com/xerial/sqlite-jdbc) | 🟢 Open source | Apache-2.0 | 5/5 | SQLite. |
| [Apache Commons DBCP](https://github.com/apache/commons-dbcp) | 🟢 Open source | Apache-2.0 | 4/5 | Long-standing JDBC connection pool. |
| [Lettuce](https://github.com/redis/lettuce) | 🟢 Open source | MIT | 4/5 | Asynchronous and reactive Redis client. |
| [Neo4j Java Driver](https://github.com/neo4j/neo4j-java-driver) | 🟢 Open source | Apache-2.0 | 4/5 | Neo4j graph database. |
| [R2DBC](https://github.com/r2dbc/r2dbc-spi) | 🟢 Open source | Apache-2.0 | 3/5 | Reactive driver specification for SQL databases. |

### Embedded and In-Memory Databases

Databases that run inside the JVM.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [DuckDB JDBC](https://github.com/duckdb/duckdb-java) | 🟢 Open source | MIT | 5/5 | In-process analytical database. |
| [H2](https://github.com/h2database/h2database) | 🟢 Open source | MPL-2.0 or EPL-1.0 | 5/5 | In-memory and file SQL database, common in tests. |
| [RocksDB JNI](https://github.com/meta/rocksdb) | 🟢 Open source | Apache-2.0 or GPL-2.0 | 5/5 | Java bindings for the RocksDB key-value store. |
| [Apache Derby](https://github.com/apache/derby) | 🟢 Open source | Apache-2.0 | 3/5 | Embeddable relational database. |
| [Chronicle Map](https://github.com/OpenHFT/Chronicle-Map) | 🔵 Open core | Apache-2.0 | 3/5 | Off-heap key-value store for low latency. **Replication needs the commercial edition.** |
| [HSQLDB](https://hsqldb.org/) | 🟢 Open source | HSQLDB License (BSD style) | 3/5 | SQL database written in Java. |
| [MapDB](https://github.com/jankotek/mapdb) | 🟢 Open source | Apache-2.0 | 3/5 | Collections backed by disk or off-heap memory. |

### Database Migrations

Versioning a schema.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Flyway](https://github.com/flyway/flyway) | 🔵 Open core | Apache-2.0 | 5/5 | Migrations in plain SQL or Java. **Redgate sells an Enterprise edition.** |
| [Liquibase](https://github.com/liquibase/liquibase) | ⚪ Free, not OSS | FSL-1.1-ALv2 | 5/5 | Database-independent change sets. **Free in production, but not for competing products. Liquibase Secure is commercial.** |

### Caching

In-memory and distributed cache.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Caffeine](https://github.com/ben-manes/caffeine) | 🟢 Open source | Apache-2.0 | 5/5 | High-performance local cache. |
| [Ehcache](https://github.com/ehcache/ehcache3) | 🟢 Open source | Apache-2.0 | 5/5 | Tiered cache with JSR-107 support. |
| [Hazelcast](https://github.com/hazelcast/hazelcast) | 🔵 Open core | Apache-2.0 and Hazelcast Community License | 5/5 | In-memory data grid and stream processing. **Enterprise edition is commercial.** |
| [Redisson](https://github.com/redisson/redisson) | 🔵 Open core | Apache-2.0 | 5/5 | Distributed objects, locks and caches on Redis. **Redisson PRO is commercial.** |
| [Apache Ignite](https://github.com/apache/ignite) | 🟢 Open source | Apache-2.0 | 4/5 | Distributed database and compute platform. |
| [Infinispan](https://github.com/infinispan/infinispan) | 🟢 Open source | Apache-2.0 | 4/5 | Distributed in-memory data grid. |
| [JetCache](https://github.com/alibaba/jetcache) | 🟢 Open source | Apache-2.0 | 4/5 | Two-level cache abstraction with annotations. |
| [cache2k](https://github.com/cache2k/cache2k) | 🟢 Open source | Apache-2.0 | 2/5 | Lightweight local cache. |

### Messaging and Event Streaming

Queues, brokers and streams.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache Kafka clients](https://github.com/apache/kafka) | 🟢 Open source | Apache-2.0 | 5/5 | Official Kafka producer, consumer and admin clients. |
| [Apache RocketMQ Client](https://github.com/apache/rocketmq) | 🟢 Open source | Apache-2.0 | 5/5 | Client for the RocketMQ broker. |
| [RabbitMQ Java Client](https://github.com/rabbitmq/rabbitmq-java-client) | 🟢 Open source | Apache-2.0, GPL-2.0 or MPL-2.0 | 5/5 | Official RabbitMQ client. |
| [Spring for Apache Kafka](https://github.com/spring-projects/spring-kafka) | 🟢 Open source | Apache-2.0 | 5/5 | Kafka templates and listener containers. |
| [Apache ActiveMQ Artemis](https://github.com/apache/artemis) | 🟢 Open source | Apache-2.0 | 4/5 | High-performance message broker and client. |
| [Apache Pulsar Client](https://github.com/apache/pulsar) | 🟢 Open source | Apache-2.0 | 4/5 | Client for the Pulsar messaging platform. |
| [Debezium](https://github.com/debezium/debezium) | 🟢 Open source | Apache-2.0 | 4/5 | Change data capture for databases. |
| [NATS Java Client](https://github.com/nats-io/nats.java) | 🟢 Open source | Apache-2.0 | 4/5 | Client for NATS and JetStream. |
| [Eclipse Paho](https://github.com/eclipse-paho/paho.mqtt.java) | 🟢 Open source | EPL-2.0 | 3/5 | MQTT client. |
| [HiveMQ MQTT Client](https://github.com/hivemq/hivemq-mqtt-client) | 🟢 Open source | Apache-2.0 | 3/5 | MQTT 5 and 3.1.1 client with reactive API. |
| [JeroMQ](https://github.com/zeromq/jeromq) | 🟢 Open source | MPL-2.0 | 2/5 | ZeroMQ implemented in Java. |

### Integration and Stream Processing

Connecting systems and moving data.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache Camel](https://github.com/apache/camel) | 🟢 Open source | Apache-2.0 | 5/5 | Integration routes with hundreds of connectors. |
| [Apache Flink](https://github.com/apache/flink) | 🟢 Open source | Apache-2.0 | 5/5 | Stateful stream processing. |
| [Apache Spark](https://github.com/apache/spark) | 🟢 Open source | Apache-2.0 | 5/5 | Large-scale data processing. |
| [Apache Beam](https://github.com/apache/beam) | 🟢 Open source | Apache-2.0 | 4/5 | Unified batch and streaming pipelines. |
| [Spring Batch](https://github.com/spring-projects/spring-batch) | 🟢 Open source | Apache-2.0 | 4/5 | Batch processing with restart and chunking. |
| [Spring Integration](https://github.com/spring-projects/spring-integration) | 🟢 Open source | Apache-2.0 | 4/5 | Enterprise integration patterns for Spring. |
| [Easy Batch](https://github.com/j-easy/easy-batch) | 🟢 Open source | MIT | 2/5 | Simple batch processing framework. **In maintenance mode.** |

### CQRS and Event Sourcing

Commands, queries and stored events.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Axon Framework](https://github.com/AxonIQ/AxonFramework) | 🔵 Open core | Apache-2.0 | 4/5 | CQRS, DDD and event sourcing framework. **Axon Server and some modules have commercial licenses.** |
| [KurrentDB Java Client](https://github.com/kurrent-io/KurrentDB-Client-Java) | 🟢 Open source | Apache-2.0 | 3/5 | Client for KurrentDB, formerly EventStoreDB. |
| [Spring Modulith](https://github.com/spring-projects/spring-modulith) | 🟢 Open source | Apache-2.0 | 3/5 | Modular monoliths with verified boundaries and events. |
| [Eventuate Tram](https://github.com/eventuate-tram/eventuate-tram-core) | 🟢 Open source | Apache-2.0 | 2/5 | Transactional messaging with the outbox pattern. |

### Background Jobs and Scheduling

Running work outside the request.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [XXL-JOB](https://github.com/xuxueli/xxl-job) | 🟢 Open source | GPL-3.0 | 5/5 | Distributed scheduling platform with an admin console. |
| [Quartz](https://github.com/quartz-scheduler/quartz) | 🟢 Open source | Apache-2.0 | 4/5 | Full-featured job scheduler. |
| [ShedLock](https://github.com/lukas-krecan/ShedLock) | 🟢 Open source | Apache-2.0 | 4/5 | Makes sure a scheduled task runs once across nodes. |
| [cron-utils](https://github.com/jmrozanec/cron-utils) | 🟢 Open source | Apache-2.0 | 3/5 | Parses, validates and describes cron expressions. |
| [db-scheduler](https://github.com/kagkarlsson/db-scheduler) | 🟢 Open source | Apache-2.0 | 3/5 | Persistent cluster-friendly scheduler using one table. |
| [JobRunr](https://github.com/jobrunr/jobrunr) | 🔵 Open core | LGPL-3.0 or commercial | 3/5 | Background jobs from Java lambdas, with a dashboard. **JobRunr Pro is commercial.** |

### Workflow, State Machine and Rules

Modeling processes and decisions.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Conductor](https://github.com/conductor-oss/conductor) | 🟢 Open source | Apache-2.0 | 5/5 | Workflow orchestration started at Netflix. |
| [Activiti](https://github.com/Activiti/Activiti) | 🟢 Open source | Apache-2.0 | 4/5 | BPMN workflow engine. |
| [Drools](https://github.com/apache/incubator-kie) | 🟢 Open source | Apache-2.0 | 4/5 | Business rules engine. |
| [Flowable](https://github.com/flowable/flowable-engine) | 🔵 Open core | Apache-2.0 | 4/5 | BPMN, CMMN and DMN engines. **Flowable Enterprise is commercial.** |
| [Camunda 8 Java Client](https://github.com/camunda/camunda) | 🟢 Open source | Apache-2.0 | 3/5 | Client for the Zeebe-based Camunda 8 platform. **Self-managed production use of the platform needs a paid license.** |
| [Easy Rules](https://github.com/j-easy/easy-rules) | 🟢 Open source | MIT | 3/5 | Simple rules engine. **In maintenance mode.** |
| [Temporal Java SDK](https://github.com/temporalio/sdk-java) | 🟢 Open source | Apache-2.0 | 3/5 | Durable execution on a Temporal server. |
| [Camunda 7](https://github.com/camunda/camunda-bpm-platform) | 🔵 Open core | Apache-2.0 | 2/5 | BPMN workflow and decision engine. **The Community Edition has reached end of life.** |
| [Spring Statemachine](https://github.com/spring-attic/spring-statemachine) | 🟢 Open source | Apache-2.0 | 2/5 | State machines for Spring applications. **4.0.x is the last open source line. Later versions are only for Tanzu Spring customers.** |

### Distributed Systems and Concurrency

Actors, coordination and parallel work.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache Dubbo](https://github.com/apache/dubbo) | 🟢 Open source | Apache-2.0 | 5/5 | RPC and service governance framework. |
| [Apache Seata](https://github.com/apache/incubator-seata) | 🟢 Open source | Apache-2.0 | 5/5 | Distributed transactions for microservices. |
| [Akka](https://github.com/akka/akka-core) | 🟡 Conditional | BSL-1.1 or commercial | 4/5 | Actor toolkit for concurrent and distributed systems. **Production use needs a commercial license. Each version becomes Apache-2.0 after 3 years.** |
| [Apache Curator](https://github.com/apache/curator) | 🟢 Open source | Apache-2.0 | 4/5 | ZooKeeper client with ready-made recipes. |
| [JGroups](https://github.com/belaban/JGroups) | 🟢 Open source | Apache-2.0 | 4/5 | Reliable group communication. |
| [Dapr Java SDK](https://github.com/dapr/java-sdk) | 🟢 Open source | Apache-2.0 | 3/5 | SDK for the Dapr runtime. |
| [LMAX Disruptor](https://github.com/LMAX-Exchange/disruptor) | 🟢 Open source | Apache-2.0 | 3/5 | Very fast inter-thread messaging. |
| [Apache Pekko](https://github.com/apache/pekko) | 🟢 Open source | Apache-2.0 | 2/5 | Community fork of Akka 2.6. |

### Reactive Programming

Asynchronous streams.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Project Reactor](https://github.com/reactor/reactor-core) | 🟢 Open source | Apache-2.0 | 5/5 | Reactive foundation of Spring WebFlux. |
| [RxJava](https://github.com/ReactiveX/RxJava) | 🟢 Open source | Apache-2.0 | 5/5 | Reactive extensions for the JVM. |
| [Mutiny](https://github.com/smallrye/smallrye-mutiny) | 🟢 Open source | Apache-2.0 | 3/5 | Event-driven reactive library used by Quarkus. |

### Resilience and Rate Limiting

Handling failure and load.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Sentinel](https://github.com/alibaba/Sentinel) | 🟢 Open source | Apache-2.0 | 5/5 | Flow control and circuit breaking. |
| [Bucket4j](https://github.com/bucket4j/bucket4j) | 🟢 Open source | Apache-2.0 | 4/5 | Token-bucket rate limiting, also distributed. |
| [Resilience4j](https://github.com/resilience4j/resilience4j) | 🟢 Open source | Apache-2.0 | 4/5 | Circuit breaker, retry, bulkhead and rate limiter. |
| [Failsafe](https://github.com/failsafe-lib/failsafe) | 🟢 Open source | Apache-2.0 | 3/5 | Composable policies for retries and timeouts. |
| [Hystrix](https://github.com/Netflix/Hystrix) | 🟢 Open source | Apache-2.0 | 3/5 | Latency and fault tolerance library from Netflix. **In maintenance mode.** |

### Dependency Injection

Containers outside the big frameworks.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Dagger](https://github.com/google/dagger) | 🟢 Open source | Apache-2.0 | 5/5 | Compile-time dependency injection. |
| [Weld](https://github.com/weld/core) | 🟢 Open source | Apache-2.0 | 4/5 | Reference implementation of Jakarta CDI. |
| [Avaje Inject](https://github.com/avaje/avaje-inject) | 🟢 Open source | Apache-2.0 | 3/5 | Compile-time dependency injection for services. |
| [Guice](https://github.com/google/guice) | 🟢 Open source | Apache-2.0 | 3/5 | Lightweight run-time dependency injection. |

### Object Mapping

Converting between types.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [MapStruct](https://github.com/mapstruct/mapstruct) | 🟢 Open source | Apache-2.0 | 5/5 | Generates type-safe mappers at compile time. |
| [ModelMapper](https://github.com/modelmapper/modelmapper) | 🟢 Open source | Apache-2.0 | 5/5 | Convention-based mapping with reflection. |
| [Dozer](https://github.com/DozerMapper/dozer) | 🟢 Open source | Apache-2.0 | 3/5 | Recursive bean copier. |
| [Orika](https://github.com/orika-mapper/orika) | 🟢 Open source | Apache-2.0 | 3/5 | Bean mapper with bytecode generation. |

### Validation

Checking input.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache Commons Validator](https://github.com/apache/commons-validator) | 🟢 Open source | Apache-2.0 | 5/5 | Validators for emails, URLs, dates and codes. |
| [Hibernate Validator](https://github.com/hibernate/hibernate-validator) | 🟢 Open source | Apache-2.0 | 5/5 | Reference implementation of Jakarta Validation. |
| [json-schema-validator](https://github.com/networknt/json-schema-validator) | 🟢 Open source | Apache-2.0 | 4/5 | Validates JSON against JSON Schema. |
| [YAVI](https://github.com/making/yavi) | 🟢 Open source | Apache-2.0 | 2/5 | Lambda-based validation without annotations. |

### Boilerplate Reduction and Code Generation

Writing less code.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Lombok](https://github.com/projectlombok/lombok) | 🟢 Open source | MIT | 5/5 | Generates getters, builders and more from annotations. |
| [Immutables](https://github.com/immutables/immutables) | 🟢 Open source | Apache-2.0 | 4/5 | Generates immutable value objects. |
| [JavaParser](https://github.com/javaparser/javaparser) | 🟢 Open source | LGPL-3.0 or Apache-2.0 | 4/5 | Parses, analyzes and transforms Java source. |
| [AutoValue](https://github.com/google/auto) | 🟢 Open source | Apache-2.0 | 3/5 | Generated immutable value classes. |
| [RecordBuilder](https://github.com/Randgalt/record-builder) | 🟢 Open source | Apache-2.0 | 3/5 | Builders and withers for records. |
| [JavaPoet](https://github.com/palantir/javapoet) | 🟢 Open source | Apache-2.0 | 1/5 | API for generating Java source files, Palantir's fork of the Square original. |

### Bytecode and AOP

Changing classes.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [ASM](https://asm.ow2.io/) | 🟢 Open source | BSD-3-Clause | 5/5 | Low-level bytecode manipulation. |
| [AspectJ](https://github.com/eclipse-aspectj/aspectj) | 🟢 Open source | EPL-2.0 | 5/5 | Aspect-oriented programming for Java. |
| [Byte Buddy](https://github.com/raphw/byte-buddy) | 🟢 Open source | Apache-2.0 | 5/5 | Creates and changes classes at run time. |
| [Javassist](https://github.com/jboss-javassist/javassist) | 🟢 Open source | MPL-1.1, LGPL-2.1 or Apache-2.0 | 5/5 | Bytecode editing with a source-level API. |

### Logging

Recording what happened.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache Log4j 2](https://github.com/apache/logging-log4j2) | 🟢 Open source | Apache-2.0 | 5/5 | Logging with asynchronous loggers and plugins. |
| [Logback](https://github.com/qos-ch/logback) | 🟢 Open source | EPL-2.0 or LGPL-2.1 | 5/5 | Native SLF4J implementation and Spring Boot default. |
| [SLF4J](https://github.com/qos-ch/slf4j) | 🟢 Open source | MIT | 5/5 | The standard logging facade. |
| [Logstash Logback Encoder](https://github.com/logfellow/logstash-logback-encoder) | 🟢 Open source | Apache-2.0 or MIT | 4/5 | JSON output for Logback. |
| [tinylog](https://github.com/tinylog-org/tinylog) | 🟢 Open source | Apache-2.0 | 4/5 | Lightweight logging framework. |
| [Flogger](https://github.com/google/flogger) | 🟢 Open source | Apache-2.0 | 1/5 | Fluent logging API from Google. |

### Monitoring and Observability

Metrics, traces, errors and profiling.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache SkyWalking](https://github.com/apache/skywalking) | 🟢 Open source | Apache-2.0 | 5/5 | APM platform with a Java agent. |
| [Dropwizard Metrics](https://github.com/dropwizard/metrics) | 🟢 Open source | Apache-2.0 | 5/5 | Classic metrics library. |
| [Micrometer](https://github.com/micrometer-metrics/micrometer) | 🟢 Open source | Apache-2.0 | 5/5 | Metrics facade for many monitoring systems. |
| [JProfiler](https://www.ej-technologies.com/jprofiler) | 🔴 Commercial | Proprietary | 4/5\* | Profiler for CPU, memory, threads and databases. |
| [OpenTelemetry Java](https://github.com/open-telemetry/opentelemetry-java) | 🟢 Open source | Apache-2.0 | 4/5 | Vendor-neutral traces, metrics and logs. |
| [Prometheus Java Client](https://github.com/prometheus/client_java) | 🟢 Open source | Apache-2.0 | 4/5 | Official Prometheus instrumentation. |
| [Sentry Java SDK](https://github.com/getsentry/sentry-java) | 🟢 Open source | MIT | 4/5 | Error and performance monitoring client. **The hosted service has paid plans.** |
| [Spring Boot Admin](https://github.com/codecentric/spring-boot-admin) | 🟢 Open source | Apache-2.0 | 4/5 | Admin UI for Spring Boot applications. |
| [YourKit](https://www.yourkit.com/java/profiler/) | 🔴 Commercial | Proprietary | 4/5\* | CPU and memory profiler. |
| [Elastic APM Java Agent](https://github.com/elastic/apm-agent-java) | 🟢 Open source | Apache-2.0 | 3/5 | Application performance agent for Elastic. |

### Configuration and Feature Flags

Changing behavior without redeploying.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache Commons Configuration](https://github.com/apache/commons-configuration) | 🟢 Open source | Apache-2.0 | 5/5 | Configuration from many sources. |
| [dotenv-java](https://github.com/cdimascio/dotenv-java) | 🟢 Open source | Apache-2.0 | 5/5 | Loads `.env` files. |
| [Typesafe Config](https://github.com/lightbend/config) | 🟢 Open source | Apache-2.0 | 5/5 | HOCON, JSON and properties configuration. |
| [FF4J](https://github.com/ff4j/ff4j) | 🟢 Open source | Apache-2.0 | 3/5 | Feature flags with audit and a web console. |
| [LaunchDarkly Java SDK](https://github.com/launchdarkly/java-core) | 🟢 Open source | Apache-2.0 | 3/5 | Client for LaunchDarkly. **The hosted service is commercial.** |
| [SmallRye Config](https://github.com/smallrye/smallrye-config) | 🟢 Open source | Apache-2.0 | 3/5 | MicroProfile Config implementation. |
| [Togglz](https://github.com/togglz/togglz) | 🟢 Open source | Apache-2.0 | 3/5 | Feature flags with an admin console. |
| [Unleash Java SDK](https://github.com/Unleash/unleash-java-sdk) | 🟢 Open source | Apache-2.0 | 3/5 | Client for the Unleash feature flag server. |
| [OpenFeature Java SDK](https://github.com/open-feature/java-sdk) | 🟢 Open source | Apache-2.0 | 2/5 | Vendor-neutral feature flag API. |

### JSON, XML and Serialization

Data formats.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache Avro](https://github.com/apache/avro) | 🟢 Open source | Apache-2.0 | 5/5 | Schema-based binary serialization. |
| [fastjson2](https://github.com/alibaba/fastjson2) | 🟢 Open source | Apache-2.0 | 5/5 | Fast JSON library from Alibaba. |
| [Gson](https://github.com/google/gson) | 🟢 Open source | Apache-2.0 | 5/5 | Simple JSON conversion from Google. **In maintenance mode.** |
| [Jackson](https://github.com/FasterXML/jackson-databind) | 🟢 Open source | Apache-2.0 | 5/5 | The de facto standard JSON library. |
| [Jayway JsonPath](https://github.com/json-path/JsonPath) | 🟢 Open source | Apache-2.0 | 5/5 | XPath-like queries for JSON. |
| [JSON-java](https://github.com/stleary/JSON-java) | 🟢 Open source | Public domain | 5/5 | Small reference JSON implementation. |
| [Protocol Buffers](https://github.com/protocolbuffers/protobuf) | 🟢 Open source | BSD-3-Clause | 5/5 | Official Protocol Buffers runtime. |
| [SnakeYAML](https://bitbucket.org/snakeyaml/snakeyaml) | 🟢 Open source | Apache-2.0 | 5/5 | YAML parser and emitter. |
| [Eclipse Yasson](https://github.com/eclipse-ee4j/yasson) | 🟢 Open source | EPL-2.0 or GPL-2.0 with Classpath Exception | 4/5 | Jakarta JSON Binding implementation. |
| [Kryo](https://github.com/EsotericSoftware/kryo) | 🟢 Open source | BSD-3-Clause | 4/5 | Fast binary object graph serialization. |
| [SnakeYAML Engine](https://bitbucket.org/snakeyaml/snakeyaml-engine) | 🟢 Open source | Apache-2.0 | 4/5 | YAML 1.2 processor. |
| [Moshi](https://github.com/square/moshi) | 🟢 Open source | Apache-2.0 | 3/5 | JSON library for Kotlin and Java. |
| [XStream](https://github.com/x-stream/xstream) | 🟢 Open source | BSD-3-Clause | 3/5 | Objects to XML and back. |
| [Apache Fory](https://github.com/apache/fory) | 🟢 Open source | Apache-2.0 | 2/5 | Fast multi-language serialization, formerly Fury. |

### CSV, Excel and Office

Working with tabular and office files.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache POI](https://github.com/apache/poi) | 🟢 Open source | Apache-2.0 | 5/5 | Excel, Word and PowerPoint files. |
| [Apache Commons CSV](https://github.com/apache/commons-csv) | 🟢 Open source | Apache-2.0 | 4/5 | Reads and writes CSV variants. |
| [Aspose.Total for Java](https://products.aspose.com/total/java/) | 🔴 Commercial | Proprietary | 4/5\* | Document APIs for Excel, Word, PDF and more. |
| [docx4j](https://github.com/plutext/docx4j) | 🟢 Open source | Apache-2.0 | 4/5 | Creates and edits Word, PowerPoint and Excel files. |
| [OpenCSV](https://opencsv.sourceforge.net/) | 🟢 Open source | Apache-2.0 | 4/5 | CSV parsing with bean binding. |
| [Apache Fesod](https://github.com/apache/fesod) | 🟢 Open source | Apache-2.0 | 3/5 | Low-memory Excel reader and writer based on EasyExcel, incubating at Apache. |
| [FastCSV](https://github.com/osiegmar/FastCSV) | 🟢 Open source | MIT | 3/5 | Fast RFC 4180 CSV library with no dependencies. |
| [univocity-parsers](https://github.com/uniVocity/univocity-parsers) | 🟢 Open source | Apache-2.0 | 3/5 | CSV, TSV and fixed-width parsers. |
| [EasyExcel](https://github.com/alibaba/easyexcel) | 🟢 Open source | Apache-2.0 | 2/5 | Low-memory Excel import and export. **Archived. Apache Fesod continues from its code.** |
| [FastExcel](https://github.com/dhatim/fastexcel) | 🟢 Open source | Apache-2.0 | 2/5 | Fast and low-memory `.xlsx` reader and writer. |

### PDF and Reporting

Creating documents and reports.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache PDFBox](https://github.com/apache/pdfbox) | 🟢 Open source | Apache-2.0 | 5/5 | Creates, edits and extracts PDF content. |
| [iText](https://github.com/itext/itext-java) | 🟡 Conditional | AGPL-3.0 or commercial | 5/5 | Full PDF toolkit, including signatures and PDF/A. **Closed-source use needs the commercial license.** |
| [JasperReports Library](https://github.com/Jaspersoft/jasperreports) | 🔵 Open core | LGPL-3.0 | 5/5 | Pixel-perfect report engine. **Jaspersoft sells commercial server and studio editions.** |
| [Apache FOP](https://github.com/apache/xmlgraphics-fop) | 🟢 Open source | Apache-2.0 | 4/5 | XSL-FO to PDF and other formats. |
| [Eclipse BIRT](https://github.com/eclipse-birt/birt) | 🟢 Open source | EPL-2.0 | 4/5\* | Reports with a visual designer. |
| [OpenPDF](https://github.com/LibrePDF/OpenPDF) | 🟢 Open source | LGPL-2.1 or MPL-2.0 | 4/5 | PDF library forked from iText 4. |
| [Stimulsoft Reports.JAVA](https://www.stimulsoft.com/en/products/reports-java) | 🔴 Commercial | Proprietary | 3/5\* | Reports and dashboards with embedded designers. |
| [DynamicReports](https://github.com/dynamicreports/dynamicreports) | 🟢 Open source | LGPL-3.0 | 2/5 | Fluent API on top of JasperReports. |
| [Open HTML to PDF](https://github.com/openhtmltopdf/openhtmltopdf) | 🟢 Open source | LGPL-2.1 | 2/5 | Renders HTML and CSS to PDF, community fork of the original. |

### Images, Barcodes and OCR

Processing pictures and codes.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache Tika](https://github.com/apache/tika) | 🟢 Open source | Apache-2.0 | 5/5 | Detects types and extracts text from many file formats. |
| [ZXing](https://github.com/zxing/zxing) | 🟢 Open source | Apache-2.0 | 5/5 | Reads and writes barcodes and QR codes. **In maintenance mode.** |
| [JavaCV](https://github.com/bytedeco/javacv) | 🟢 Open source | Apache-2.0 or GPL-2.0 with Classpath Exception | 4/5 | OpenCV, FFmpeg and other native libraries. |
| [Tess4J](https://github.com/nguyenq/tess4j) | 🟢 Open source | Apache-2.0 | 4/5 | Wrapper for the Tesseract OCR engine. |
| [Barcode4J](https://barcode4j.sourceforge.net/) | 🟢 Open source | Apache-2.0 | 3/5 | Barcode generator. |
| [Thumbnailator](https://github.com/coobird/thumbnailator) | 🟢 Open source | MIT | 3/5 | Creates high-quality thumbnails. |
| [TwelveMonkeys ImageIO](https://github.com/haraldk/TwelveMonkeys) | 🟢 Open source | BSD-3-Clause | 3/5 | Extra image formats for ImageIO. |

### Desktop and Charts

Client applications and plots.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [JavaFX](https://github.com/openjdk/jfx) | 🟢 Open source | GPL-2.0 with Classpath Exception | 5/5 | Rich client UI toolkit. |
| [Compose Multiplatform](https://github.com/JetBrains/compose-multiplatform) | 🟢 Open source | Apache-2.0 | 4/5 | Declarative Kotlin UI for desktop, mobile and web. |
| [FlatLaf](https://github.com/JFormDesigner/FlatLaf) | 🟢 Open source | Apache-2.0 | 4/5 | Modern flat look and feel for Swing. |
| [JFreeChart](https://github.com/jfree/jfreechart) | 🟢 Open source | LGPL-2.1 | 4/5 | Charts for Swing and server-side images. |
| [JxBrowser](https://teamdev.com/jxbrowser/) | 🔴 Commercial | Proprietary | 4/5\* | Embeds Chromium in Java desktop applications. |
| [XChart](https://github.com/knowm/XChart) | 🟢 Open source | Apache-2.0 | 4/5 | Simple charts with little code. |
| [SWT](https://github.com/eclipse-platform/eclipse.platform.swt) | 🟢 Open source | EPL-2.0 | 3/5 | Native widget toolkit used by Eclipse. |

### Command Line

Console applications.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [JLine](https://github.com/jline/jline3) | 🟢 Open source | BSD-3-Clause | 5/5 | Line editing, history and completion. |
| [JCommander](https://github.com/cbeust/jcommander) | 🟢 Open source | Apache-2.0 | 4/5 | Annotation-based argument parsing. |
| [Lanterna](https://github.com/mabe02/lanterna) | 🟢 Open source | LGPL-3.0 | 4/5 | Text-based terminal user interfaces. |
| [picocli](https://github.com/remkop/picocli) | 🟢 Open source | Apache-2.0 | 4/5 | Commands, colors and completion, with GraalVM support. |
| [Spring Shell](https://github.com/spring-projects/spring-shell) | 🟢 Open source | Apache-2.0 | 4/5 | Interactive shells for Spring. **In maintenance mode until December 2027.** |

### AI and Machine Learning

Models, LLMs and agents.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [ONNX Runtime](https://github.com/microsoft/onnxruntime) | 🟢 Open source | MIT | 5/5 | Runs ONNX models on CPU and GPU. |
| [Apache OpenNLP](https://github.com/apache/opennlp) | 🟢 Open source | Apache-2.0 | 4/5 | Tokenizing, tagging and entity recognition. |
| [Smile](https://github.com/haifengl/smile) | 🟡 Conditional | GPL-3.0 or commercial | 4/5 | Broad machine learning library. **Closed-source use needs the commercial license.** |
| [Stanford CoreNLP](https://github.com/stanfordnlp/CoreNLP) | 🟡 Conditional | GPL-3.0 or commercial | 4/5 | Natural language analysis toolkit. **Distributing it in closed-source software needs a commercial license.** |
| [Weka](https://ml.cms.waikato.ac.nz/weka) | 🟢 Open source | GPL-3.0 | 4/5 | Machine learning workbench. |
| [Deeplearning4j](https://github.com/deeplearning4j/deeplearning4j) | 🟢 Open source | Apache-2.0 | 3/5 | Deep learning on the JVM. |
| [LangChain4j](https://github.com/langchain4j/langchain4j) | 🟢 Open source | Apache-2.0 | 3/5 | LLM applications with tools, memory and RAG. |
| [Spring AI](https://github.com/spring-projects/spring-ai) | 🟢 Open source | Apache-2.0 | 3/5 | LLM abstractions for Spring applications. |
| [Anthropic Java SDK](https://github.com/anthropics/anthropic-sdk-java) | 🟢 Open source | Apache-2.0 | 2/5 | Official client for the Claude API. **API usage is paid.** |
| [Deep Java Library](https://github.com/deepjavalibrary/djl) | 🟢 Open source | Apache-2.0 | 2/5 | Engine-independent deep learning. |
| [Google Agent Development Kit](https://github.com/google/adk-java) | 🟢 Open source | Apache-2.0 | 2/5 | Builds and evaluates AI agents. |
| [MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk) | 🟢 Open source | MIT | 2/5 | Model Context Protocol servers and clients. |
| [OpenAI Java SDK](https://github.com/openai/openai-java) | 🟢 Open source | Apache-2.0 | 2/5 | Official client for the OpenAI API. **API usage is paid.** |
| [Tribuo](https://github.com/oracle/tribuo) | 🟢 Open source | Apache-2.0 | 2/5 | Classification, regression and clustering from Oracle. |

### Search

Full-text search.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache Lucene](https://github.com/apache/lucene) | 🟢 Open source | Apache-2.0 | 5/5 | The search library behind Elasticsearch and Solr. |
| [Apache Solr (SolrJ)](https://github.com/apache/solr) | 🟢 Open source | Apache-2.0 | 5/5 | Client for the Solr search server. |
| [Elasticsearch Java Client](https://github.com/elastic/elasticsearch-java) | 🟢 Open source | Apache-2.0 | 5/5 | Official Elasticsearch client. |
| [Hibernate Search](https://github.com/hibernate/hibernate-search) | 🟢 Open source | Apache-2.0 | 4/5 | Full-text search for Hibernate entities. |
| [OpenSearch Java Client](https://github.com/opensearch-project/opensearch-java) | 🟢 Open source | Apache-2.0 | 3/5 | Official OpenSearch client. |
| [Meilisearch Java](https://github.com/meilisearch/meilisearch-java) | 🟢 Open source | MIT | 2/5 | Client for Meilisearch. |

### Email, SMS and Payments

External services.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Eclipse Angus Mail](https://github.com/eclipse-ee4j/angus-mail) | 🟢 Open source | EPL-2.0, GPL-2.0 with Classpath Exception or BSD-3-Clause | 4/5 | Jakarta Mail implementation. |
| [Simple Java Mail](https://github.com/bbottema/simple-java-mail) | 🟢 Open source | Apache-2.0 | 4/5 | Easy API over Jakarta Mail. |
| [Stripe Java](https://github.com/stripe/stripe-java) | 🟢 Open source | MIT | 4/5 | Client for Stripe payments. **Transactions are charged by Stripe.** |
| [Twilio Java](https://github.com/twilio/twilio-java) | 🟢 Open source | MIT | 4/5 | Client for SMS, voice and more. **The service is commercial.** |
| [SendGrid Java](https://github.com/sendgrid/sendgrid-java) | 🟢 Open source | MIT | 3/5 | Client for the SendGrid email service. **The service is commercial.** |

### Files, Storage and Networking

Object storage, SSH and compression.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache Commons Net](https://github.com/apache/commons-net) | 🟢 Open source | Apache-2.0 | 5/5 | FTP, SMTP, Telnet and other protocols. |
| [AWS SDK for Java 2](https://github.com/aws/aws-sdk-java-v2) | 🟢 Open source | Apache-2.0 | 5/5 | S3 and the other AWS services. |
| [MinIO Java SDK](https://github.com/minio/minio-java) | 🟢 Open source | Apache-2.0 | 5/5 | Client for MinIO and S3-compatible storage. |
| [Apache Commons Compress](https://github.com/apache/commons-compress) | 🟢 Open source | Apache-2.0 | 4/5 | Many archive and compression formats. |
| [Apache MINA SSHD](https://github.com/apache/mina-sshd) | 🟢 Open source | Apache-2.0 | 4/5 | SSH client and server. |
| [JSch](https://github.com/mwiede/jsch) | 🟢 Open source | BSD-3-Clause | 4/5 | SSH and SFTP client, maintained fork. |
| [Zip4j](https://github.com/srikanth-lingala/zip4j) | 🟢 Open source | Apache-2.0 | 4/5 | Zip files with passwords and splitting. |
| [zstd-jni](https://github.com/luben/zstd-jni) | 🟢 Open source | BSD-2-Clause | 4/5 | Zstandard compression. |
| [Apache Commons VFS](https://github.com/apache/commons-vfs) | 🟢 Open source | Apache-2.0 | 3/5 | One API over many file systems. |
| [sshj](https://github.com/hierynomus/sshj) | 🟢 Open source | Apache-2.0 | 3/5 | SSH, SCP and SFTP client. |

### Templates, HTML and Markdown

Generating and parsing markup.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache FreeMarker](https://github.com/apache/freemarker) | 🟢 Open source | Apache-2.0 | 5/5 | General-purpose template engine. |
| [Apache Velocity](https://github.com/apache/velocity-engine) | 🟢 Open source | Apache-2.0 | 5/5 | Long-standing template engine. |
| [jsoup](https://github.com/jhy/jsoup) | 🟢 Open source | MIT | 5/5 | HTML parser, cleaner and scraper. |
| [Thymeleaf](https://github.com/thymeleaf/thymeleaf) | 🟢 Open source | Apache-2.0 | 5/5 | Natural HTML templates, common with Spring. |
| [Handlebars.java](https://github.com/jknack/handlebars.java) | 🟢 Open source | Apache-2.0 | 4/5 | Handlebars templates. |
| [commonmark-java](https://github.com/commonmark/commonmark-java) | 🟢 Open source | BSD-2-Clause | 3/5 | CommonMark parser and renderer. |
| [JTE](https://github.com/casid/jte) | 🟢 Open source | Apache-2.0 | 3/5 | Compiled, type-safe templates. |
| [Pebble](https://github.com/PebbleTemplates/pebble) | 🟢 Open source | BSD-3-Clause | 3/5 | Twig-like templates with inheritance. |
| [flexmark-java](https://github.com/vsch/flexmark-java) | 🟢 Open source | BSD-2-Clause | 2/5 | Extensible Markdown processor. |
| [Mustache.java](https://github.com/spullara/mustache.java) | 🟢 Open source | Apache-2.0 | 2/5 | Logic-less templates. |

### CMS and E-commerce

Content and shops.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Liferay Portal](https://github.com/liferay/liferay-portal) | 🔵 Open core | LGPL-2.1 or commercial | 4/5\* | Portal and digital experience platform. **The ready-made Liferay DXP bundles need a Liferay license.** |
| [Magnolia CMS](https://www.magnolia-cms.com/) | 🔴 Commercial | Proprietary | 4/5\* | Digital experience platform. |
| [Broadleaf Commerce](https://github.com/BroadleafCommerce/BroadleafCommerce) | 🟡 Conditional | Fair Use License or commercial | 3/5\* | E-commerce framework based on Spring. **Community Edition is only for companies under USD 5M revenue.** |
| [OpenCms](https://github.com/alkacon/opencms-core) | 🟢 Open source | LGPL-2.1 | 3/5 | Content management system. |

### General Utilities

Extensions to the standard library.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache Commons Collections](https://github.com/apache/commons-collections) | 🟢 Open source | Apache-2.0 | 5/5 | Extra collection types. |
| [Apache Commons IO](https://github.com/apache/commons-io) | 🟢 Open source | Apache-2.0 | 5/5 | File and stream utilities. |
| [Apache Commons Lang](https://github.com/apache/commons-lang) | 🟢 Open source | Apache-2.0 | 5/5 | Helpers for the core Java classes. |
| [Guava](https://github.com/google/guava) | 🟢 Open source | Apache-2.0 | 5/5 | Collections, caching, hashing and more from Google. |
| [Hutool](https://github.com/chinabugotech/hutool) | 🟢 Open source | MulanPSL-2.0 | 5/5 | Large utility toolkit, popular in China. |
| [fastutil](https://github.com/vigna/fastutil) | 🟢 Open source | Apache-2.0 | 4/5 | Type-specific collections for primitives. |
| [Vavr](https://github.com/vavr-io/vavr) | 🟢 Open source | Apache-2.0 | 4/5 | Functional data types and persistent collections. |
| [Eclipse Collections](https://github.com/eclipse-collections/eclipse-collections) | 🟢 Open source | EPL-1.0 or BSD-3-Clause | 3/5 | Rich and memory-efficient collections. |
| [StreamEx](https://github.com/amaembo/streamex) | 🟢 Open source | Apache-2.0 | 3/5 | Extra operations for Java streams. |

### Date, Money, Math and Geospatial

Specialized data types.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Joda-Time](https://github.com/JodaOrg/joda-time) | 🟢 Open source | Apache-2.0 | 5/5 | Date library from before java.time. **Use java.time for new code.** |
| [GeoTools](https://github.com/geotools/geotools) | 🟢 Open source | LGPL-2.1 | 4/5\* | Geospatial data toolkit. |
| [Apache Commons Math](https://github.com/apache/commons-math) | 🟢 Open source | Apache-2.0 | 3/5 | Statistics, linear algebra and optimization. |
| [Indriya](https://github.com/unitsofmeasurement/indriya) | 🟢 Open source | BSD-3-Clause | 3/5 | Units of measurement, JSR 385 implementation. |
| [Joda-Money](https://github.com/JodaOrg/joda-money) | 🟢 Open source | Apache-2.0 | 3/5 | Money and currency types. |
| [JTS Topology Suite](https://github.com/locationtech/jts) | 🟢 Open source | EPL-2.0 or BSD-3-Clause | 3/5 | Geometry and spatial operations. |
| [Moneta](https://github.com/JavaMoney/jsr354-ri) | 🟢 Open source | Apache-2.0 | 3/5 | Reference implementation of the JSR 354 money API. |
| [ThreeTen-Extra](https://github.com/ThreeTen/threeten-extra) | 🟢 Open source | BSD-3-Clause | 3/5 | Extra date and time classes for java.time. |

### Unit Testing

Frameworks, assertions, mocks and test data.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [AssertJ](https://github.com/assertj/assertj) | 🟢 Open source | Apache-2.0 | 5/5 | Fluent assertions. |
| [Awaitility](https://github.com/awaitility/awaitility) | 🟢 Open source | Apache-2.0 | 5/5 | Waits for asynchronous results. |
| [EasyMock](https://github.com/easymock/easymock) | 🟢 Open source | Apache-2.0 | 5/5 | Mock objects with record and replay. |
| [JUnit](https://github.com/junit-team/junit-framework) | 🟢 Open source | EPL-2.0 | 5/5 | The standard Java test framework. |
| [Mockito](https://github.com/mockito/mockito) | 🟢 Open source | MIT | 5/5 | The most widely used mocking framework. |
| [MockK](https://github.com/mockk/mockk) | 🟢 Open source | Apache-2.0 | 5/5 | Mocking for Kotlin. |
| [Spock](https://github.com/spockframework/spock) | 🟢 Open source | Apache-2.0 | 5/5 | Expressive specifications in Groovy. |
| [TestNG](https://github.com/testng-team/testng) | 🟢 Open source | Apache-2.0 | 5/5 | Test framework with groups and data providers. |
| [ApprovalTests](https://github.com/approvals/ApprovalTests.Java) | 🟢 Open source | Apache-2.0 | 4/5 | Snapshot-style testing. |
| [Datafaker](https://github.com/datafaker-net/datafaker) | 🟢 Open source | Apache-2.0 | 4/5 | Realistic fake data, successor to Java Faker. |
| [jqwik](https://github.com/jqwik-team/jqwik) | 🟢 Open source | EPL-2.0 | 4/5 | Property-based testing on the JUnit platform. **In maintenance mode. Has an Anti-AI Usage Clause since 1.10.** |
| [Truth](https://github.com/google/truth) | 🟢 Open source | Apache-2.0 | 4/5 | Fluent assertions from Google. |
| [Hamcrest](https://github.com/hamcrest/JavaHamcrest) | 🟢 Open source | BSD-3-Clause | 3/5 | Matchers for readable assertions. |
| [PowerMock](https://github.com/powermock/powermock) | 🟢 Open source | Apache-2.0 | 3/5 | Mocks static and final members. |
| [Instancio](https://github.com/instancio/instancio) | 🟢 Open source | Apache-2.0 | 2/5 | Fills objects with random test data. |

### Integration, UI and Load Testing

Testing the running system.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Cucumber-JVM](https://github.com/cucumber/cucumber-jvm) | 🟢 Open source | MIT | 5/5 | BDD with Gherkin. |
| [REST Assured](https://github.com/rest-assured/rest-assured) | 🟢 Open source | Apache-2.0 | 5/5 | Fluent tests for REST APIs. |
| [Selenide](https://github.com/selenide/selenide) | 🟢 Open source | MIT | 5/5 | Concise UI tests on Selenium. |
| [Selenium](https://github.com/SeleniumHQ/selenium) | 🟢 Open source | Apache-2.0 | 5/5 | Browser automation through WebDriver. |
| [Testcontainers](https://github.com/testcontainers/testcontainers-java) | 🟢 Open source | MIT | 5/5 | Disposable Docker containers for tests. |
| [Gatling](https://github.com/gatling/gatling) | 🔵 Open core | Apache-2.0 | 4/5 | Load testing as code. **Gatling Enterprise is commercial.** |
| [Karate](https://github.com/karatelabs/karate) | 🔵 Open core | MIT | 4/5 | API, UI and performance tests in one syntax. **Enterprise components, such as Kafka and gRPC testing, are paid.** |
| [MockServer](https://github.com/mock-server/mockserver-monorepo) | 🟢 Open source | Apache-2.0 | 4/5 | Mocks and proxies HTTP services. |
| [Playwright for Java](https://github.com/microsoft/playwright-java) | 🟢 Open source | Apache-2.0 | 4/5 | Browser automation for Chromium, Firefox and WebKit. |
| [WireMock](https://github.com/wiremock/wiremock) | 🟢 Open source | Apache-2.0 | 4/5 | Stubs HTTP services. **WireMock Cloud is a separate paid service.** |
| [Apache JMeter](https://github.com/apache/jmeter) | 🟢 Open source | Apache-2.0 | 3/5 | Load testing with a graphical interface. |
| [Citrus](https://github.com/citrusframework/citrus) | 🟢 Open source | Apache-2.0 | 3/5 | Integration tests for messaging and APIs. |
| [Pact JVM](https://github.com/pact-foundation/pact-jvm) | 🟢 Open source | Apache-2.0 | 3/5 | Consumer-driven contract testing. |

### Code Quality and Performance

Analyzers, architecture tests and benchmarks.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [SonarQube](https://github.com/SonarSource/sonarqube) | 🔵 Open core | LGPL-3.0, SSALv1 (analyzers) | 5/5\* | Code quality and security platform. **Community Build is free. Other editions are paid.** |
| [ArchUnit](https://github.com/TNG/ArchUnit) | 🟢 Open source | Apache-2.0 | 4/5 | Architecture rules as unit tests. |
| [Checker Framework](https://github.com/typetools/checker-framework) | 🟢 Open source | GPL-2.0 with Classpath Exception | 4/5 | Pluggable type checking. |
| [Checkstyle](https://github.com/checkstyle/checkstyle) | 🟢 Open source | LGPL-2.1 | 4/5 | Checks code against a style guide. |
| [Error Prone](https://github.com/google/error-prone) | 🟢 Open source | Apache-2.0 | 4/5 | Catches mistakes at compile time. |
| [google-java-format](https://github.com/google/google-java-format) | 🟢 Open source | Apache-2.0 | 4/5 | Opinionated formatter. |
| [JaCoCo](https://github.com/jacoco/jacoco) | 🟢 Open source | EPL-2.0 | 4/5 | Code coverage. |
| [PMD](https://github.com/pmd/pmd) | 🟢 Open source | BSD style | 4/5 | Finds common programming flaws. |
| [SpotBugs](https://github.com/spotbugs/spotbugs) | 🟢 Open source | LGPL-2.1 | 4/5 | Finds bugs in bytecode. |
| [JMH](https://github.com/openjdk/jmh) | 🟢 Open source | GPL-2.0 with Classpath Exception | 3/5 | Micro-benchmarks for the JVM. |
| [OpenRewrite](https://github.com/openrewrite/rewrite) | 🔵 Open core | Apache-2.0 (core) | 3/5 | Automated refactoring and migrations. **Many recipes are source-available, and some need a Moderne license.** |
| [PIT](https://github.com/hcoles/pitest) | 🔵 Open core | Apache-2.0 | 3/5 | Mutation testing. **Arcmutate, from the same team, sells extensions for Kotlin, Spring and Git.** |
| [NullAway](https://github.com/apache/nullaway) | 🟢 Open source | MIT | 2/5 | Fast null checks as an Error Prone plugin. |

### Build and Packaging

Building and shipping applications.

| Library | Type | License | Maturity | Description |
| --- | --- | --- | :-: | --- |
| [Apache Maven](https://github.com/apache/maven) | 🟢 Open source | Apache-2.0 | 5/5 | Declarative build and dependency management. |
| [Gradle](https://github.com/gradle/gradle) | 🔵 Open core | Apache-2.0 | 5/5\* | Build tool with Groovy or Kotlin scripts. **Develocity is commercial.** |
| [Maven Shade Plugin](https://github.com/apache/maven-shade-plugin) | 🟢 Open source | Apache-2.0 | 4/5 | Packages an application and its dependencies in one JAR. |
| [GraalVM Native Build Tools](https://github.com/graalvm/native-build-tools) | 🟢 Open source | UPL-1.0 | 3/5 | Native images from Maven and Gradle. |
| [Jib](https://github.com/GoogleContainerTools/jib) | 🟢 Open source | Apache-2.0 | 3/5 | Container images without a Docker daemon. |
| [JReleaser](https://github.com/jreleaser/jreleaser) | 🟢 Open source | Apache-2.0 | 3/5 | Releases to GitHub, Homebrew, Docker and more. |
