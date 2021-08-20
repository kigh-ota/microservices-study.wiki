| Interaction | Saga | |
|---|---|---|
| Sync | No |✅|
| Sync | Yes |-|
| Async | No |🏃‍♂️|
| Async | Yes | |


## Simulated errors

- ✅Each request fails with low probability
  - e.g. validation errors, troubles in a dependent service
  - causes inconsistency
- Each server downs intermittently
  - e.g. incidents

## TODO

- ✅Try various frameworks
- ✅add artificial latency
- ✅add third-service
- 🏃‍♂️[Messaging](https://microservices.io/patterns/communication-style/messaging.html) instead of synchronous communication
  - ✅Spin up a message broker
  - ✅first/second-service: Send a message to the queue instead of calling API
    - (rollback causes inconsistency: Producer has no row; Consumer has a row)
  - 🏃‍♂️second/third-service: Consume messages on the queue
- [Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html): prevents publishing a message in case of rollback
  - first/second-service: Create outbox table
  - first/second-service: Insert a row to outbox instead of sending a message
  - first/second-service: Set up a message relay
- [Saga](https://microservices.io/patterns/data/saga.html): prevents inconsistency in case of failure in second/third-service
  - compensating transactions
  - choreography-based or orchestration-based?
- Other microservice patterns
  - CQRS?
- One-to-many interactions
- Monitoring
- Kubernetes

# Ref.

- Chris Richardson, Microservices Patterns: With examples in Java (2018), Manning Publications.
