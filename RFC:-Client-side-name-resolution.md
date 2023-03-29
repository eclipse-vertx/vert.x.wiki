## Introduction

Vert.x clients interact with remote servers using a DNS name resolution, resolving an inet address to a socket address.

This proposal aims to enhance the name resolution resolution with alternative resolution (e.g Kubernetes) and selection (e.g round-robin)

## Goals

- provide an alternative configuration of a Vert.x client resolving a logical name to an inet address or socket address.
- any Vert.x client should be capable of using it when it makes sense

## Non goals 

- not be a fault tolerance mechanism or retry mechanism

## Current status

- Vert.x TCP clients rely on the Netty name resolver to perform the DNS name 
  - HTTP based: HTTP/Web/gRPC/Consul
  - TCP based: Redis/Pg/MySQL/MsSQL/DB2/Stomp/MQTT/Mail
- Other clients often rely on the built-in client mechanism
  - Cassandra
  - JDBC/Oracle
  - Mongo
  - Kafka
  - RabbitMQ

## High level architecture

The effort is two fold

- Define an API to obtain a client capable of doing alternative resolution
- Define an SPI to delegate such resolution to a thirdparty provider

The target selector maintains usually some state (list of addresses, selection algorithm like round-robin) and such state must be managed by the client in order to keep it consistent and up to date from the perspective of the client.

Such state interacts with the client pool and therefore we expect the machinery to interact with the SPI implementation.

## Architecture for Vert.x HTTP client

The HTTP client uses a connection manager which maintains a list of endpoints keyed by various attributes (server name and port, proxy options, ...), each endpoint relies on a pool to manage connections to the remote server.

We can introduce a additional connection manager that delegates to the original connection manager that would perform the resolution of the name. Therefore the state would be maintained by this connection manager as a map of name -> endpoint, each endpoint holding the state of the resolver. This connection manager would interact with the original connection manager to be aware of the state of the corresponding endpoint (e.g the endpoint is disposed because all TCP connections are closed) to notify the resolver.

This split architecture allows to maintain the pool configuration for socket connections, so a name resolver to a particular endpoint would use the same connection if that endpoint is used directly or if another name resolves to this same endpoint again.

We can expect this to be valid also for Vert.x client using the Vert.x pool (SQL client, Redis client and mail client) or based on the HTTP client (Web client, gRPC client).

## Resolver implementations

todo.

