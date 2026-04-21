# Documentation Overview

Welcome to the Documentation as Code repository for the REST API Ticket Booking Service.
This documentation uses MkDocs for static site generation.

## Contents

- [System Specification](architecture/SSD.md)
- [System Design](architecture/SDD.md)
- [Infrastructure](architecture/ISD.md)
- [Quality Assurance](quality/test-strategy.md)
- [Developer Onboarding](developer/onboarding.md)

## Single Source of Truth
- Functional and Non-functional requirements are maintained in [SSD.md](architecture/SSD.md).
- Architecture and microservices definitions are in [SDD.md](architecture/SDD.md).
- Tests and strategies reference requirement block IDs from the SSD.

## Versioning (Версійність)
- Версія документації (наприклад, `v1.0.0`) відповідає стабільному релізу програмного продукту.
- При зміні API, додаванні нових мікросервісів або функціональних вимог створюється нова мінорна версія документації, а оновлення документації повинно відбуватися в тому ж Pull Request, що й код (Documentation as Code).
