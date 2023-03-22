## Introduction

Vert.x clients interact with remote servers using a classic DNS name resolution, resolving an inet address to a socket address.

This proposal aims to enhance the name resolution resolution with alternative resolution (e.g Kubernetes) and selection (e.g round-robin)

## Goals

- provide an alternative configuration of a Vert.x client resolving a logical name to an inet address or socket address.
- any Vert.x client should be capable of using it when it makes sense

## Non goals 

- not be a fault tolerance mechanism or retry mechanism

## Current status

- Vert.x TCP clients rely the Netty name resolver to perform the DNS name 
  - HTTP based: HTTP/Web/gRPC/Consul
  - TCP based: Redis/Pg/MySQL/MsSQL/DB2/Stomp/MQTT/Mail
- Other clients often rely on the built-in client mechanism
  - Cassandra
  - JDBC/Oracle
  - Mongo
  - Kafka
  - RabbitMQ

## High level architecture

Vert.x core defines an API for obtaining alternative configured clients and an SPI for third party integration as well as an implementation that performs DNS resolution.

Vert.x client integrations

Extra project define SPI implementations, e.g Kubernetes.


