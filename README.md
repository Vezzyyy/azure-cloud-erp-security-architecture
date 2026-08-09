# Enterprise Cloud Security Architecture, DevSecOps & ERP Cloud Migration

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Microsoft Azure](https://img.shields.io/badge/Cloud-Microsoft%20Azure-0089D6?style=flat&logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/)
[![Security](https://img.shields.io/badge/Security-Zero%20Trust%20%7C%20Key%20Vault%20%7C%20RBAC-red)](https://azure.microsoft.com/en-us/products/key-vault/)
[![DevSecOps](https://img.shields.io/badge/DevSecOps-GitHub%20Actions%20OIDC-blue?style=flat&logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![NestJS](https://img.shields.io/badge/Backend-NestJS%20%7C%20Prisma%20ORM-E0234E?style=flat&logo=nestjs&logoColor=white)](https://nestjs.com/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL%20Flexible%20Server-4169E1?style=flat&logo=postgresql&logoColor=white)](https://www.postgresql.org/)

A comprehensive Cloud Security Engineering, Architecture, and Infrastructure Hardening showcase for a multi-school University ERP Platform (**Université Internationale Bleue - UIB / FRDISI**).

This project documents the migration from a legacy, vulnerable shared hosting environment (cPanel/VPS) to a zero-hardcoded-secret, highly resilient **Microsoft Azure Cloud Architecture**.

Developed as an **Engineering Capstone & Internship Project** by *Yassine Chaouri, Souhail Ziane, Karim Hagouchi, and Mohamed Afkir* under the academic supervision of *M. Hicham Belhadaoui*.

---

## 🔍 Legacy Audit: Risk Analysis & Attack Vectors

An initial security audit of the legacy shared cPanel hosting environment identified critical systemic vulnerabilities:

| Risk Domain | Identified Vulnerability | Potential Impact | Severity |
| :--- | :--- | :--- | :--- |
| **Secret Management** | TLS Private Keys stored directly under `public_html/` | Server impersonation & MitM traffic interception | **Critical** |
| **Credential Leakage** | History traces exporting `DB_PASSWORD` variables to public `.txt` files | Unrestricted Database exfiltration & compromise | **Critical** |
| **Authentication** | WebSocket server (WSS) lacking message-level authentication | Unauthorized real-time telemetry access | **High** |
| **Access Control** | Unauthenticated Redis instance & shared root MySQL accounts | Cross-application session & data contamination | **High** |
| **Environment** | End-of-Life (EOL) Node.js runtimes (v18/v20) | Unpatched system remote code execution flaws | **High** |
| **Operations** | Manual SSH file drops; zero CI/CD automated deployment pipelines | Human error, configuration drift, zero rollback path | **Medium** |

---

## 🏗️ Target Azure Cloud Security Topology

To address all identified risks, a decoupled, multi-tier Azure infrastructure was engineered:

```text
                           [ End Users / Web Clients ]
                                        │
                                        ▼ HTTPS
                       ┌────────────────────────────────┐
                       │     Azure Static Web Apps       │
                       │    (React / Vite Frontends)     │
                       └───────────────┬────────────────┘
                                       │
                    ┌──────────────────┴──────────────────┐
                    │ HTTPS / REST API                     │ HTTPS / Content
                    ▼                                       ▼
   ┌─────────────────────────────────┐   ┌──────────────────────────────────┐
   │     Azure App Service (API)     │   │     Azure App Service (CMS)      │
   │  • NestJS / TypeScript Engine   │   │  • Payload CMS / Editorial Portal │
   │  • Managed Identity (System-Assigned) │ • Managed Identity (System-Assigned) │
   └───────────────┬─────────────────┘   └────────────────┬──────────────────┘
                   │                                       │
                   │ Key Vault Reference (Zero Secrets)    │ Key Vault Reference
                   ▼                                       ▼
   ┌──────────────────────────────────────────────────────────────────────┐
   │                        Azure Key Vault                                │
   │  • Centralized Secret Storage (`DATABASE_URL`, `JWT_SECRET`, etc.)    │
   │  • Granular Azure RBAC (`Key Vault Secrets User` Role)                │
   │  • Soft-Delete & Purge Protection Active                              │
   └────────────────────────────────────┬───────────────────────────────────┘
                                        │ TLS 1.3 / Enforced Auth
                                        ▼
   ┌──────────────────────────────────────────────────────────────────────┐
   │             Azure Database for PostgreSQL Flexible Server             │
   │  • Logically Isolated ERP (`uib_erp_prod`) & CMS Databases            │
   │  • Firewall Rule Isolation & Automated Backup Retention               │
   └──────────────────────────────────────────────────────────────────────┘
```

---

## 🛡️ Cloud Hardening & DevSecOps Implementation

### 1. Zero-Hardcoded-Secret Management

- **Managed Identities:** Both API and CMS App Services utilize Azure System-Assigned Managed Identities.
- **Key Vault References:** Application runtime environments reference secrets dynamically (`@Microsoft.KeyVault(SecretUri=...)`), preventing any plain-text secret from existing in source repositories, GitHub secrets, or build artifacts.

### 2. Passwordless OIDC DevSecOps Pipelines

- **GitHub Actions Workflows:** Built automated CI/CD pipelines using OpenID Connect (OIDC) federated credentials. Eliminates long-lived Azure service principal client secrets.

### 3. High-Integrity Academic Transaction Engine

- **Serializable Isolation:** Critical academic year closures and grade deliberations execute within atomic `Prisma.$transaction` blocks using `IsolationLevel.Serializable`.
- **Concurrency Control & Immutability:** Enforces unique database constraints preventing duplicate annual closures and hard-locks historical grade records against post-closure tampering.

### 4. Incident Post-Mortem: HTTP 500 Diagnostics

- **Root Cause Analysis:** Documented real-world Azure deployment incidents where Managed Identity RBAC propagation delay and PostgreSQL Flexible Server firewall rule mismatches caused HTTP 500 errors.
- **Remediation:** Enforced health-check endpoints (`/api/health`), correlation ID log tracing, and automated PostgreSQL firewall rule validation scripts.

---

## 📄 Academic & Security Documentation

The complete, defense-approved Capstone Report (*Conception et Sécurisation d'une Plateforme Universitaire Centralisée et Migration vers une Architecture Cloud*) is archived in `/docs/rapport_academique_erp_uib.pdf`.