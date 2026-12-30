# Northstar Financial Group

## Identity Governance & Access Management Program

| Project Information | Details |
|---|---|
| Project | Identity Governance & Access Management Lab |
| Organization | Northstar Financial Group |
| Industry | Canadian Commercial Banking |
| Project Scope | Advanced Enterprise |
| Environment | Local macOS |
| Technology Stack | MidPoint, Keycloak, Docker, PostgreSQL, GitHub |
| Project Status | Initiated |

---

## 1. Executive Summary

Northstar Financial Group is a fictional Canadian commercial bank with approximately 2,500 employees and 300 contractors operating across 15 departments.

The organization provides retail banking, commercial lending, financial services, and internal banking operations.

As the organization grows, managing digital identities, access privileges, authentication, and regulatory security requirements becomes increasingly complex.

Northstar requires a centralized Identity Governance and Access Management (IGA/IAM) program to establish consistent identity lifecycle controls, enforce least-privilege access, improve authentication security, and provide visibility into who has access to organizational resources.

This project will design and implement a simulated enterprise IAM environment using open-source identity management technologies.

The project will demonstrate how an enterprise can manage the complete identity lifecycle, govern access, centralize authentication, and establish auditable security controls.

## 2. Business Mission

Design, implement, and document an enterprise IAM architecture that:

- Centralizes identity lifecycle management.
- Establishes role-based access control (RBAC).
- Automates employee onboarding, transfers, and termination.
- Implements controlled access requests and approvals.
- Establishes periodic access reviews and certifications.
- Enforces separation of duties.
- Centralizes authentication through Single Sign-On (SSO).
- Introduces Multi-Factor Authentication (MFA).
- Establishes governance over privileged and third-party identities.
- Provides centralized identity and access auditing.

The program will use two primary identity platforms:

| Technology | Responsibility |
|---|---|
| MidPoint | Identity Governance and Administration (IGA), lifecycle management, provisioning, roles, and access governance. |
| Keycloak | Identity Provider (IdP), authentication, SSO, MFA, and identity federation. |
| PostgreSQL | Persistent application databases. |
| Docker | Containerized infrastructure and service deployment. |
| GitHub | Source control, documentation, configuration management, and version history. |

## 3. Business Objectives

The project will pursue the following objectives:

1. Establish centralized identity lifecycle management.
2. Implement RBAC across organizational departments.
3. Automate Joiner, Mover, and Leaver (JML) processes.
4. Introduce formal access request and approval workflows.
5. Implement periodic access certification.
6. Establish segregation of duties (SoD).
7. Centralize enterprise authentication through SSO.
8. Enforce MFA and appropriate authentication policies.
9. Govern privileged and third-party identities.
10. Establish identity auditing, reporting, and accountability.
11. Implement least-privilege access controls.
12. Develop repeatable and documented IAM security procedures.

## 4. Organizational Structure

Northstar operates across 15 departments.

| Department | Business Function |
|---|---|
| Human Resources | Employee management |
| Finance | Financial management and reporting |
| Retail Banking | Retail banking operations |
| Commercial Lending | Commercial banking and lending |
| Risk Management | Enterprise risk oversight |
| Compliance | Regulatory compliance |
| Internal Audit | Independent control assessments |
| IT Operations | Infrastructure and IT services |
| Information Security | Security administration |
| Customer Support | Customer service operations |
| Legal | Legal and regulatory matters |
| Marketing | Marketing operations |
| Procurement | Vendor and purchasing management |
| Executive Management | Corporate leadership |
| Operations | Enterprise business operations |

**Workforce assumptions:**

- 2,500 employees.
- 300 contractors.
- 15 departments.
- Multiple enterprise applications and business systems.
- Centralized identity governance and authentication.

## 5. IAM Functional Requirements

### 5.1 Identity Lifecycle Management

Implement automated identity lifecycle processes covering:

- Joiner: Employee onboarding and initial access provisioning.
- Mover: Department transfers, job changes, and access modifications.
- Leaver: Employee termination and access revocation.
- Contractor lifecycle management.
- Identity reconciliation.
- Inactive and orphaned identity detection.
- Identity attribute management.
- Automated provisioning and deprovisioning.

### 5.2 Identity Governance and Access Management

Implement centralized access governance through:

- Role-Based Access Control (RBAC).
- Attribute-Based Access Control (ABAC), where appropriate.
- Role hierarchies.
- Business roles and application roles.
- Entitlement management.
- Access request workflows.
- Manager and application-owner approvals.
- Segregation of Duties (SoD).
- Periodic access certification.
- Access review and remediation.

### 5.3 Authentication and Federation

Establish centralized authentication services through:

- Single Sign-On (SSO).
- Multi-Factor Authentication (MFA).
- OpenID Connect (OIDC).
- Security Assertion Markup Language (SAML).
- Identity federation.
- Authentication policies.
- Session management.
- Conditional authentication controls where supported.
- Centralized identity provider management.

### 5.4 Privileged Access Governance

Establish controls over privileged identities and administrative access:

- Privileged account identification.
- Administrative role assignment.
- Least-privilege enforcement.
- Time-limited access where supported.
- Privileged access approval workflows.
- Separation of administrative and standard accounts.
- Privileged access reviews.
- Administrative activity logging.

### 5.5 Third-Party Identity Governance

Establish governance over external identities:

- Contractor onboarding and offboarding.
- Sponsor or business-owner assignment.
- Defined access expiration dates.
- Restricted application access.
- Periodic third-party access reviews.
- Inactive external identity detection.
- Timely access revocation.

## 6. Security Principles

The architecture will follow the following security principles:

| Principle | Implementation Objective |
|---|---|
| Least Privilege | Users receive only the access required for their responsibilities. |
| Zero Trust | Access decisions consider identity, authentication, and applicable security policies. |
| Separation of Duties | Conflicting responsibilities are identified and controlled. |
| Defense in Depth | Multiple security controls protect identities and resources. |
| Strong Authentication | MFA and secure authentication policies protect user accounts. |
| Accountability | Identity and administrative activities are logged. |
| Continuous Governance | Access is periodically reviewed and reconciled. |
| Secure by Design | Security requirements are considered throughout implementation. |

## 7. Regulatory and Security Frameworks

The project will use established security and regulatory frameworks as design references.

| Framework | Relevance |
|---|---|
| OSFI Guideline B-13 | Technology and Cyber Risk Management. |
| OSFI Guideline B-10 | Third-Party Risk Management. |
| NIST Cybersecurity Framework 2.0 | Enterprise cybersecurity risk management. |
| NIST SP 800-53 | Security and privacy control catalogue. |

These frameworks will be used to develop security requirements, map IAM controls, and evaluate implementation gaps.

**Important:** This is a simulated learning environment. Implementing selected controls does not establish regulatory compliance or constitute an OSFI compliance assessment.

## 8. High-Level Architecture

The intended architecture separates identity governance from authentication.

```mermaid
flowchart TB
    HR[Human Resources]
    CONTRACTORS[Contractor Management]
    USERS[Employees and Contractors]

    subgraph IGA["Identity Governance - MidPoint"]
        MID[MidPoint IGA]
        LIFECYCLE[Identity Lifecycle]
        RBAC[Roles and Entitlements]
        APPROVALS[Access Requests and Approvals]
        CERT[Access Certifications]
    end

    subgraph IDP["Identity Provider - Keycloak"]
        KC[Keycloak]
        SSO[SSO and Federation]
        MFA[MFA and Authentication Policies]
    end

    subgraph APPS["Enterprise Applications"]
        FIN[Financial Reporting]
        BANK[Retail Banking]
        LOAN[Commercial Lending]
        IT[IT Service Management]
    end

    subgraph DATA["Persistent Storage"]
        PG1[(MidPoint PostgreSQL)]
        PG2[(Keycloak PostgreSQL)]
    end

    HR --> MID
    CONTRACTORS --> MID
    USERS --> KC

    MID --> LIFECYCLE
    MID --> RBAC
    MID --> APPROVALS
    MID --> CERT

    MID -->|Provisioning and Governance| APPS
    KC --> SSO
    KC --> MFA

    USERS -->|Authentication| KC
    KC -->|Federated Authentication| APPS

    MID --> PG1
    KC --> PG2
```

*Architecture diagram represents the intended logical design. Actual integrations and provisioning connectors will be documented as they are implemented and tested.*

### Architecture Responsibilities

**MidPoint – Identity Governance and Administration**

MidPoint will act as the central identity governance platform.

It will be responsible for:

- Managing identity records.
- Processing employee lifecycle events.
- Managing organizational roles.
- Calculating access assignments.
- Executing provisioning and deprovisioning.
- Managing access request workflows.
- Supporting access certification.
- Maintaining identity governance records.

**Keycloak – Identity Provider**

Keycloak will provide centralized authentication services.

It will be responsible for:

- User authentication.
- Single Sign-On.
- Multi-Factor Authentication.
- OIDC and SAML federation.
- Authentication policies.
- Identity provider integration.
- Application authentication.

**PostgreSQL – Database Infrastructure**

PostgreSQL will provide persistent storage for the identity platforms, using separate application databases.

## 9. Project Phases and Milestones

The project will be delivered through structured implementation phases.

| Phase | Description | Status |
|---|---|---|
| 1 | Requirements and Infrastructure Foundation | Initiated |
| 2 | MidPoint Deployment and Configuration | Planned |
| 3 | Keycloak Deployment and Configuration | Planned |
| 4 | Identity Lifecycle Automation | Planned |
| 5 | RBAC and Access Governance | Planned |
| 6 | Access Requests and Approval Workflows | Planned |
| 7 | Authentication and Federation | Planned |
| 8 | Privileged Identity Governance | Planned |
| 9 | Audit, Certification, and Compliance Mapping | Planned |
| 10 | Security Testing and Documentation | Planned |

## 10. Success Criteria

The project will be considered functionally successful when it demonstrates:

- A working enterprise identity governance platform.
- A functioning centralized identity provider.
- Automated employee onboarding.
- Automated employee transfer and access modification.
- Successful employee deprovisioning.
- Functional RBAC and entitlement assignment.
- Tested access approval workflows.
- Working SSO and MFA.
- Demonstrable identity federation.
- Implemented segregation-of-duties controls.
- Repeatable access certification processes.
- Auditable administrative operations.
- Documented security testing and findings.
- Reproducible infrastructure deployment.

Each capability must be validated through implementation evidence and documented testing.

## 11. Project Boundaries

This project is a simulated enterprise banking environment developed exclusively for educational and professional development purposes.

The environment will not contain:

- Real banking customer information.
- Actual financial transactions.
- Production employee identities.
- Production credentials.
- Connections to real banking infrastructure.
- Live corporate identity systems.

All identities, departments, applications, and business scenarios will be fictional.

Security testing will be performed exclusively within the controlled local environment.

## 12. Technology Stack

| Technology | Purpose |
|---|---|
| macOS | Local development environment |
| Docker | Container orchestration |
| Docker Compose | Local service deployment |
| MidPoint | Identity Governance and Administration |
| Keycloak | Identity Provider and authentication |
| PostgreSQL | Relational database |
| Git | Version control |
| GitHub | Source control and documentation |
| Mermaid | Architecture and workflow diagrams |

## 13. Project Documentation

The GitHub repository will serve as the central documentation and configuration repository.

Planned documentation includes:

- Enterprise IAM architecture.
- Identity lifecycle workflows.
- Role and entitlement catalogue.
- RBAC model.
- Access control matrix.
- Segregation of duties matrix.
- Authentication architecture.
- Access request procedures.
- Privileged identity governance.
- Security control mapping.
- Audit and certification procedures.
- Test plans and implementation evidence.

## 14. Project Philosophy

Northstar Financial Group will be developed using enterprise IAM design principles.

The objective is not simply to deploy MidPoint and Keycloak, but to understand how identity governance, authentication, authorization, access management, and security controls operate together within a commercial banking environment.

Every major implementation decision should have:

1. A defined business requirement.
2. A documented technical design.
3. An identified security objective.
4. A practical implementation.
5. A validation and testing procedure.
6. Supporting documentation.

The final deliverable will be a documented, functional, and security-focused enterprise IAM laboratory demonstrating practical identity governance and security engineering capabilities.