# Zero Trust IAM with Keycloak

## Overview

This project focuses on Identity and Access Management (IAM), Multi-Factor Authentication (MFA), and adaptive access control using Keycloak.
It was conducted as part of the Cryptographic Algorithms and Protocols course at SUP'COM.


<img width="530" height="502" alt="ztna" src="https://github.com/user-attachments/assets/98ea641e-de16-45e9-84ca-7f9ff283cdef" />


## Objectives

- Deploy Keycloak with Docker and PostgreSQL.
- Configure an Identity Provider and an OIDC client.
- Implement TOTP-based Multi-Factor Authentication.
- Explore WebAuthn/FIDO2 passwordless authentication.
- Configure adaptive authentication based on client IP addresses.

## Technologies

- Ubuntu Server 22.04
- Keycloak 26.5.6
- PostgreSQL 16
- Docker & Docker Compose
- OpenID Connect (OIDC)
- TOTP
- WebAuthn / FIDO2
- Python

## Laboratory Work

### 1. Keycloak Deployment
- Deployed Keycloak and PostgreSQL using Docker Compose.
- Created the `zta-lab` realm.
- Configured the `api-bancaire` OIDC client.
- Created a test user.

### 2. MFA Configuration
- Configured TOTP authentication.
- Enrolled a user with an authenticator application.
- Explored WebAuthn/FIDO2 and passkey configuration.

### 3. Adaptive MFA
- Explored conditional authentication flows.
- Installed an IP-based authenticator extension.
- Configured a browser authentication flow using network conditions and user authentication factors.

## Key Concepts

- Identity and Access Management (IAM)
- OpenID Connect (OIDC)
- Multi-Factor Authentication (MFA)
- Time-Based One-Time Password (TOTP)
- WebAuthn / FIDO2
- Conditional Authentication
- Context-Aware Access Control
- Zero Trust Principles

## Security Notes

Sensitive information such as passwords, client secrets, OTP secrets, and private keys must never be committed to this repository.

