
# Carbon Credit Exchange Platform

## Overview

The **Carbon Credit Exchange Platform** is a blockchain-based marketplace for trading **verified carbon offset credits**. It enables transparent project registration, issuance of credit batches, and secure credit transactions between verified participants. All data is stored on-chain for accountability, with support for verification standards and credit retirement tracking.

---

## Features

* **Project Registration** – Developers can register carbon offset projects with details such as methodology, verification body, and project type (e.g., reforestation, renewable energy).
* **Verified Credit Issuance** – Only verified projects can issue credit batches, ensuring credibility.
* **Marketplace Integration** – Facilitates buying and selling of credits between verified organizations.
* **Credit Retirement Tracking** – Supports retiring credits to offset carbon footprints permanently.
* **Compliance Support** – Tracks verification standards, CO₂ equivalent tonnage, and vintage years.

---

## Data Structures

* **`carbon-projects`** – Stores metadata for registered carbon offset projects.
* **`credit-batches`** – Tracks issued batches of credits, including vintage year, CO₂ equivalence, and status.
* **`credit-ownership`** – Records credit holders, purchase history, and retirement status.
* **`verified-organizations`** – Lists organizations allowed to trade, along with verification levels and offsets achieved.
* **`marketplace-orders`** – Handles buy/sell orders for credit trades.

---

## Key Constants

| Constant                  | Description                                                                            |
| ------------------------- | -------------------------------------------------------------------------------------- |
| `PLATFORM_OPERATOR`       | The contract deployer with administrative privileges.                                  |
| `platform-fee-percentage` | Platform commission fee (in basis points, default 2%).                                 |
| Error Codes (`ERR_...`)   | Standardized errors for unauthorized access, invalid input, insufficient credits, etc. |

---

## Core Functions

### Public Functions

* **`register-carbon-project(...)`**
  Registers a new carbon offset project with required metadata.

* **`issue-credit-batch(...)`**
  Issues a batch of credits for a verified project.

### Read-Only Functions

* **`get-project-details(project-id)`** – Retrieves project metadata.
* **`get-credit-batch-info(batch-id)`** – Retrieves details for a credit batch.
* **`get-credit-ownership(batch-id, owner)`** – Checks ownership details for a credit batch.
* **`calculate-carbon-offset(credits, co2-per-credit)`** – Calculates CO₂ offsets from a credit amount.

---

## Project Lifecycle

1. **Registration** – Project developer registers a new carbon offset project.
2. **Verification** – Project undergoes verification according to a recognized standard.
3. **Credit Issuance** – Verified projects issue credit batches for trading.
4. **Trading** – Credits are bought/sold through marketplace orders.
5. **Retirement** – Credits are marked as retired when used for carbon offset compliance.

---

## Validation Rules

* Methodology, verification standard, and verification body must meet string length and format requirements.
* Vintage year must be between **2000–2030**.
* CO₂ equivalent must be > 0 and ≤ 1,000,000 tons.
* Only the **project developer** of a verified project can issue credit batches.

---

## Example Use Cases

* A **reforestation project** registers and issues credits for sale.
* A **corporation** purchases credits to offset its annual carbon footprint.
* A **government entity** retires credits to meet climate policy goals.
* An **NGO** verifies carbon projects and updates their on-chain status.

---

## Security & Integrity

* On-chain verification checks to prevent issuance from unverified projects.
* Explicit error handling to prevent invalid operations.
* Immutable transaction records for full auditability.
