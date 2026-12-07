
# Parcel Lockers

Parcel Lockers is a system for managing parcel delivery and collection through automated parcel lockers. The system is used by senders, recipients, and couriers. It allows users to send, track, deliver, and collect parcels without visiting a post office. The system helps prevent unauthorized parcel collection, incorrect parcel placement, and delays caused by manual parcel management.

| | |
|---|---|
| **Author** | Bundziak Alina, ІПЗ-31 |
| **Roles** | Sender, Recipient, Courier |
| **Main use case** | Collect Parcel |
| **Entity with a life cycle** | Parcel: Created → InTransit → ReadyForPickup → Collected |
| **External system** | Carrier API |

## Labs

| Lab | What is in it | Page |
|---|---|---|
| 1 — Requirements | use case diagram; the specification of one use case | [docs/1-requirements](docs/1-requirements/README.md) |
| 2 — Structure and data | class diagram; ERD; how one maps to the other | [docs/2-structure](docs/2-structure/README.md) |
| 3 — Behavior | one sequence diagram; one state machine with its state-event table | [docs/3-behavior](docs/3-behavior/README.md) |
| 4 — Architecture | C4 model: system context and container views; one decision record | [docs/4-architecture](docs/4-architecture/README.md) |
| 5 — Build and check | the code of the main use case, and the code compared with the models | [docs/5-build](docs/5-build/README.md) |

How AI was used: [docs/ai-log.md](docs/ai-log.md).

## Business rules

| # | Rule |
|---|---|
| BR-1 | A locker compartment can contain at most one parcel at a time. |
| BR-2 | A parcel can be collected only when its status is ReadyForPickup and the pickup code is correct. |
| BR-3 | A parcel with the Collected status cannot be collected again. |
