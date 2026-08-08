# BluKeys

**BluKeys** is a self-hosted Key Management Service (KMS) built with **Java and Spring Boot** for securely managing cryptographic keys and cryptographic operations.

It is designed to provide centralized key generation, secure key storage, key versioning, rotation, signing, encryption/decryption, and JWKS support. BluKeys serves as the cryptographic trust layer for other Blu services such as **BluAuth**.

## Tech Stack

- Java
- Spring Boot
- Spring Security
- PostgreSQL
- Flyway
- Redis
- Docker
- Next.js
- Tailwind CSS

## Architecture

```mermaid
flowchart TD
    A[BluAuth] -->|Cryptographic Operations| B[BluKeys]
    B --> C[PostgreSQL]
    B --> D[Redis]
    B --> E[HSM]
````

## Ecosystem

```mermaid
flowchart LR
    A[BluAuth] --> B[BluKeys]
    B --> C[Cryptographic Keys]
    B --> D[Future HSM]
```

> 🚧 BluKeys is currently under development.

