# Identity Governance (IGA) for IAM Architects: Learning Notes

*Compiled 15 December 2026. Based on vendor documentation, Keycloak release notes and third-party comparisons. Several comparison sources are written by vendors and are biased, and product features and licensing change quickly. Verify details against the linked sources before relying on them. Related notes: `okta-architecture-notes.md`, `auth0-notes.md` and `mcp-flight-booking-notes.md`.*

## Contents

1. [Scope and confidence](#1-scope-and-confidence)
2. [What identity governance covers](#2-what-identity-governance-covers)
3. [IAM, IGA and PAM](#3-iam-iga-and-pam)
4. [The platforms](#4-the-platforms)
5. [How users authenticate to a governance tool](#5-how-users-authenticate-to-a-governance-tool)
6. [How the IdP gets populated](#6-how-the-idp-gets-populated)
7. [Architecture diagram](#7-architecture-diagram)
8. [Lifecycle sequence: joiner, request, certification, leaver](#8-lifecycle-sequence-joiner-request-certification-leaver)
9. [Keycloak and SCIM](#9-keycloak-and-scim)
10. [Minimal competency plan](#10-minimal-competency-plan)
11. [References](#11-references)

---

## 1. Scope and confidence

"IG" here means **Identity Governance** (also called IGA, Identity Governance and Administration). In some ForgeRock and Ping contexts "IG" means Identity Gateway, which is a different product.

| Topic | Status |
|---|---|
| Core IGA concepts (requests, certifications, JML, provisioning, SoD) | Standard industry concepts |
| SailPoint Identity Security Cloud and IdentityIQ authenticate users through SAML from an external IdP | Documented by SailPoint |
| OIDC for SailPoint's own login | Not verified. SAML is what I found documented. |
| Keycloak SCIM API: supported in 26.8, experimental then preview earlier | Documented in Keycloak release notes. Sources differ on which release first shipped it as experimental (26.4 or 26.6). |
| A given IGA product's connector for Keycloak's SCIM API | Not verified. Entra ID was reported as validated against the experimental release. |
| Vendor-written comparisons (SailPoint, Okta, Opal, Zluri) | Marketing-influenced. Use as hints, not verdicts. |
| Pricing and licensing | Not verified here. Confirm with each vendor. |

---

## 2. What identity governance covers

The two features most people associate with IGA are **access requests** and **access certifications**, but the scope is wider.

1. **Access requests.** Employees (or managers on their behalf) request apps and entitlements from a catalog. Approvers can be the manager, the application or entitlement owner, the role owner, and sometimes security or compliance, often in multiple steps. Approval is not always by the manager.
2. **Access certification (recertification).** Reviewers periodically confirm that people still need the access they hold. The reviewer is usually the manager, but application owners also review entitlements and privileged access. Revocations flow through to remediation in the target system, and the campaign produces audit evidence.
3. **Joiner, mover, leaver (JML) lifecycle.** HR is the source of truth. A joiner gets birthright access automatically, a mover's access changes with the new role, and a leaver's access is removed quickly.
4. **Provisioning and deprovisioning.** Connectors (often SCIM 2.0 or custom connectors) create, update and remove accounts in target systems.
5. **Role management.** Business and IT roles, RBAC and attribute-based policies, and role mining to design roles from existing access.
6. **Policies and segregation of duties (SoD).** Rules that prevent toxic combinations, with preventive checks at request time and detective checks afterwards.
7. **Account and entitlement discovery.** Collecting what access actually exists, including orphan accounts (no owner) and dormant accounts.
8. **Reporting and audit.** Evidence for regulations and standards such as SOX, ISO 27001 or HIPAA.
9. **Growing area: non-human identities and AI agents.** Vendors are adding governance for agents and service accounts, which links to the MCP topics in the companion notes.

### Glossary

| Term | Meaning |
|---|---|
| Authoritative source | The system trusted for identity data, usually HR |
| Entitlement | A specific permission in a target system (a group, role or privilege) |
| Role | A bundle of entitlements, assigned by job function or policy |
| Birthright access | Access granted automatically based on attributes such as department or location |
| Aggregation | Reading accounts and entitlements from target systems into the governance platform |
| Correlation | Matching accounts to the right person using stable attributes |
| Reconciliation | Comparing what should exist with what actually exists |
| Certification campaign | A scheduled review in which reviewers keep or revoke access |
| SoD | Segregation of duties: preventing conflicting access combinations |
| SCIM | System for Cross-domain Identity Management, a standard REST protocol for provisioning users and groups |

---

## 3. IAM, IGA and PAM

| | Question it answers | Typical tools |
|---|---|---|
| IAM (access management) | Who is this, and can they log in or call this API right now? | Keycloak, Okta, Auth0, Entra ID |
| IGA | Who should have access to what, who approved it, and is it still needed? | SailPoint, Saviynt, Okta Identity Governance, Entra ID Governance, One Identity |
| PAM | How do we protect and monitor powerful accounts (admins, root, service accounts)? | CyberArk, BeyondTrust, Delinea |

One-minute explanation: IAM decides who may log in, IGA decides who should have access and proves it, PAM protects the powerful accounts.

---

## 4. The platforms

| Platform | Starting point | Governance capability | Typical fit |
|---|---|---|---|
| Okta Identity Governance | Access management (SSO, MFA) first | Automates access requests, access certifications and lifecycle management. Positioned as an add-on to the Workforce Identity suite (per SailPoint's comparison page). | Okta customers who want governance without a second vendor |
| Microsoft Entra ID Governance | Access management (Entra ID) first | Lifecycle Workflows, Entitlement Management (access packages with approval policies) and Access Reviews. Licensed as an add-on requiring Entra ID P1 or P2. | Microsoft-centric organizations |
| SailPoint | Governance first (Identity Security Cloud, and IdentityIQ for self-managed) | Full IGA platform. Third-party reviews describe it as the most capable and most complicated, often needing specialist skills to run. | Large, heterogeneous estates with strict audit and SoD needs |
| Saviynt | Governance first | Listed in a 2026 roundup as converged IGA, PAM and application access governance. | Similar to SailPoint, with a PAM angle |

Observations:

- The pattern is real: Okta and Entra started as access management and added governance, while SailPoint and Saviynt were built for governance.
- A third-party review notes that Okta's governance features are improving but still considered less mature than dedicated IGA platforms. For Entra ID, coverage of non-Microsoft apps goes through SCIM-supported integrations or additional tooling. Treat these as opinions and test against your own apps.
- A common setup uses Okta or Entra ID for authentication with SailPoint for governance, each doing what it does best.

---

## 5. How users authenticate to a governance tool

A governance tool is **not an SSO provider for your applications**. The separate question is how its own users (administrators, access requesters, certifiers) log in. They usually authenticate through an external IdP.

**SailPoint Identity Security Cloud**
- Users authenticate with an external SSO solution acting as the SAML identity provider, and Identity Security Cloud acts as the SAML service provider.
- Users from the IdP must have matching identities in Identity Security Cloud. The SAML NameID must match what the IdP sends.
- Just-in-time account provisioning can be enabled so an account is created automatically when a user without one authenticates. Treat it as a convenience for edge cases, since governance identities should come from HR to keep lifecycle and certification trustworthy.
- Users with an elevated level can bypass the IdP if it is unavailable, as a continuity option.
- SAML Single Logout is not supported.

**SailPoint IdentityIQ (self-managed)**
- Supports rule-based and SAML-based SSO. A SAML correlation rule matches a SailPoint identity with the SAML assertion from the IdP.
- Also describes pass-through authentication against a connected source.

**Key point:** a person can log in only if both a SailPoint identity (from HR and other sources) and an IdP account exist, linked by a stable attribute such as employee ID or email.

---

## 6. How the IdP gets populated

Two separate populations must match: **governance identities** (built from the HR source plus aggregated systems) and **IdP accounts** (for authentication).

| Pattern | Flow | Who creates the IdP account |
|---|---|---|
| A. HR to IdP directly | HR (for example Workday) provisions into Okta or Entra ID through the IdP's own HR integration. The governance platform also reads HR and aggregates the IdP, then governs access on top. | The IdP's lifecycle feature |
| B. HR to governance platform to targets | The governance platform ingests HR, creates the identity, and a joiner event provisions accounts (directory, IdP, apps) through connectors or SCIM. | The governance platform |
| C. HR to AD to IdP | The directory account is created first, and the IdP syncs from it (for example Entra Connect, or an Okta AD agent). The governance platform reads both. | The directory team or the governance platform, then sync |

**Design rule:** pick one owner of account creation. If both the IdP's HR integration and the governance platform try to create accounts, you get duplicates and conflicts.

---

## 7. Architecture diagram

The IdP appears twice: it **authenticates** people into the governance portal and apps, and it is also a **target** that the governance platform provisions into and aggregates from.

```mermaid
flowchart TD
    HR["HR system - authoritative source, for example Workday"]
    MGR["Employees, managers, application owners and auditors"]

    subgraph GOV["Governance platform - SailPoint, Saviynt, Okta Identity Governance or Entra ID Governance"]
        ID["Identity store - correlated identities and lifecycle state"]
        REQ["Access requests and approvals"]
        CERT["Certification campaigns"]
        POL["Roles, policies and SoD rules"]
        PROV["Provisioning engine - connectors and SCIM client"]
    end

    subgraph IDP["Identity provider - Keycloak, Okta or Entra ID"]
        AUTH["Authentication - SSO and MFA"]
        IDPACC["IdP accounts, groups and roles"]
    end

    subgraph TGT["Target systems"]
        DIR["Directory - Active Directory or LDAP"]
        APPS["Business apps - SaaS, SAP, databases"]
    end

    HR -->|"joiner, mover, leaver feed"| ID
    ID --> POL
    POL --> REQ
    POL --> CERT
    MGR -->|"request, approve, certify"| REQ
    MGR -->|"review and revoke"| CERT
    REQ --> PROV
    CERT --> PROV

    PROV -->|"SCIM or connector - create, update, remove"| IDPACC
    PROV -->|"connector"| DIR
    PROV -->|"connector or SCIM"| APPS

    IDPACC -.->|"aggregation"| ID
    DIR -.->|"aggregation"| ID
    APPS -.->|"aggregation"| ID

    MGR -->|"log in"| AUTH
    AUTH -->|"SAML assertion to the governance portal"| GOV
    AUTH -->|"SSO"| APPS
    HR -.->|"pattern A - HR integration provisions the IdP directly"| IDPACC

    classDef hr fill:#fff2cc,stroke:#d6b656,color:#000
    classDef gov fill:#dae8fc,stroke:#6c8ebf,color:#000
    classDef idp fill:#d5e8d4,stroke:#82b366,color:#000
    classDef tgt fill:#e1d5e7,stroke:#9673a6,color:#000
    class HR,MGR hr
    class ID,REQ,CERT,POL,PROV gov
    class AUTH,IDPACC idp
    class DIR,APPS tgt
```

<!-- Optional raster version of the diagram:
![Governance, IdP and target flows](images/iga-architecture.png)
-->

---

## 8. Lifecycle sequence: joiner, request, certification, leaver

This follows pattern B, where the governance platform creates accounts from the HR feed.

```mermaid
sequenceDiagram
    autonumber
    participant HR as HR system
    participant G as Governance platform
    participant P as IdP - Keycloak, Okta or Entra ID
    participant T as Target apps
    actor E as Employee
    actor M as Manager

    HR->>G: New hire record - joiner
    G->>G: Aggregate, correlate, create the identity and set lifecycle state
    G->>P: Provision the IdP account via SCIM or connector - birthright access
    G->>T: Provision base app accounts
    E->>P: First login with MFA
    P-->>E: SSO to apps and to the governance portal over SAML
    E->>G: Request extra access, for example a CRM role
    G->>G: Preventive SoD check
    G->>M: Approval task
    M-->>G: Approve
    G->>T: Provision the entitlement
    Note over G,M: Periodic certification campaign
    G->>M: Review each report's access
    M-->>G: Certify or revoke
    G->>T: Remove revoked access
    HR->>G: Termination - leaver
    G->>P: Disable the IdP account
    G->>T: Deprovision accounts
```

<!-- Optional raster version of the diagram:
![Lifecycle sequence](images/iga-lifecycle.png)
-->

---

## 9. Keycloak and SCIM

**Correction to earlier assumptions:** older Keycloak versions had no built-in SCIM server, but recent versions do. The SCIM API went through experimental and preview stages and is now supported.

| Release | SCIM status |
|---|---|
| 26.4 or 26.6 (sources differ) | Experimental. Keycloak's own February 2026 post targeted the first experimental release at 26.6, while a May 2026 third-party analysis says 26.4. |
| 26.7 (July 2026) | Promoted to preview. Disabled by default. Enable with the `scim-api` feature. |
| 26.8 (1 October 2026) | Promoted from preview to **supported**. Improvements include multivalued user attributes, User Profile permissions, Fine-Grained Admin Permissions in search filters, and better performance for large user bases. |

### How it works

- **Role:** Keycloak acts as a **SCIM service provider** (a SCIM target). An IGA platform, HR system or another IdP acts as the SCIM client and pushes users and groups into a realm.
- **Enabling it:** start Keycloak with the `scim-api` feature, and set `scimApiEnabled=true` on the realm. The SCIM base URL is `/realms/{realm}/scim/v2`.
- **Initial scope (26.6 plan):** a limited set of SCIM filters, pagination, bearer-token authorization, core SCIM schemas, and fine-grained permissions based on realm admin roles and FGAP.
- **Attribute mapping:** the User Profile feature maps realm user attributes to SCIM user attributes.
- **Authorization model:** it reuses the Admin API permission model. At least in the early releases there was no SCIM-specific role.
- **Not yet covered:** Keycloak as a SCIM **client** (to integrate with external IdPs) was still being explored.

### Limitations reported against the earlier experimental release

A third-party analysis of the experimental release (26.4) noted:
- Per-realm only, with no Organizations support in the initial release. A B2B SaaS needing one SCIM endpoint per customer would need a realm per customer.
- Custom attributes (such as `costCenter`) could not be surfaced until a future release.
- Entra ID was validated as a client. Compatibility with other IdPs and IGA tools was not established.

Some of these may be resolved in 26.8, so re-test against the version you plan to run.

### Older versions

The community extension `keycloak-scim-server` from Metatavu provides SCIM 2.0 for users and groups, with realm-level and organization-level endpoints (organization-level needs Keycloak 26+ with the Organizations feature). It supports Keycloak authentication and external authentication from Entra ID.

### Practical checklist

1. Confirm the Keycloak version and whether `scim-api` is enabled.
2. Confirm that your IGA platform's SCIM client works against Keycloak, including the attributes you need (test with a pilot group).
3. Map SCIM attributes to User Profile attributes, and plan for custom attributes.
4. Use a service account with only the permissions SCIM needs (FGAP), and bearer tokens managed like any other secret.
5. Decide who owns account creation (section 6) so provisioning does not conflict with LDAP federation or other sources.

### Related: ID-JAG in Keycloak

Keycloak 26.7 added partial experimental support for the Identity Assertion JWT Authorization Grant (feature `identity-assertion-jwt`). It implements only the **receiving authorization server role**: accepting ID-JAG assertions at the token endpoint and issuing access tokens. Other parts of the specification are not implemented, so the complete flow is not supported. This updates the earlier note in `mcp-flight-booking-notes.md` that Keycloak support was unverified.

---

## 10. Minimal competency plan

1. **Learn the vocabulary** in the glossary in section 2.
2. **Walk through one employee's lifecycle** end to end using the sequence in section 8: hire, role change, access request, quarterly review, resignation.
3. **Learn SCIM 2.0 basics:** `/Users` and `/Groups` resources, create, update (PUT or PATCH), delete, filtering and pagination, bearer-token authorization. Then try it against a Keycloak realm with the `scim-api` feature enabled in a test environment.
4. **Pick one platform you can reach.** Okta Identity Governance or Entra ID Governance is easier to explore if you already have a tenant or trial. SailPoint environments are usually harder to get without a partner or employer. Check trial availability.
5. **Map concepts to features** in that platform: where requests, certifications, connectors and SoD rules live.
6. **Practice the explanation:** IAM vs IGA vs PAM in one minute, and who should own account creation in your design.
7. **Next topic:** PAM (vaulting, session recording, just-in-time privileged access).

---

## 11. References

SailPoint authentication:

- Identity Security Cloud as a SAML service provider: https://documentation.sailpoint.com/saas/help/common/config_isc_service_provider.html
- IdentityIQ SSO configuration: https://documentation.sailpoint.com/identityiq/8.5/help/system_configuration/identityiq_global_settings/login_configuration/sso_configuration.html

Keycloak SCIM and ID-JAG:

- Keycloak 26.8.0 release notes: https://www.keycloak.org/2026/10/keycloak-2680-released
- Keycloak 26.7.0 release notes: https://www.keycloak.org/2026/07/keycloak-2670-released
- SCIM support survey feedback (Keycloak blog, February 2026): https://www.keycloak.org/2026/02/scim-support-survey-feedback
- Keycloak's experimental SCIM API analysis (WorkOS): https://workos.com/blog/keycloak-experimental-scim-api-vs-workos-directory-sync
- Metatavu keycloak-scim-server (community extension): https://github.com/Metatavu/keycloak-scim-server/

Platform comparisons (many are vendor-written, so treat as biased):

- SailPoint vs Okta Identity Governance (SailPoint): https://www.sailpoint.com/en-gb/compare/sailpoint-vs-okta
- Okta Identity Governance alternatives (Opal): https://www.opal.dev/blog/okta-identity-governance-alternatives
- SailPoint review and comparison with Okta and Entra ID (Zluri): https://www.zluri.com/eye-on-identity/sailpoint-review-experiences-contractor-guest-identity-governance
- Entra ID Governance vs Okta Identity Governance (Zluri): https://zluri.com/eye-on-identity/entra-id-governance-vs-okta-identity-governance-iga-comparison
- SailPoint vs Saviynt vs Entra ID Governance 2026 (Tech Insider): https://tech-insider.org/sailpoint-vs-saviynt-vs-entra-id-governance-2026/
- Top 10 user provisioning and governance tools (2026): https://guptadeepak.com/tools/top-10-user-provisioning-governance-tools/
- One Identity IGA comparison: https://origin.oneidentity.com/learn/identity-manager-vs-iga-solutions.aspx
