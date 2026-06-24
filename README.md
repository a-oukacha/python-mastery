<div align="center">
  <img src="python.png" alt="Python" width="420" />

  <h1>Python Mastery</h1>
  <p><em>For the Java & Spring Boot engineer moving into senior Python work</em></p>

  ![Chapters](https://img.shields.io/badge/chapters-33-3776AB?style=flat-square&logo=python&logoColor=white)
  ![Topics](https://img.shields.io/badge/topics-backend%20%7C%20microservices%20%7C%20ML%2FNLP-FFD43B?style=flat-square)
  ![Level](https://img.shields.io/badge/level-senior%20engineer-success?style=flat-square)
</div>

---

A working reference for experienced Java and Spring Boot engineers moving into senior Python work on backend services, microservices, and ML/NLP systems. **Not a beginner tutorial.** Each chapter covers language internals, idioms, and production practice — anchoring every concept against its Java, Spring, or Spring Boot counterpart so that existing senior intuition carries over rather than being set aside.

---

## Structure

33 chapters across **8 parts**:

| Part | Theme |
|------|-------|
| I | Orientation & the runtime model |
| II | Language core |
| III | Functions & types |
| IV | Classes & protocols |
| V | Control flow & concurrency |
| VI | Metaprogramming |
| VII | Microservices & APIs |
| VIII | Applied ML / NLP + Capstone |

---

## How each chapter is organised

Every chapter follows a consistent structure. Labeled callouts address different reader perspectives:

| Label | What it covers |
|-------|---------------|
| **From Java** | Mapping from the JVM / Spring model and where the analogy breaks |
| **Senior developer** | Idioms and subtle language behaviour |
| **Operations & platform** | Packaging, runtime, deployment, observability |
| **Architecture** | Trade-offs and structural decisions |
| **Applied to ML/LLM systems** | Using the concept in ML, NLP, and LLM-backed services |
| **Reflex** | The default approach to reach for |
| **Gotcha** | Common traps for engineers arriving from Java |
| **Practice** | Exercises drawn from realistic domains |

---

## Contents

### Part I — Orientation & Runtime

- [00. The Python Runtime and Mental Model for Java Engineers](00-runtime-mental-model.md)
- [01. Professional Tooling and Environments](01-tooling-environments.md)
- [02. Pythonic Style and Idioms](02-pythonic-style.md)

### Part II — Language Core

- [03. The Python Data Model and Dunder Methods](03-data-model.md)
- [04. Sequences](04-sequences.md)
- [05. Dicts, Sets and Hashing](05-dicts-sets-hashing.md)
- [06. Unicode, Text vs Bytes](06-unicode-text-bytes.md)
- [07. References, Mutability, Copies and GC](07-references-mutability-gc.md)

### Part III — Functions & Types

- [08. Functions as First-Class Objects](08-first-class-functions.md)
- [09. Decorators in Depth](09-decorators.md)
- [10. Type Hints and Static Typing](10-type-hints.md)
- [11. Patterns with First-Class Functions](11-functional-patterns.md)

### Part IV — Classes & Protocols

- [12. Building a Pythonic Object](12-pythonic-object.md)
- [13. Data Classes, Named Tuples and Pydantic](13-dataclasses-pydantic.md)
- [14. Protocols, ABCs and Duck Typing](14-protocols-abcs.md)
- [15. Inheritance, MRO and Mixins](15-inheritance-mro.md)
- [16. Operator Overloading and Sequences](16-operator-overloading.md)

### Part V — Control Flow & Concurrency

- [17. Iterators, Generators and Lazy Pipelines](17-iterators-generators.md)
- [18. Context Managers, `with` and `match`](18-context-managers-match.md)
- [19. Concurrency Models and the GIL](19-concurrency-gil.md)
- [20. Concurrent Executors and Futures](20-executors-futures.md)
- [21. Async Programming with asyncio](21-asyncio.md)

### Part VI — Metaprogramming

- [22. Dynamic Attributes, Properties and Descriptors](22-descriptors-properties.md)
- [23. Class Metaprogramming](23-class-metaprogramming.md)

### Part VII — Microservices & APIs

- [24. FastAPI and ASGI Fundamentals](24-fastapi-asgi.md)
- [25. Dependency Injection and App Structure](25-dependency-injection.md)
- [26. Data Access: SQL and NoSQL](26-data-access.md)
- [27. REST and GraphQL API Design](27-rest-graphql.md)
- [28. Security: OAuth2, JWT, OIDC](28-security.md)
- [29. Async Workloads and Messaging](29-async-workloads.md)
- [30. Testing, Packaging and Observability](30-testing-packaging-observability.md)

### Part VIII — Applied ML/NLP & Capstone

- [31. Python for ML/NLP](31-ml-nlp.md)
- [32. Capstone: An LLM-Backed Microservice, End to End](32-capstone.md)

---

## Sources

The material draws on:

- *Fluent Python* — Luciano Ramalho
- *Building Python Microservices with FastAPI* — Bill Bahrami
- *Microservice APIs with Python: Flask, FastAPI* — Jose Haro Peral
