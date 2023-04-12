## Introduction

Vert.x 4 relies on Java finalization to close resources that have not been closed explicitly such as HTTP, TCP or SQL clients, as well as worker executors.

Java finalization has been deprecated for removal in [JEP 421](https://openjdk.org/jeps/421) and, Vert.x should replace them with [cleaners](https://docs.oracle.com/javase/9/docs/api/java/lang/ref/Cleaner.html) introduced in Java 9.

When a Vert.x resource becomes unreachable , it should be disposed in a way that let the opportunity to the resource in a graceful fashion.
- a client should terminate the interactions with servers instead of closing the sockets abruptly
- the worker executor should finish to execute the worker tasks and fail the pending tasks not yet executed

To achieve this, Vert.x resource should implement a graceful termination using a shutdown procedure.

## Goals

- replace vertx finalizer usage by Java cleaner
- describe and implement a shutdown sequence for Vert.x TCP clients

## Non goals

- provide a shutdown procedure for all Vertx resources (e.g servers), this might be done but in a separate effort, this effort requires to introduce client shutdown in order to replace finalization by cleaners.

## Description

### Close future

Vert.x 4 uses a close future object for two purposes:

- dependency tracking that cascades close resources (e.g closing a instance Vertx closes each HTTP client created from this instance)
- cleanup resource when the close future is collected

### Shutdown sequence

The shutdown sequence is a two steps procedure

- when the client initiates the shutdown procedure
  - it will not create new connections to the server
  - existing connections are disposed gracefully
- after existing connections are disposed
  - the client is closed
  - all resources are released

The shutdown procedure relies on a timeout to cease activity after the timeout deadline expired.

The shutdown procedure can be triggered
- when the developer invokes the shutdown method
- when the client is collected by the cleaner
- when the parent context is closed, such as verticle undeployment or on vertx instance close 

## Open question

- should a close performed from the cleanup thread be blocking ?
