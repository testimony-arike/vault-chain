# 🏛️ VaultChain Protocol

**Enterprise-Grade Real-World Asset Tokenization on Bitcoin via Stacks**

---

## 🚀 Overview

**VaultChain** is a next-generation **institutional-grade protocol** for tokenizing and managing **real-world assets** (RWAs) on **Stacks**, Bitcoin's most secure and programmable Layer 2.

By anchoring every transaction to Bitcoin’s immutable ledger and incorporating full-stack compliance features, VaultChain provides a secure, transparent, and regulatory-ready foundation for fractional asset ownership.

---

## 🎯 Key Features

* **🔒 Bitcoin-Secured Ownership**: Each tokenized asset is cryptographically anchored to Bitcoin via Stacks.
* **🛡️ Regulatory Compliance**: Integrated KYC/AML controls and approval workflows.
* **💠 Fractional Liquidity**: Issue and manage fractional shares of real-world assets.
* **📜 Transparent Provenance**: Immutable asset history with block-level auditing.
* **🏢 Enterprise Security**: Multi-layered smart contract security leveraging Bitcoin hash power.

---

## 🧠 System Overview

VaultChain enables enterprises, asset managers, and institutions to tokenize high-value, traditionally illiquid assets (e.g., real estate, fine art, private equity) into digital tokens on-chain. The protocol uses a hybrid ownership model that includes both:

* **Non-Fungible Tokens (NFTs)**: Representing **primary ownership** of the underlying asset.
* **Fractional Shares (Fungible-style)**: Allowing the asset to be split into tradable units.

### 🛠️ Core Functional Areas

1. **Asset Tokenization**

   * Minting real-world assets with fractionalized shares and primary ownership NFTs.
2. **Fractional Ownership Management**

   * Transferable, divisible digital shares with compliance enforcement.
3. **Compliance Layer**

   * Built-in KYC/AML verification through configurable approval workflows.
4. **Audit & Transparency**

   * Immutable event logging for every significant transaction.

---

## 🏗️ Contract Architecture

### 1. **Contract Constants**

* `CONTRACT-OWNER`: Deployer and superuser of the protocol.
* `CONTRACT-ADMIN`: Alias for centralized control in this iteration.

### 2. **Core Data Structures**

| Component               | Type  | Purpose                                     |
| ----------------------- | ----- | ------------------------------------------- |
| `asset-registry`        | `map` | Core metadata and tokenized asset structure |
| `share-ownership`       | `map` | Fractional share balances per asset         |
| `compliance-status`     | `map` | Tracks KYC/AML approvals per asset per user |
| `events`                | `map` | Immutable logs of all key operations        |
| `asset-ownership-token` | NFT   | Primary ownership representation per asset  |

### 3. **Key Functions**

| Function                        | Access       | Description                                       |
| ------------------------------- | ------------ | ------------------------------------------------- |
| `create-asset`                  | Public       | Tokenizes a new real-world asset                  |
| `transfer-fractional-ownership` | Public       | Transfers fractional shares with compliance check |
| `set-compliance-status`         | Public/Admin | Grants/revokes KYC approval for a user            |
| `get-asset-details`             | Read-only    | Retrieves full asset metadata                     |
| `get-owner-shares`              | Read-only    | Checks the fractional share count for an owner    |
| `get-compliance-details`        | Read-only    | Returns the KYC/AML status of a user for an asset |
| `get-event`                     | Read-only    | Access event log by ID                            |

---

## 🔄 Data Flow (High-Level)

### Asset Creation

1. User calls `create-asset(...)`
2. Protocol:

   * Validates input
   * Assigns `asset-id`
   * Mints fractional shares
   * Mints NFT (ownership token)
   * Logs event
3. Asset is registered and tradable post-compliance.

### Fractional Ownership Transfer

1. Owner calls `transfer-fractional-ownership(asset-id, recipient, amount)`
2. Protocol:

   * Verifies compliance (`is-compliance-check-passed`)
   * Transfers shares
   * Transfers NFT if full ownership
   * Logs transfer event

### Compliance Workflow

1. Admin calls `set-compliance-status(asset-id, user, is-approved)`
2. Protocol records approval with timestamp and admin identity
3. Only approved users can receive asset shares

---

## 🧪 Error Handling

All public-facing functions enforce strict input and compliance validation. Error codes ensure traceable failure states:

| Error Code                    | ID   | Description                           |
| ----------------------------- | ---- | ------------------------------------- |
| `ERR-UNAUTHORIZED`            | `u1` | Caller lacks permission               |
| `ERR-INSUFFICIENT-FUNDS`      | `u2` | Not used currently (placeholder)      |
| `ERR-INVALID-ASSET`           | `u3` | Asset does not exist                  |
| `ERR-TRANSFER-FAILED`         | `u4` | NFT or share transfer failure         |
| `ERR-COMPLIANCE-CHECK-FAILED` | `u5` | User not KYC-approved                 |
| `ERR-INVALID-INPUT`           | `u6` | Input constraints violated            |
| `ERR-INSUFFICIENT-SHARES`     | `u7` | Sender lacks enough fractional shares |
| `ERR-EVENT-LOGGING`           | `u8` | Event recording failed                |

---

## 🔐 Security Considerations

* All compliance and admin functions are **restricted to contract owner**
* NFT ownership mirrors full share ownership when applicable
* Immutable audit trail using `events` map and `stacks-block-height`
* KYC/AML compliance is enforced before any share transfer

---

## 📚 Requirements

* **Clarity Language (Stacks v2+)**
* Compatible with **Stacks mainnet and testnet**
* Designed to be upgraded via modular design patterns (future versioning)

---

## 📌 Future Enhancements

* Role-based access control (delegated compliance admin roles)
* Integration with off-chain asset oracles
* Stacking yield distribution based on shareholding
* Atomic swaps or marketplace integrations for shares/NFTs
* Revocable NFT ownership for custodial asset management

---

## 📄 License

MIT © VaultChain Contributors – All rights reserved.
