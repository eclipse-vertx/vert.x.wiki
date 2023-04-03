## Introduction

Vert.x relies on Java finalisation to close client resources that have not been closed explicitly such as HTTP, TCP or SQL clients.

Java finalizers have been deprecated for removal in [JEP 421](https://openjdk.org/jeps/421) and, Vert.x should replace them with  [cleaners](https://docs.oracle.com/javase/9/docs/api/java/lang/ref/Cleaner.html) introduced in Java 9.

## Description

Vert.x 4 uses a close future object for two purpose:

- dependency tracking that cascades close resources (e.g closing a instance Vertx closes each HTTP client created from this instance)
- cleanup resource when the close future is collected

## Shutdown sequence

When a client is collected, its resources remains active until all open connections are closed.

In Vert.x 4, it relies on the way finalizer works and Netty threads reference the selectors which will retain the resources until all connections are closed.

Using cleaners likely requires to introduce a specfici shutdown phase for clients.

## Open question

- should a close performed from the cleanup thread be blocking ?
