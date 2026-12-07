
# Lab 1 — Requirements

## Use case diagram

![Use case diagram](use-case-diagram.svg)

Source: [use-case-diagram.puml](use-case-diagram.puml)

| Actor | Kind | What they want from the system |
|---|---|---|
| **Sender** | primary, a person | Send and track parcels. |
| **Recipient** | primary, a person | Track and collect parcels. |
| **Courier** | primary, a person | Pick up parcels for delivery and deliver them to parcel lockers. |
| **Carrier API** | supporting, an external system | Receive parcel status updates from the system. |

## Use case specification: UC3 Collect Parcel

| Field | Content |
|---|---|
| **Primary actor** | Recipient |
| **Level** | user goal |
| **Precondition** | The recipient is signed in and has a pickup code for the parcel. |
| **Success guarantee** | The parcel status is Collected, its compartment is released, and the collection is recorded in the database. |

**Main success scenario**

1. Recipient selects the parcel to collect.
2. System shows the parcel status and locker location.
3. Recipient submits the pickup code.
4. System checks the parcel ownership, status and pickup code.
5. System unlocks the compartment, and the recipient collects the parcel and closes the compartment.
6. System changes the parcel status to Collected and releases the compartment.
7. System sends the updated parcel status to Carrier API.
8. System confirms successful parcel collection.

**Extensions**

- **4a.** The pickup code is incorrect:
  System rejects the code. The use case continues at step 3.

- **4b.** The parcel status is not ReadyForPickup:
  System rejects the collection request. The use case ends.

- **4c.** The parcel does not belong to the recipient:
  System denies access. The use case ends.

- **5a.** The compartment cannot be unlocked:
  System reports the error and keeps the parcel status unchanged. The use case ends.

- **7a.** Carrier API is unavailable:
  System stores the pending status update for a later retry. The use case continues at step 8.

**Words used above.**

- **Parcel** — a shipment managed by the system.
- **Locker** — an automated parcel locker.
- **Compartment** — an individual storage space inside a locker.
- **Pickup code** — a code used to authorize parcel collection.
- **ReadyForPickup** — the parcel is available for collection.
- **Collected** — the parcel has been successfully collected.
