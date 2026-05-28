# Private Analytics via Zero-Trust Aggregation

A lightweight Python implementation of privacy-preserving data analytics using **Secure Multi-Party Computation (SMPC)** and **Additive Secret Sharing**. This architecture allows a centralized entity to calculate global analytics (e.g., total usage, averages, trends) without ever seeing or storing an individual user's raw private data.

## 🚀 The Core Philosophy: Zero-Trust

In traditional analytics architectures, users must trust a central server to receive, process, and secure their raw metrics. If that server is compromised, user privacy is breached.

This project implements a **Zero-Trust Aggregation** protocol. By leveraging cryptographic secret sharing:
1. Individual user metrics are broken down into randomized "shares".
2. These shares are distributed across independent, non-colluding analytics servers.
3. On their own, the shares look like completely random numbers (noise).
4. The servers aggregate the noise locally and only combine the *totals*, revealing the final analytical metric while keeping individual inputs perfectly hidden.

---

## 🛠️ System Architecture

The workflow consists of three distinct phases: