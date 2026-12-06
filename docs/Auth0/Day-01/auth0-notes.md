# Auth0: Architecture, Customization and Comparison with Okta and Keycloak

*Compiled 6 December 2026. Based on Auth0's public documentation. Vendor documentation changes often, so verify details against the linked sources before relying on them. For Okta details see the companion file `okta-architecture-notes.md`.*

## Contents

1. [Scope and confidence](#1-scope-and-confidence)
2. [Tenant model, issuers and APIs](#2-tenant-model-issuers-and-apis)
3. [Custom claims and tokens](#3-custom-claims-and-tokens)
4. [Customizing the authentication flow](#4-customizing-the-authentication-flow)
5. [Login flow diagram](#5-login-flow-diagram)
6. [Auth0 Forms](#6-auth0-forms)
7. [Developer-friendly customization](#7-developer-friendly-customization)
8. [Comparison: Keycloak, Okta and Auth0](#8-comparison-keycloak-okta-and-auth0)
9. [Trade-offs](#9-trade-offs)
10. [References](#10-references)

---

## 1. Scope and confidence

Auth0 is a proprietary SaaS customer identity (CIAM) platform, now part of Okta. Its internal architecture is not documented in the sources used here, so these notes cover the **tenant model, extensibility and developer experience**, not the internals.

| Topic | Status |
|---|---|
| Actions, triggers, Post Login capabilities | Documented |
| Issuer behavior and Multiple Custom Domains | Documented. Plan availability for Multiple Custom Domains is not verified here. |
| ACUL, CLI, Deploy CLI, Terraform provider, custom database scripts | Documented |
| Exact ordering of tenant protections vs Actions in one login | Simplified in the diagram. Confirm with tenant logs. |
| Event Streams | Announced as Early Access in May 2025. Current status not verified. |
| Auth0 platform internals (language, data store, tenant isolation) | Not covered by the sources used |

---

## 2. Tenant model, issuers and APIs

Auth0 has **no equivalent of Okta's custom authorization servers**. The structure is simpler:

- **Tenant:** the unit of isolation and configuration (applications, connections, users, Actions, settings).
- **Issuer:** determined by the domain used for the request. Auth0 issues tokens with the `iss` claim of whichever domain was used. A call to `https://tenant.us.auth0.com/authorize` gives that canonical domain as the issuer, and a call to your custom domain gives the custom domain.
- **Multiple Custom Domains (MCD):** one tenant can serve several custom domains, which gives several issuers. All custom domains in the tenant share the same client ID and client secret. Your token validation must accept every domain you use as a valid issuer, and you are responsible for trusting and validating each domain. Check your plan for availability.
- **APIs:** each API is registered with an identifier (the audience), scopes or permissions, and token settings. The audience changes per API, while the issuer stays the same.
- **Separate issuers with hard isolation:** use separate tenants. This is the usual pattern for different environments, regions or brands.

```mermaid
flowchart LR
    subgraph REQ["The domain used for the request decides the issuer"]
        D0["Canonical domain - tenant.auth0.com"]
        D1["Custom domain 1 - login.example.com"]
        D2["Custom domain 2 - login.example.org"]
    end
    subgraph TENANT["One Auth0 tenant"]
        APP["Applications and user store - shared across all the tenant's domains"]
        API["APIs - audience, scopes, permissions, token settings"]
        ACT["Post Login Actions - custom claims, scopes, access rules"]
    end
    D0 -->|"iss = https://tenant.auth0.com/"| TENANT
    D1 -->|"iss = https://login.example.com/"| TENANT
    D2 -->|"iss = https://login.example.org/"| TENANT
    APP --- API
    API --- ACT

    classDef dom fill:#e1d5e7,stroke:#9673a6,color:#000
    classDef ten fill:#dae8fc,stroke:#6c8ebf,color:#000
    class D0,D1,D2 dom
    class APP,API,ACT ten
```

<!-- Optional raster version of the diagram:
![Auth0 tenant and issuer model](images/auth0-tenant-issuers.png)
-->

### Compared with Okta and Keycloak

| | Keycloak | Okta | Auth0 |
|---|---|---|---|
| Tenant | Realm | Org | Tenant |
| Issuers per tenant | One per realm | Org authorization server plus any number of custom authorization servers | One per domain (several with Multiple Custom Domains) |
| Per-API differences | Client scopes, audience mappers | Per authorization server (scopes, claims, access policies) | Per API (audience, scopes, permissions, token settings) |

---

## 3. Custom claims and tokens

Custom claims are added in code in a Post Login Action:

- ID token: `api.idToken.setCustomClaim(key, value)`
- Access token: `api.accessToken.setCustomClaim(key, value)`
- Scopes: `api.accessToken.addScope(scope)` and `api.accessToken.removeScope(scope)`

Points to remember:

- Auth0 recommends **namespaced claims** in URI form (for example `https://example.com/roles`) to avoid collisions. Non-namespaced claims that collide with reserved names can be silently dropped from the token. If a claim is missing, check the namespace settings in the tenant's advanced settings.
- Add conditions so claims are not injected into every token. The Action can inspect the application, the audience, and the user's roles.
- Roles and permissions come from `event.authorization`, so an Action can add them to tokens.

Compared with Keycloak (protocol mappers and client scopes) and Okta (claims on each authorization server, with expressions and optionally a token inline hook), Auth0 puts this logic in one code pipeline for the whole tenant.

---

## 4. Customizing the authentication flow

Auth0 has **no policy engine** like Okta's. Two levers exist:

1. **Tenant, connection and application settings:** which connections each app uses, the tenant MFA policy (including Adaptive MFA), passwordless, Universal Login branding, Organizations, and attack protection.
2. **Actions:** secure, tenant-specific, versioned functions written in Node.js that run at defined points in the Auth0 platform. They are the main mechanism for per-app and per-user logic.

### Triggers

Multiple Actions can be placed in a trigger and run in sequence. Triggers can be synchronous (blocking) or asynchronous, as indicated in the docs.

| Group | Trigger | When it runs |
|---|---|---|
| Signup and login | `pre-user-registration` | Before a user is created (database and passwordless, not social) |
| Signup and login | `post-user-registration` | Asynchronously after a user is created (not social) |
| Signup and login | `post-login` | After a user is authenticated, before a token is issued |
| MFA notifications | `send-phone-message` | When a custom provider sends enrollment and challenge messages |
| Password reset | `password-reset-post-challenge` | After the first challenge, before the password is reset |
| Password reset | `post-change-password` | After a password is changed (not social) |
| Machine to machine | `credentials-exchange` | Before an access token is returned |
| Custom Token Exchange | `custom-token-exchange` | First step of the transaction, before post-login |

### What a Post Login Action can do

The `post-login` trigger runs when a user successfully authenticates, including after signup and during a refresh token exchange. Actions in this flow are blocking: they prevent the rest of the pipeline from running until they finish.

- **Deny access:** `api.access.deny(reason)` marks the login denied and stops the flow. No further Actions run.
- **Require MFA conditionally:** `api.multifactor.enable(provider, options)`. The actual challenge is deferred to the end of the login flow. An Action can also skip MFA, for example when the user authenticated with a passkey.
- **Redirect to an external site and resume:** the Actions pipeline is suspended during the redirect and resumes where it left off. Earlier Actions are not run again.
- **Enrich tokens and profile:** custom claims, scopes, and `user_metadata` / `app_metadata` (written in one operation after all Post Login Actions finish, subject to the Write Users rate limit).
- **Render Forms:** see section 6.

### Tenant-level security controls

Attack protection features are enabled in the Dashboard: Bot Detection, Suspicious IP Throttling, Brute-Force Protection and Breached Password Detection. Without response settings they run in monitoring mode and only record events in the tenant log. Other controls include a Tenant Access Control List (block or allow by IP, ASN, device fingerprint or geography) and Adaptive MFA, which triggers step-up MFA when a login looks risky.

### Okta contrast

| | Okta | Auth0 |
|---|---|---|
| Decision logic | Declarative rules inside policies | Imperative JavaScript in Actions |
| Per-app requirements | App sign-in policy assigned per app | Action conditions on the application, plus app and connection settings |
| Strength | Easier to audit, less to maintain | Arbitrary logic and external calls |
| Cost | Limited to what rule conditions and hooks express | You own testing, errors and latency, because Post Login Actions block the login |

---

## 5. Login flow diagram

A simplified model of a database-connection login with Universal Login. This is the Auth0 counterpart of the Okta policy flow diagram. Exact ordering can vary by configuration.

```mermaid
flowchart TD
    A1(["User opens an app. App redirects to Auth0 authorize endpoint on the tenant or a custom domain - OIDC authorization code flow with PKCE"])
    A2["Tenant-level attack protection - Tenant ACL, bot detection, suspicious IP throttling, brute-force protection, breached password detection"]
    A3{"Existing Auth0 session - SSO?"}
    A4["Universal Login - hosted by Auth0, customizable with branding or ACUL. User picks a connection and enters credentials"]
    A5{"Connection type enabled for this app?"}
    A6["Database or passwordless - Auth0 user store, or custom database scripts that call your own database, with optional lazy migration"]
    EXT["Social or enterprise - SAML, OIDC, AD. Redirect to the external IdP, then return to Auth0"]
    SIGNUP["New user sign-up, database or passwordless only - pre-user-registration Action, blocking and able to deny, then user created, then post-user-registration, asynchronous"]
    PWRESET["Forgot password - password-reset-post-challenge and post-change-password Actions"]
    A8["Post Login Actions - blocking, run in order, after authentication and before tokens are issued. Deny access, require or skip MFA, redirect to an external site and resume, add scopes, set custom claims, update user metadata"]
    DENY["api.access.deny - login stops, no further Actions run"]
    A9{"MFA required? Tenant MFA policy, Adaptive MFA risk, or an Action"}
    MFA["MFA challenge or enrollment - deferred to the end of the Actions flow"]
    A11["Tokens issued - ID token and access token for the requested API audience. Scopes and permissions from the API and RBAC, custom claims from Actions. The iss claim is the domain used for the request"]
    A12(["Redirect back to the app with an authorization code. App exchanges it at the token endpoint, with PKCE, for the tokens"])
    REFRESH["Refresh token exchange also runs Post Login Actions"]
    M2M["Machine to machine - the client credentials grant runs the credentials-exchange Action before the access token is returned"]
    CTE["Custom Token Exchange - the custom-token-exchange trigger runs first, before post-login"]

    A1 --> A2
    A2 --> A3
    A3 -->|no| A4
    A3 -->|"yes - SSO, Post Login still runs"| A8
    A4 --> A5
    A4 -.->|"new user"| SIGNUP
    A4 -.->|"forgot password"| PWRESET
    A5 -->|"database or passwordless"| A6
    A5 -->|"social or enterprise"| EXT
    A6 --> A8
    EXT --> A8
    A8 -.->|"deny"| DENY
    A8 --> A9
    A9 <-->|"yes - challenge or enroll"| MFA
    A9 -->|"no, or already satisfied"| A11
    A11 --> A12
    A11 -.- REFRESH
    A12 ~~~ M2M
    M2M ~~~ CTE

    classDef protect fill:#ffe6cc,stroke:#d79b00,color:#000
    classDef ul fill:#dae8fc,stroke:#6c8ebf,color:#000
    classDef act fill:#e1d5e7,stroke:#9673a6,color:#000
    classDef post fill:#d5e8d4,stroke:#82b366,color:#000
    classDef deny fill:#f8cecc,stroke:#b85450,color:#000
    classDef tok fill:#fff2cc,stroke:#d6b656,color:#000
    class A2,MFA protect
    class A4 ul
    class SIGNUP,PWRESET act
    class A8 post
    class DENY deny
    class A11 tok
```


![Auth0 login flow](images/auth0-login-flow.png)



---

## 6. Auth0 Forms

Auth0 Forms lets you build custom screens in a visual editor and show them at specific points in the login journey, with no custom front-end code. The main documented use case is progressive profiling: asking for missing information such as company name or job title and storing it in `user_metadata`.

How it fits together:

1. Build the form in the Auth0 Dashboard under Actions, then Forms. A form has a Start node, a Step node with the fields, and an Ending Screen node.
2. Add logic in the form's flow, for example an Update user action that writes the submitted values to `user_metadata`.
3. Render it from a Post Login Action. Paste the form's render code into the Action and add the Action to the Login flow. The Action holds the condition, for example "show only if the user has logged in at least 3 times and has no company name".

| Auth0 | Keycloak equivalent | Okta equivalent |
|---|---|---|
| Post Login Action | A step in the authentication flow, or a custom Authenticator SPI | App sign-in policy rule, plus hooks |
| Forms (custom screen) | A Required Action with a FreeMarker template in your theme | Limited. Profile enrollment policy for sign-up, or embedded login |
| Condition to render only when attributes are missing | Conditional authenticators, or a Required Action's trigger evaluation | Rule conditions |
| `user_metadata` | User attributes (User Profile feature) | Universal Directory profile attributes |

---

## 7. Developer-friendly customization

Beyond Actions and Node.js scripts, Auth0 offers:

- **Advanced Customizations for Universal Login (ACUL):** replace the hosted login UI with your own React or Vanilla JS app while Auth0 still drives the authentication state machine. Documented benefits include integrating analytics and A/B testing platforms, multi-branding, and adding complex logic to authentication flows. The ACUL SDKs connect your code to Universal Login. In the docs the prerequisites include a development tenant with Universal Login and a custom domain. In May 2025 Auth0 announced client-rendered screens for MFA with WebAuthn, biometric flows, reset password and logout states. ACUL is configured through the Dashboard, the Management API, the Auth0 CLI (`auth0 acul`), the Terraform resource `auth0_prompt_screen_renderer`, or the Deploy CLI.
- **Auth0 CLI:** manages apps, APIs, users, roles, organizations, actions, logs, custom domains and Universal Login, and can call the Management API directly. It has interactive log browsing for debugging.
- **`auth0 terraform generate`:** scaffolds Terraform from an existing tenant. Auth0 states that every resource supported by the Terraform provider can now be generated this way.
- **Deploy CLI and Terraform provider:** promote configuration between tenants.
- **SDKs:** SPA SDK, React, Next.js, Auth0.js, `express-openid-connect`, Spring Security, and Management SDKs for Node.js, Python and Go.
- **Custom database connections:** template-based JavaScript scripts that run on Auth0's server during every authentication and connect to your existing database. You can gradually migrate legacy credentials to Auth0 as users authenticate, with no password reset required.
- **Log streams:** stream tenant log events to external analysis services. Event Streams was announced as Early Access in May 2025, so check its current status.
- **AI-assistant resources:** Auth0 publishes an MCP endpoint and skills for coding assistants, including one for generating ACUL screens and one for Auth0 CLI commands. These were not tested for these notes.

---

## 8. Comparison: Keycloak, Okta and Auth0

### Architecture and tenancy

| | Keycloak | Okta | Auth0 |
|---|---|---|---|
| Delivery | Self-managed Quarkus (Java) application you cluster and operate | Managed SaaS, cell-based | Managed SaaS |
| Tenant unit | Realm | Org | Tenant |
| Token issuers | One per realm | Org authorization server plus custom authorization servers | One per domain, several with Multiple Custom Domains |
| Default audience | Client-based, audience mappers | Per authorization server | Per API (audience) |

### Authentication flow customization

| | Keycloak | Okta | Auth0 |
|---|---|---|---|
| Model | Procedural flows of executions (REQUIRED, ALTERNATIVE, CONDITIONAL) | Declarative policies with ordered rules (global session policy, app sign-in policy and others) | Settings plus Actions (Node.js) at triggers |
| Different flow per app | Per-client flow override | App sign-in policy assigned per app | Action conditions on the application |
| Different MFA per app | Conditional sub-flows | Rule conditions and required authenticators | `api.multifactor.enable` in Post Login, or tenant MFA policy |
| Block a login | Custom authenticator or conditional deny | Deny rule action | `api.access.deny` |
| Extra screen mid-login | Required action with a template | Limited, through hooks or embedded login | Redirect Action or Forms |
| Custom code runtime | Java SPIs inside your Keycloak process | Hooks call your own endpoint, plus Workflows | Node.js Actions in Auth0's runtime |

### Tokens, UI and users

| | Keycloak | Okta | Auth0 |
|---|---|---|---|
| Custom claims | Protocol mappers, client scopes | Claims on authorization servers, token inline hook | Post Login Actions (namespaced claims recommended) |
| Login UI | Themes (FreeMarker). Community Keycloakify for React | Branding, Sign-In Widget, embedded Interaction Code | Universal Login branding, ACUL (React or Vanilla JS) |
| Existing users | User Storage SPI, LDAP federation | AD and LDAP agents, imports, password import hook | Custom database scripts, lazy migration |
| Brute force and bot protection | Realm brute-force detection | Risk and network conditions in rules | Attack protection suite, Tenant ACL, Adaptive MFA |

### Automation

| | Keycloak | Okta | Auth0 |
|---|---|---|---|
| Admin API | Admin REST API | Management API | Management API |
| Machine identity for automation | Service-account client with realm-management roles | API service app (client credentials, `private_key_jwt`) with scopes plus an admin role | Machine-to-machine application with Management API scopes |
| Config as code | `keycloak-config-cli`, Terraform provider | Terraform provider | Deploy CLI, Terraform provider, Auth0 CLI |

---

## 9. Trade-offs

- **Keycloak:** maximum control and no per-user licensing, in exchange for running, scaling, patching and upgrading everything yourself. Extension is deep (Java SPIs) but tightly coupled to Keycloak versions.
- **Okta:** declarative policies are easier to audit and operate. Flexibility is bounded by rule conditions and hooks.
- **Auth0:** flexible, code-first customization and a strong developer toolchain. Post Login Actions block the login, so latency, error handling and testing become your responsibility, and heavy customization deepens vendor lock-in.

Choose by requirements: operational capacity, how much custom logic your flows need, who administers the platform (developers or an IAM team), and your user model (workforce or customers).

---

## 10. References

Tenancy, issuers and claims:

- Multiple Custom Domains, SDK configuration: https://auth0.com/docs/customize/custom-domains/multiple-custom-domains/sdk-configuration
- Issuer mismatch in ID token (community): https://community.auth0.com/t/issuer-mismatch-in-id-token/91777
- Scopes and custom claims use cases: https://auth0.com/docs/scopes/sample-use-cases-scopes-and-claims

Actions and flow customization:

- Actions overview: https://auth0.com/docs/customize/actions/actions-overview
- Explore triggers: https://auth0.com/docs/customize/actions/explore-triggers
- Login flow: https://auth0.com/docs/customize/actions/flows-and-triggers/login-flow
- Post Login trigger: https://auth0.com/docs/customize/actions/explore-triggers/post-login
- Post Login API object: https://auth0.com/docs/customize/actions/triggers/post-login/api-object
- Forms, progressive profile: https://auth0.com/docs/customize/forms/configure-progressive-profile-form

Security:

- Attack protection: https://auth0.com/docs/secure/attack-protection
- Login security overview: https://auth0.com/login-security

Developer tooling:

- Advanced Customizations for Universal Login: https://auth0.com/docs/customize/login-pages/advanced-customizations
- Auth0 CLI enhancements: https://auth0.com/blog/auth0-cli-powerful-enhancements-developer-workflow
- May 2025 product update (ACUL screens, Event Streams): https://auth0.com/blog/may-2025-in-auth0-async-auth-real-time-streams-and-custom-everything/
- Dashboard overview (custom database, streams): https://auth0.com/docs/dashboard
- Auth0 MCP and skills: https://auth0.com/docs/mcp
