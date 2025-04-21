# Python Mastery for the Java Microservices Engineer

A working reference for experienced Java and Spring Boot engineers moving into senior Python work
on backend services, microservices, and ML or NLP systems. It is not a beginner tutorial. Each
chapter covers language internals, idioms, and production practice, and anchors every concept
against its Java, Spring, or Spring Boot counterpart so that existing senior intuition carries over
rather than being set aside.

## Scope

The material is organized as 33 chapters across eight parts: orientation and the runtime model,
the language core, functions and types, classes and protocols, control flow and concurrency,
metaprogramming, microservices and APIs, and applied ML or NLP, ending with a capstone.

## How each chapter is organized

Chapters follow a consistent structure and use labeled notes that address different reader
perspectives:

- **From Java:** the mapping from the JVM, Spring, and Spring Boot model, and where the analogy
  breaks down.
- **Senior developer:** idioms and language behavior.
- **Operations and platform:** packaging, runtime, deployment, and observability.
- **Architecture:** trade-offs and structure.
- **Applied to ML and LLM systems:** using the concept in ML, NLP, and LLM-backed services.
- **Reflex:** the default approach to reach for.
- **Gotcha:** common traps for engineers arriving from Java.
- **Practice:** exercises drawn from realistic domains.

## Contents

- [00. The Python Runtime and Mental Model for Java Engineers](00-runtime-mental-model.md)
- [01. Professional Tooling and Environments](01-tooling-environments.md)
- [02. Pythonic Style and Idioms](02-pythonic-style.md)
- [03. The Python Data Model and Dunder Methods](03-data-model.md)
- [04. Sequences](04-sequences.md)
- [05. Dicts, Sets and Hashing](05-dicts-sets-hashing.md)
- [06. Unicode, Text vs Bytes](06-unicode-text-bytes.md)
- [07. References, Mutability, Copies and GC](07-references-mutability-gc.md)
- [08. Functions as First-Class Objects](08-first-class-functions.md)
- [09. Decorators in Depth](09-decorators.md)
- [10. Type Hints and Static Typing](10-type-hints.md)
- [11. Patterns with First-Class Functions](11-functional-patterns.md)
- [12. Building a Pythonic Object](12-pythonic-object.md)
- [13. Data Classes, Named Tuples and Pydantic](13-dataclasses-pydantic.md)
- [14. Protocols, ABCs and Duck Typing](14-protocols-abcs.md)
- [15. Inheritance, MRO and Mixins](15-inheritance-mro.md)
- [16. Operator Overloading and Sequences](16-operator-overloading.md)
- [17. Iterators, Generators and Lazy Pipelines](17-iterators-generators.md)
- [18. Context Managers, with and match](18-context-managers-match.md)
- [19. Concurrency Models and the GIL](19-concurrency-gil.md)
- [20. Concurrent Executors and Futures](20-executors-futures.md)
- [21. Async Programming with asyncio](21-asyncio.md)
- [22. Dynamic Attributes, Properties and Descriptors](22-descriptors-properties.md)
- [23. Class Metaprogramming](23-class-metaprogramming.md)
- [24. FastAPI and ASGI Fundamentals](24-fastapi-asgi.md)
- [25. Dependency Injection and App Structure](25-dependency-injection.md)
- [26. Data Access: SQL and NoSQL](26-data-access.md)
- [27. REST and GraphQL API Design](27-rest-graphql.md)
- [28. Security: OAuth2, JWT, OIDC](28-security.md)
- [29. Async Workloads and Messaging](29-async-workloads.md)
- [30. Testing, Packaging and Observability](30-testing-packaging-observability.md)
- [31. Python for ML/NLP](31-ml-nlp.md)
- [32. Capstone: An LLM-Backed Microservice, End to End](32-capstone.md)

## Sources

The material draws on *Fluent Python* (Ramalho), *Building Python Microservices with FastAPI*
(Bahrami), and *Microservice APIs with Python: Flask, FastAPI* (Peral).
