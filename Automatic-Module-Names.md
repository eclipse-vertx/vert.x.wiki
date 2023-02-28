Provides a reliable module name, instead of using the name derived from the JAR file, without having to target Java 9+ and/or use module-info java/class file. This can be used until there is a module-info file.

When choosing module names, [these rules](https://sormuras.github.io/blog/2018-11-16-invalid-automatic-module-names) should be taken into consideration.

Table of automatic module names and their status:

Notes:
 - The deprecated MySQL / PostgreSQL clients are not included.
 - AMPQ Bridge is not included as it will be removed in Vertx 4.
 - Module names cannot contain `-`, `..` or Java keywords, [as this article suggests](https://sormuras.github.io/blog/2018-11-16-invalid-automatic-module-names#how-to-name-a-module).

## Core
Component | Artifact id | Automatic Module Name | Status
--- | --- | --- | --- 
Vertx core | vertx-core | io.vertx.core | [Merged](https://github.com/eclipse-vertx/vert.x/pull/3401)

## Web
Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Vertx web | vertx-web | io.vertx.web | [Merged](https://github.com/vert-x3/vertx-web/pull/1608)
Vertx web client | vertx-web-client | io.vertx.web.client | [Merged](https://github.com/vert-x3/vertx-web/pull/1608)
Vertx web common | vertx-web-common | io.vertx.web.common | [Merged](https://github.com/vert-x3/vertx-web/pull/1608)
Vertx web OpenAPI | vertx-web-openapi | io.vertx.web.openapi | [Merged](https://github.com/vert-x3/vertx-web/pull/1516)
Vertx web validation | vertx-web-validation | io.vertx.web.validation | [Merged](https://github.com/vert-x3/vertx-web/pull/1608)
Vertx web templates | vertx-web-templ-[x] | io.vertx.web.template.[x] | [Merged](https://github.com/vert-x3/vertx-web/pull/1608)
Vertx web API | vertx-web-api-contract | io.vertx.web.apicontract | [Merged](https://github.com/vert-x3/vertx-web/pull/1608)
Vertx web API service | vertx-web-api-service | io.vertx.web.apiservice | [Merged](https://github.com/vert-x3/vertx-web/pull/1608)
Web GraphQL Handler | vertx-web-graphql | io.vertx.web.graphql | [Merged](https://github.com/vert-x3/vertx-web/pull/1608)
Web sstores | vertx-web-sstore-[x] | io.vertx.web.sstore.[x] | [Merged](https://github.com/vert-x3/vertx-web/pull/1608)
Web Proxy | vertx-web-proxy | io.vertx.web.proxy | Todo
Web OpenAPI Rtouer | vertx-web-openapi-router | io.vertx.web.openapi.router | Todo

## Data access

Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
MongoDB client | vertx-mongo-client | io.vertx.client.mongo | [Merged](https://github.com/vert-x3/vertx-mongo-client/pull/228)
Redis client | vertx-redis-client | io.vertx.client.redis | [Merged](https://github.com/vert-x3/vertx-redis-client/pull/231)
Cassandra client | vertx-cassandra-client | io.vertx.client.cassandra | [Merged](https://github.com/vert-x3/vertx-cassandra-client/pull/57)
Common SQL interfaces | vertx-sql-common | N/A | [Merged](https://github.com/vert-x3/vertx-sql-common/issues/69)
JDBC client | vertx-jdbc-client | io.vertx.client.jdbc | [Merged](https://github.com/vert-x3/vertx-jdbc-client/pull/184)

### Reactive SQL clients
Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
SQL client | vertx-sql-client | io.vertx.client.sql | [Merged](https://github.com/eclipse-vertx/vertx-sql-client/pull/641)
DB2 client | vertx-db2-client | io.vertx.client.sql.db2 | [Merged](https://github.com/eclipse-vertx/vertx-sql-client/pull/641)
MSSQL client | vertx-mssql-client | io.vertx.client.sql.mssql | [Merged](https://github.com/eclipse-vertx/vertx-sql-client/pull/641)
MySQL client | vertx-mysql-client | io.vertx.client.sql.mysql | [Merged](https://github.com/eclipse-vertx/vertx-sql-client/pull/641)
PostgreSQL client | vertx-pg-client | io.vertx.client.sql.pg | [Merged](https://github.com/eclipse-vertx/vertx-sql-client/pull/641)
Templates | vertx-client-sql-templates | io.vertx.client.sql.templates | [Merged](https://github.com/eclipse-vertx/vertx-sql-client/pull/641)

## Reactive
Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Reactive Streams | vertx-reactive-streams | io.vertx.reactivestreams | [Merged](https://github.com/vert-x3/vertx-reactive-streams/pull/19)
Vertx Sync | vertx-sync | N/A | - 
Kotlin coroutines | vertx-lang-kotlin-coroutines | io.vertx.kotlin.coroutines | [Merged](https://github.com/vert-x3/vertx-lang-kotlin/pull/169)

### Reactive Extensions

Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Rx code generator | vertx-rx-gen | io.vertx.rx.gen | Postponed
RxJava code generator | vertx-rx-java-gen | io.vertx.rx.java.gen | Postponed
RxJava API | vertx-rx-java | io.vertx.rx.java | Postponed 
RxJava2 Code Generator | vertx-rx-java2-gen | io.vertx.rx.java2.gen | Postponed
RxJava2 API | vertx-rx-java2 | io.vertx.rx.java2 | Postponed
JUnit 5 RxJava support | vertx-junit5-rx-java | io.vertx.junit5.rx.java | Postponed
JUnit 5 RxJava2 support | vertx-junit5-rx-java2 | io.vertx.junit5.rx.java2 | Postponed

## Microservices
Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Circuit Breaker | vertx-circuit-breaker | io.vertx.circuitbreaker | [Merged](https://github.com/vert-x3/vertx-circuit-breaker/pull/45)

### Vertx Config
Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Vertx Config | vertx-config | io.vertx.config | [Merged](https://github.com/vert-x3/vertx-config/pull/118)
Consul | vertx-config-consul | io.vertx.config.consul | [Merged](https://github.com/vert-x3/vertx-config/pull/118)
Git | vertx-config-git | io.vertx.config.git | [Merged](https://github.com/vert-x3/vertx-config/pull/118)
HOCON | vertx-config-hocon | io.vertx.config.hocon | [Merged](https://github.com/vert-x3/vertx-config/pull/118)
Kubernetes ConfigMap | vertx-config-kubernetes-configmap | io.vertx.config.configmap | [Merged](https://github.com/vert-x3/vertx-config/pull/118)
Redis | vertx-config-redis | io.vertx.config.redis | [Merged](https://github.com/vert-x3/vertx-config/pull/118)
Spring config server | vertx-config-spring-config-server | io.vertx.config.springconfigserver | [Merged](https://github.com/vert-x3/vertx-config/pull/118)
Vault | vertx-config-vault | io.vertx.config.vault | [Merged](https://github.com/vert-x3/vertx-config/pull/118)
YAML | vertx-config-yaml | io.vertx.config.yaml | [Merged](https://github.com/vert-x3/vertx-config/pull/118)
Zookeeper | vertx-config-zookeeper | io.vertx.config.zookeeper | [Merged](https://github.com/vert-x3/vertx-config/pull/118)

### Vertx Service Discovery
Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Service Discovery | vertx-service-discovery | io.vertx.servicediscovery | [Merged](https://github.com/vert-x3/vertx-service-discovery/pull/124/files)
Consul Backend | vertx-service-discovery-backend-consul | io.vertx.servicediscovery.backend.consul | [Merged](https://github.com/vert-x3/vertx-service-discovery/pull/124)
Redis Backend | vertx-service-discovery-backend-redis | io.vertx.servicediscovery.backend.redis | [Merged](https://github.com/vert-x3/vertx-service-discovery/pull/124)
Zookeeper Backend | vertx-service-discovery-backend-zookeeper | io.vertx.servicediscovery.backend.zookeeper | [Merged](https://github.com/vert-x3/vertx-service-discovery/pull/124)
Consul Bridge | vertx-service-discovery-bridge-consul | io.vertx.servicediscovery.bridge.consul | [Merged](https://github.com/vert-x3/vertx-service-discovery/pull/124)
Docker links Bridge | vertx-service-discovery-bridge-docker-links | io.vertx.servicediscovery.bridge.dockerlinks | [Merged](https://github.com/vert-x3/vertx-service-discovery/pull/124)
Docker Bridge | vertx-service-discovery-bridge-docker | io.vertx.servicediscovery.bridge.docker | [Merged](https://github.com/vert-x3/vertx-service-discovery/pull/124)
Kubernetes Bridge | vertx-service-discovery-bridge-kubernetes | io.vertx.servicediscovery.bridge.kubernetes | [Merged](https://github.com/vert-x3/vertx-service-discovery/pull/124)
Zookeeper Bridge | vertx-service-discovery-bridge-zookeeper | io.vertx.servicediscovery.bridge.zookeeper | [Merged](https://github.com/vert-x3/vertx-service-discovery/pull/124)

## Standards

Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Vertx OpenAPI | vertx-openapi | io.vertx.openapi | Done
Vertx Json Schema | vertx-json-schema | io.vertx.jsonschema | Todo
Vertx URI Template | vertx-uri-temlate | io.vertx.uritemplate | Todo

## HTTTP Proxy

Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Vertx Http Proxy | vertx-http-proxy| io.vertx.httpproxy | Todo

## MQTT
Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Vertx MQTT | vertx-mqtt | io.vertx.mqtt | [Merged](https://github.com/vert-x3/vertx-mqtt/pull/157)

## Authentication and Authorisation
Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Auth Common | vertx-auth-common | io.vertx.auth.common | [Merged](https://github.com/vert-x3/vertx-auth/pull/395)
JDBC Auth | vertx-auth-jdbc | io.vertx.auth.jdbc | [Merged](https://github.com/vert-x3/vertx-auth/pull/395)
JWT Auth | vertx-auth-jwt | io.vertx.auth.jwt | [Merged](https://github.com/vert-x3/vertx-auth/pull/395)
JWT | vertx-jwt | N/A | [Artifact code merged into vertx-auth-common](https://github.com/vert-x3/vertx-auth/issues/388)
LDAP | vertx-auth-ldap | io.vertx.auth.ldap | [Merged](https://github.com/vert-x3/vertx-auth/pull/395)
Shiro Auth | vertx-auth-shiro | io.vertx.auth.shiro | [Merged](https://github.com/vert-x3/vertx-auth/pull/395)
MongoDB Auth | vertx-auth-mongo | io.vertx.auth.mongo | [Merged](https://github.com/vert-x3/vertx-auth/pull/395)
OAuth 2 | vertx-auth-oauth2 | Io.vertx.auth.oauth2 | [Merged](https://github.com/vert-x3/vertx-auth/pull/395)
Properties | vertx-auth-properties | Io.vertx.auth.properties | [Merged](https://github.com/vert-x3/vertx-auth/pull/395)
.htdigest Auth | vertx-auth-htdigest | io.vertx.auth.htdigest | [Merged](https://github.com/vert-x3/vertx-auth/pull/395)
.htpasswd | vertx-auth-htpasswd | io.vertx.auth.htpasswd | [Merged](https://github.com/vert-x3/vertx-auth/pull/395)
SQL Auth | vertx-auth-sql | io.vertx.auth.sql | [Merged](https://github.com/vert-x3/vertx-auth/pull/395)
WebAuthN | vertx-auth-webauthn | io.vertx.auth.webauthn | [Merged](https://github.com/vert-x3/vertx-auth/pull/395)

## Messaging
Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
AMQP Client | vertx-amqp-client | io.vertx.client.amqp | [Merged](https://github.com/vert-x3/vertx-amqp-client/pull/34)
STOMP | vertx-stomp | io.vertx.stomp | [Merged](https://github.com/vert-x3/vertx-stomp/pull/67)
RabbitMQ Client | vertx-rabbitmq-client | io.vertx.client.rabbitmq | [Merged](https://github.com/vert-x3/vertx-rabbitmq-client/pull/104)
Vert.x Proton | vertx-proton | io.vertx.proton | [Merged](https://github.com/vert-x3/vertx-proton/pull/112)

## Integration

Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Kafka Client | vertx-kafka-client | io.vertx.client.kafka | [Merged](https://github.com/vert-x3/vertx-kafka-client/pull/174)
Mail Client | vertx-mail-client | io.vertx.client.mail | [Merged](https://github.com/vert-x3/vertx-mail-client/pull/146) 
Consul Client | vertx-consul-client | io.vertx.client.consul | [Merged](https://github.com/vert-x3/vertx-consul-client/pull/77)

### JCA Adaptor
Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
JCA Adapter | vertx-jca-adapter | N/A | -
JCA API | vertx-jca-api | N/A | -

## Event Bus Bridge
Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Common | vertx-bridge-common | io.vertx.eventbusbridge.common | [Merged](https://github.com/vert-x3/vertx-bridge-common/pull/6)
TCP Event Bus Bridge | vertx-tcp-eventbus-bridge | io.vertx.eventbusbridge.tcp | Under discussion
Camel Bridge | vertx-camel-bridge | io.vertx.eventbusbridge.camel | Under discussion

## Devops

Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Dropwizard metrics | vertx-dropwizard-metrics | io.vertx.metrics.dropwizard | [Merged](https://github.com/vert-x3/vertx-dropwizard-metrics/pull/98)
Micrometer | vertx-micrometer-metrics | io.vertx.metrics.micrometer | [Merged](https://github.com/vert-x3/vertx-micrometer-metrics/pull/104)
Health Check | vertx-health-check | io.vertx.healthcheck | [Merged](https://github.com/vert-x3/vertx-health-check/pull/27)
Shell | vertx-shell | io.vertx.shell | [Merged](https://github.com/vert-x3/vertx-shell/pull/44)
Docker | vertx-stack-docker | N/A | - 
Stack Manager | vertx-stack-manager | N/A | -

## Tracing
Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Zipkin | vertx-zipkin | io.vertx.tracing.zipkin | [Merged](https://github.com/eclipse-vertx/vertx-tracing/pull/5)
Opentracing | vertx-opentracing | io.vertx.tracing.opentracing | [Merged](https://github.com/eclipse-vertx/vertx-tracing/pull/5)

## Testing
Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Vertx Unit | vertx-unit | io.vertx.testing.unit | [Merged](https://github.com/vert-x3/vertx-unit/pull/70)
JUnit 5 | vertx-junit5 | io.vertx.testing.junit5 | [Merged](https://github.com/vert-x3/vertx-junit5/pull/79)

## Clustering
Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Hazelcast | vertx-hazelcast | io.vertx.clustermanager.hazelcast | [Merged](https://github.com/vert-x3/vertx-hazelcast/pull/128)
Infinispan | vertx-infinispan | io.vertx.clustermanager.infinispan | [Merged](https://github.com/vert-x3/vertx-infinispan/pull/76)
Apache Ignite | vertx-ignite | io.vertx.clustermanager.ignite | [Merged](https://github.com/vert-x3/vertx-ignite/pull/86)
Zookeeper | vertx-zookeeper | io.vertx.clustermanager.zookeeper | [Merged](https://github.com/vert-x3/vertx-zookeeper/pull/97)

## Services

Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Service Proxies | vertx-service-proxy | io.vertx.serviceproxy | [Merged](https://github.com/vert-x3/vertx-service-proxy/pull/114)
Service Factories | vertx-service-factory | N/A | - 
HTTP Service Factory | vertx-http-service-factory | N/A | -
SockJs Service Proxy | vertx-sockjs-service-proxy | io.vertx.serviceproxy.sockjs | [Merged](https://github.com/vert-x3/vertx-sockjs-service-proxy/pull/11)
Maven Service Factory | vertx-maven-service-factory | N/A | - 

### gRPC
Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
gRPC | vertx-grpc | io.vertx.grpc | [Merged](https://github.com/vert-x3/vertx-grpc/pull/69)
gRPC | vertx-grpc-client | io.vertx.grpc.client | Done
gRPC | vertx-grpc-server | io.vertx.grpc.server | Done
gRPC | vertx-grpc-common | io.vertx.grpc.common | Done
gRPC | vertx-grpc-context-storage | N/A | -
gRPC protoc plugin | vertx-grpc-protoc-plugin | N/A | - 

## Internal Magic
Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Codegen | vertx-codegen | io.vertx.codegen | [Merged](https://github.com/vert-x3/vertx-codegen/pull/302)
Docgen | vertx-docgen | N/A | - 
Codetrans | vertx-codetrans | N/A | -
Bridge Common | vertx-bridge-common | io.vertx.eventbusbridge.common | [Merged](https://github.com/vert-x3/vertx-bridge-common/pull/6) 
Distro Stack Manager | vertx-stack-manager | io.vertx.stack.manager | N/A

## Languages
Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Groovy lang | vertx-lang-groovy | N/A | N/A

### Kotlin

Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Kotlin gen | vertx-lang-kotlin-gen | io.vertx.kotlin.gen | Under discussion
Kotling lang | vertx-lang-kotlin | io.vertx.kotlin | [Merged](https://github.com/vert-x3/vertx-lang-kotlin/pull/169)

### Scala

Component | Artifact id | Automatic Module Name | Status 
--- | --- | --- | --- 
Scala lang codegen | vertx-lang-scala-codegen | N/A | -
Scala language support | vertx-lang-scala_2.13 | N/A | -
