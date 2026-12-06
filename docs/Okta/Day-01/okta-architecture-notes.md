# Okta Architecture and Authentication Policies: Notes for Keycloak Architects

*Compiled 5 December 2026. Based on Okta's public documentation. Vendor documentation changes often, so verify details against the linked sources before relying on them.*

## Contents

1. [Scope and confidence](#1-scope-and-confidence)
2. [Platform architecture](#2-platform-architecture)
3. [Policies and authentication](#3-policies-and-authentication)
4. [Login request flow through policies](#4-login-request-flow-through-policies)
5. [Classic Engine vs Identity Engine](#5-classic-engine-vs-identity-engine)
6. [Redirect vs embedded login](#6-redirect-vs-embedded-login-and-the-interaction-code-flow)
7. [Related: Auth0 Forms](#7-related-auth0-forms)
8. [Customizing Okta and configuration as code](#8-customizing-okta-and-configuration-as-code)
9. [References](#9-references)

---

## 1. Scope and confidence

Okta is a proprietary SaaS platform, so its internal design is not fully documented. These notes separate what Okta states publicly from what is inferred or unknown.

| Topic | Status |
|---|---|
| Cell-based, multi-tenant design with separate tiers | Stated publicly (scaling whitepaper) |
| Per-tenant encryption keys at rest | Stated publicly |
| Implementation language (Java or other) | Not confirmed in official sources I found |
| How tenant rows are partitioned in the database | Not publicly documented |
| In-memory data structures | Not publicly documented |
| Policy types, evaluation order, redirect and embedded models | Documented |
---

## 2. Platform architecture

### Key points

- **Cells.** Okta describes a cell as a self-contained instance of the entire Okta service. Faults are contained within a cell, with high availability across multiple zones. Many orgs (tenants) live in a cell.
- **Tiers, not one process.** Okta describes separate tiers: load balancers, web application servers, job servers, cache servers and database servers. This is unlike Keycloak, which is a single Quarkus (Java) application that you cluster yourself, with nodes sharing a database and Infinispan caches.
- **Tenant isolation.** Okta describes a multi-tenant design that maximizes isolation, with tenant keys protecting data at rest. Whether tenants share schemas is not public.
- **Org (tenant).** The unit you configure. It contains users, apps, policies, and one or more authorization servers.
- **Universal Directory.** Okta's user, group and device profile layer: custom schema, attribute mapping, profile mastering from sources such as AD, LDAP or HR systems. It is a logical layer, not the name of the physical database. The closest Keycloak equivalent is the local user store, User Profile, and user federation taken together.
- **Authorization servers.** Every org has an Org Authorization Server (issuer `https://your-org.okta.com`) used for Okta's own APIs. Admins can add custom authorization servers (issuer `https://your-org.okta.com/oauth2/AS_ID`) with their own scopes, claims and access policies, for protecting your APIs. Availability depends on your plan.

### Keycloak comparison

| Concept | Keycloak | Okta |
|---|---|---|
| Tenant | Realm | Org |
| Token issuer | One per realm | Org authorization server plus any number of custom authorization servers in one org |
| User store | Local DB, plus LDAP federation | Universal Directory, plus AD/LDAP agents and imports |
| Deployment | Single app you cluster and operate | Managed SaaS, cell-based |

### Diagram

```mermaid
flowchart TD
    subgraph CLIENTS["Clients"]
        C1["Browser / SPA"]
        C2["Native / mobile app"]
        C3["Backend service - client credentials"]
        C4["Okta Verify / MFA factor"]
        C5["Admin Console / Management API"]
    end

    EDGE["DNS / CDN / load balancers - requests routed by org URL to the cell that hosts the org"]
    C1 & C2 & C3 & C4 & C5 --> EDGE

    subgraph CELL["Okta Cell - self-contained instance of the whole Okta service, multi-AZ, hosts many orgs"]
        subgraph APP["Web / application server tier"]
            A1["OAuth 2.0 / OIDC / SAML endpoints"]
            A2["Authentication, MFA and sessions"]
            A3["Policy engine - sign-on, MFA, app access"]
            A4["Management API and Admin Console"]
            A5["Inline / event hooks - call out to your code"]
        end
        subgraph JOB["Job server tier - asynchronous work"]
            J1["Provisioning / SCIM to apps"]
            J2["Directory imports - AD, LDAP, HR"]
            J3["Event processing and workflows"]
            J4["CPU-heavy work, e.g. password hashing"]
        end
        subgraph DB["Database tier - proprietary storage"]
            D1["Org A data - encrypted with Org A tenant keys"]
            D2["Org B data - encrypted with Org B tenant keys"]
            D3["Tenant row partitioning is not publicly documented"]
        end
        CACHE["Cache servers - absorb read load, e.g. from chatty apps, to protect the database"]
        APP <-->|reads / writes| DB
        JOB <-->|reads / writes| DB
        APP --- CACHE
        JOB --- CACHE
    end

    EDGE --> CELL

    subgraph ORG["Inside one org - logical objects you configure"]
        O1["Universal Directory - user, group and device profiles, custom schema, attribute mapping"]
        O2["Org Authorization Server - issuer https://your-org.okta.com, for Okta's own APIs"]
        O3["Custom Authorization Servers - issuer https://your-org.okta.com/oauth2/AS_ID, own scopes, claims, access policies"]
        O4["Applications - OIDC, SAML, SWA - and assignments"]
        O5["Authenticators and policies - sign-on, MFA, password"]
        O6["Identity providers - social, SAML, OIDC - for inbound federation"]
        O7["Groups, group rules and admin roles"]
        O8["Hooks, workflows and integrations - Okta Integration Network"]
    end
    CELL -.->|hosts many orgs, one org's objects shown| ORG

    X1["On-prem agents - AD, LDAP, RADIUS - connect outbound over HTTPS"] --> ORG
    X2["HR systems and downstream apps - SCIM / APIs"] <--> ORG
    X3["Other cells - e.g. US, EU, APAC, regulated - separate self-contained instances"]

    classDef client fill:#fff2cc,stroke:#d6b656,color:#000
    classDef app fill:#dae8fc,stroke:#6c8ebf,color:#000
    classDef job fill:#d5e8d4,stroke:#82b366,color:#000
    classDef db fill:#f8cecc,stroke:#b85450,color:#000
    classDef cache fill:#ffe6cc,stroke:#d79b00,color:#000
    classDef edge fill:#e1d5e7,stroke:#9673a6,color:#000
    class C1,C2,C3,C4,C5,X1,X2 client
    class A1,A2,A3,A4,A5 app
    class J1,J2,J3,J4 job
    class D1,D2,D3 db
    class CACHE cache
    class EDGE edge
```

![Okta conceptual architecture](images/okta-architecture.png)

---

## 3. Policies and authentication

### What a policy is

A policy is a container of settings that applies to a set of resources (users, apps). It holds ordered **rules**. Each rule has conditions, such as network zone, group, device or risk, and an action, such as requiring a factor. Policies of the relevant type are evaluated by priority, then the rules inside the matching policy by priority. A default rule comes last. Put restrictive rules near the top.

### Policy types in Identity Engine

| Policy | Purpose |
|---|---|
| Global session policy | How the user starts an Okta session (identification, factors, session length and idle timeout) |
| App sign-in (authentication) policy | Authentication requirements for a specific app. Shareable across apps. |
| Okta account management policy | Authentication needed to enroll authenticators, recover passwords and unlock accounts |
| Authenticator enrollment policy | Which authenticators users must or may enroll |
| Password policy | Length, complexity and expiry (Okta-sourced and AD-sourced users) |
| Profile enrollment policy | Self-registration and the attributes collected |
| IdP discovery (routing) policy | Which identity provider a user is sent to |
| Device assurance, entity risk, session protection | Device and risk-based controls |
| Authorization server access policy | Which tokens, scopes and claims an authorization server issues. Separate from the sign-in policies above. |

### Key concept: assurance

In Identity Engine, both the global session policy and the app sign-in policy must be satisfied before a user reaches an app. Assurance is the level of confidence that the person signing in is the account owner, based on the authenticators used and their characteristics. A valid session does not skip app-level checks.

### Procedural flows vs declarative policies

Keycloak authentication is procedural. You build a flow of executions (REQUIRED, ALTERNATIVE, CONDITIONAL) and can insert a custom Authenticator SPI. Okta is declarative: you define rules and Okta determines the steps. You gain simplicity and lose the ability to insert arbitrary code in the middle of login. Okta's extension points are hooks (inline and event) and Workflows.

### Keycloak to Okta mapping

| Keycloak | Okta equivalent |
|---|---|
| Realm browser flow | Global session policy plus app sign-in policy |
| Per-client flow override | App sign-in policy assigned per app |
| Conditional sub-flows (role, attribute, level of authentication) | Rule conditions: group, network zone, device, risk, user attributes |
| Required actions (update password, configure OTP) | Authenticator enrollment policy and account management policy |
| Realm password policy | Password policy |
| Registration flow | Profile enrollment policy |
| Identity provider redirector | IdP discovery policy |
| Custom Authenticator SPI | No direct equivalent. Use hooks and Workflows. |

### Example

Require a hardware key for an admin app only from outside the corporate network: add a rule to that app's sign-in policy with the admin group and "not in the corporate network zone" as conditions, and require a strong possession-based authenticator as the action. The global session policy still sets the baseline for the session.

---

## 4. Login request flow through policies

A simplified model of how a login passes through the policies. Exact ordering and step-up behavior can vary with configuration. Confirm in your org's System Log and the Okta documentation.

```mermaid
flowchart TD
    N1(["User opens an app. App redirects to Okta - OIDC authorize request or SAML SSO"])
    N2{"Existing Okta session?"}
    N3["User enters identifier - username or email"]
    ACCT["Forgot password or locked account: Okta account management policy"]
    SIGNUP["New user sign-up: profile enrollment policy"]
    N4["Step 1 - IdP discovery policy: routing rules by priority"]
    N5{"Route to Okta or an external IdP?"}
    EXT["Redirect to external IdP - SAML, OIDC or social. On return, Okta creates a session"]
    N6["Step 2 - Global session policy: factors needed to start the session, session lifetime, idle timeout"]
    N6B["User completes the required factors"]
    N7["Step 3 - App sign-in policy: required assurance and re-authentication frequency, by group, network zone, device, risk"]
    DENY["Rule action can be deny: access refused"]
    N8{"Assurance already satisfied by the session and authenticators used?"}
    N9["Step-up: prompt for the required authenticator"]
    N10["Not enrolled yet? Authenticator enrollment policy drives enrollment, user first verifies with 2FA where available"]
    N12["Access to the app allowed. Okta session created or updated"]
    N13["Step 4 - Authorization server access policy: rule by client, user or group, grant type and scopes decides tokens and claims - OIDC and API access"]
    HOOK["Optional: token inline hook can modify claims before issuance"]
    N14(["Redirect back to the app with an authorization code - OIDC - or a SAML assertion"])

    N1 --> N2
    N2 -->|no| N3
    N2 -->|"yes - app policy is still evaluated"| N7
    N3 --> N4
    N3 -.->|"forgot password or locked"| ACCT
    N3 -.->|"new user"| SIGNUP
    N4 --> N5
    N5 -->|Okta| N6
    N5 -->|"external IdP"| EXT
    EXT --> N7
    N6 --> N6B
    N6B --> N7
    N7 -.->|"rule action = deny"| DENY
    N7 --> N8
    N8 <-->|"no: step-up, then re-check"| N9
    N9 <-->|"not enrolled"| N10
    N8 -->|yes| N12
    N12 -->|"OIDC app"| N13
    N12 -->|"SAML app"| N14
    N13 --> N14
    N13 -.- HOOK

    classDef idp fill:#e1d5e7,stroke:#9673a6,color:#000
    classDef gsp fill:#d5e8d4,stroke:#82b366,color:#000
    classDef asp fill:#dae8fc,stroke:#6c8ebf,color:#000
    classDef enr fill:#ffe6cc,stroke:#d79b00,color:#000
    classDef asx fill:#fff2cc,stroke:#d6b656,color:#000
    classDef deny fill:#f8cecc,stroke:#b85450,color:#000
    class N4 idp
    class N6 gsp
    class N7 asp
    class ACCT,SIGNUP,N10 enr
    class N13 asx
    class DENY deny
```

![Okta login policy flow](images/okta-login-policy-flow.png)

Notes:

- Password policy is not a step in this flow. It governs password rules rather than the login sequence.
- Rules are evaluated by priority inside each policy. Okta documents a maximum of 100 rules per app sign-in policy.

---

## 5. Classic Engine vs Identity Engine

**What a new org gets:** Identity Engine. New Okta orgs have been Identity Engine orgs since 1 March 2022. Classic Engine mostly appears in older, not-yet-upgraded orgs and in older tutorials, so learn Identity Engine first.

| Area | Classic Engine | Identity Engine |
|---|---|---|
| Authentication model | Older, more fixed pipeline | Policy-driven pipeline that adapts to risk and context |
| Sign-in policies | Okta sign-on policy, app sign-on policies, MFA enrollment policy | Global session policy (successor of the Okta sign-on policy), shareable app sign-in policies, authenticator enrollment policy |
| Authenticators | Traditional factors | Adds passwordless options such as Okta FastPass and Email Magic Link, plus passkeys and WebAuthn in the same policy model |
| Embedded login | Authentication API | Interaction Code flow and Direct Authentication |
| SDKs | Older SDKs | Passwordless and app-specific sign-on policies need SDKs that support the Interaction Code flow |

**Upgrade notes:**

- Existing Classic orgs can be upgraded. Apps that use standard SAML or OIDC redirects to the default Okta domain need no development changes.
- Apps that call the Authentication, Factors or Sessions APIs, and orgs with custom sign-in pages or embedded widgets, need review. Some Classic API behaviors change or are unsupported.
- Okta lists areas that work differently after upgrade, including self-service registration, registration hooks, password reset and account recovery, email templates and the Sign-In Widget.

**How to tell which engine an org uses (unverified):** in the Admin Console under Security, Identity Engine shows pages such as Global Session Policy and Authentication Policies, while Classic shows the older Okta sign-on policy pages. Confirm in your own org.

---

## 6. Redirect vs embedded login and the Interaction Code flow

### Redirect (Okta-hosted)

The app sends the user's browser to a login page hosted by Okta. The user authenticates on Okta's domain, then returns to the app with an authorization code that the app exchanges for tokens (OAuth 2.0 / OIDC, or SAML). Okta recommends this model and describes it as the easiest and most secure. It also supports SSO, since Okta can create a session that other integrated apps reuse. This is the same pattern as the default Keycloak login with themes.

### Embedded (self-hosted)

The login UI lives inside the app, which keeps authentication control without redirecting to Okta. Reasons to choose it include a seamless look and native mobile experiences. The cost is that the app takes on credential handling, UI states and error cases.

### Interaction Code flow

The mechanism Identity Engine provides for embedded login. The app starts sign-in, and Okta tells it step by step what to do next based on policy: identify, select authenticator, challenge, enroll. At the end the app receives a short-lived interaction code and exchanges it for tokens. Okta drives authentication state and policy-based remediation, and the app mostly renders the steps. Building a fully custom UI means handling every state. Missing one leaves users stuck mid-flow. Embedding the Okta Sign-In Widget gives the same no-redirect experience with the flow already implemented.

### Direct Authentication

An alternative for native apps that need full UI control. It uses OAuth 2.0 / OIDC grant types directly, without the Interaction Code state machine. It does not support every authenticator type and does not create a session for SSO.

### Options at a glance

| Option | Who owns the login UI | Effort and risk |
|---|---|---|
| Redirect (Okta-hosted widget) | Okta | Lowest. Recommended by Okta. |
| Embedded Sign-In Widget | Your app hosts Okta's widget | Moderate. More customization, more upkeep. |
| Embedded SDK (Interaction Code) | Your app builds the screens | High. Must handle every state. |
| Direct Authentication | Your app | Limited authenticator support, no SSO session. |

### Architect guidance

- Prefer redirect wherever possible. If you must embed, Okta recommends the interaction code grant type.
- For SPAs, use the redirect flow (authorization code with PKCE). For mobile apps, the usual best practice is the system browser rather than an embedded web view. The Okta-hosted page can be branded.
- A super admin can allow or deny the interaction code grant type org-wide. Disabling it blocks new apps from using it and breaks sign-in for apps that already do.
- Keycloak comparison: redirect is the default Keycloak login. Direct Authentication resembles the discouraged Resource Owner Password (direct grant) approach. Keycloak has no close equivalent to the Interaction Code state machine.

---

## 7. Related: Auth0 Forms

Auth0 is part of Okta but has a different extension model.

**What it is:** a visual editor for custom screens, shown at specific points in the login journey, with no custom front-end code. The main documented use case is progressive profiling: asking for missing information such as company name or job title and storing it in `user_metadata`.

**How it fits together:**

1. Build the form in the Auth0 Dashboard under Actions, then Forms. A form has a Start node, a Step node with the fields, and an Ending Screen node.
2. Add logic in the form's flow, for example an Update user action that writes the submitted values to `user_metadata`.
3. Render it from a Post Login Action. Paste the form's render code into the Action and add the Action to the Login flow. The Action holds the condition, for example "show only if the user has logged in at least 3 times and has no company name".

| Auth0 | Keycloak equivalent |
|---|---|
| Post Login Action | A step in the authentication flow, or a custom Authenticator SPI |
| Forms (custom screen) | A Required Action with a FreeMarker template in your theme |
| Condition to render only when attributes are missing | Conditional authenticators, or a Required Action's trigger evaluation |
| `user_metadata` | User attributes, with the User Profile feature |
| Visual form editor | No direct equivalent |

---

## 8. Customizing Okta and configuration as code

### Ways to customize Okta

| Area | What you can do |
|---|---|
| Admin Console configuration | Policies, authenticators, apps, groups and rules, directory schema and attribute mappings. The no-code baseline. |
| Branding | Customize the Okta-hosted sign-in page and its flows (registration, MFA, account recovery, consent, enrollment) from the Admin Console, with custom domains. A Brands API and SDKs allow programmatic management. Multibrand lets different apps use different brands. |
| Hooks | Event Hooks send Okta events to your systems as they occur, like a webhook. Inline Hooks modify in-flight Okta processes with custom logic (for example registration, token and SAML hooks). |
| Automations and Workflows | Rule-based Automations respond to user lifecycle changes. Delegated flows run Okta Workflows from the Admin Console. |
| Custom authorization servers | Your own scopes, claims and access policies for APIs (see section 2). |
| Embedded login | Self-hosted widget or Interaction Code SDKs instead of the redirect model (see section 6). |
| Management API, SDKs, Terraform | Automate and version-control the configuration itself. |

### Does the Management API cover everything in the Admin Console?

No. Coverage is broad but not complete. Documented examples:

- The API has no endpoints to customize the generic, system-generated SMS messages (such as MFA codes). That remains Admin Console only.
- Themes cannot be created or deleted through the API. Each brand gets one theme that can only be read and updated.
- Custom error page HTML cannot be modified when multibrand customization is enabled.
- For Terraform specifically, some objects have no corresponding OAuth scope (for example, there is no scope for managing scopes), and not every resource in the Okta provider supports OAuth 2.0.

Check the API reference and the Terraform provider documentation for each feature you plan to automate, and keep a list of what remains manual.

### Benefits of the API and configuration as code

- **Repeatability:** apply the same configuration to test, preview and production orgs. Okta documents synchronizing brand customizations from a test org to production with tools such as Terraform, PowerShell or direct API calls.
- **Change control:** configuration in Git gives reviews, history and rollback instead of undocumented console clicks.
- **Scale and integration:** bulk operations, self-service portals, onboarding automation, integrations with your own systems.
- **Consistency:** less drift between environments.

### Terraform provider authentication

The Okta Terraform provider calls the Management API. It can authenticate with an API token (SSWS) or with OAuth 2.0. Okta's guides use OAuth 2.0 with a service app:

1. **Create an API service app.** It uses the OAuth 2.0 Client Credentials flow with a public/private key pair as the credentials. No client secret is used: `private_key_jwt` is the only supported client authentication method for service apps that want tokens with Okta scopes. The Terraform provider needs the private key in PKCS#1 format (the file begins with `-----BEGIN RSA PRIVATE KEY-----`).
2. **Grant Okta API scopes** matching the resources Terraform manages, for example `okta.groups.manage` and `okta.groups.read` for groups. Granting new scopes requires Super Administrator permission.
3. **Assign an admin role to the service app.** Scopes alone are not enough. Admin roles constrain the app's permissions and resources for least privilege. Okta's Terraform guide suggests the Organization Administrator role (or Superuser Admin), and you can also use a standard role or a custom admin role with permissions on specific resource sets.
4. **Configure the provider with the same scopes:**

```hcl
provider "okta" {
  org_name    = "your-org"
  base_url    = "okta.com"
  client_id   = "0oa..."
  private_key = var.private_key
  scopes      = ["okta.groups.manage", "okta.groups.read"]
}

variable "private_key" {
  type        = string
  description = "PKCS#1 private key. Supply from a secrets manager, never commit it."
  sensitive   = true
}
```

Terraform requests only the scopes listed in the provider block. Whenever you manage a new resource type, grant the new scopes in Okta and add them to the provider configuration.

```mermaid
sequenceDiagram
    autonumber
    participant TF as Terraform provider
    participant AS as Okta org authorization server
    participant API as Okta Management API

    TF->>TF: Sign a JWT with the RSA private key
    TF->>AS: Token request - client credentials grant, client assertion JWT, requested scopes
    AS->>AS: Verify the JWT against the public key registered on the service app
    AS->>AS: Check the requested scopes were granted to the service app
    AS-->>TF: Scoped access token
    TF->>API: Management API call with the access token
    API->>API: Does the token scope allow this endpoint
    API->>API: Does the admin role of the service app allow this resource
    API-->>TF: Response, or an error if either check fails
```

<!-- Optional raster version of the diagram:
![Terraform to Okta authentication](images/okta-terraform-auth.png)
-->

### Least-privilege recommendations

- Prefer a custom admin role with a resource set over Organization Administrator when Terraform manages only part of the org.
- Avoid the "Public client app admins" org setting. It automatically assigns the super admin role to service apps after scopes are granted. Okta advises disabling it once you assign roles deliberately.
- Use separate service apps and keys per environment and pipeline, and rotate keys.
- Keep the private key in a secrets manager such as HashiCorp Vault.
- Watch rate limits: a new service app defaults to 50% of the org's rate-limit capacity, which matters for large `terraform apply` runs.
- Some resources do not support OAuth. For those you may need an API token, so check the provider documentation per resource.

### Keycloak comparison

| Concern | Keycloak | Okta |
|---|---|---|
| Machine identity for automation | Service-account client (client credentials) | API service app (client credentials with `private_key_jwt`) |
| Permission model | Realm-management client roles | Two layers: OAuth scopes on the token plus an admin role on the app |
| Config as code | `keycloak-config-cli`, Terraform provider, Admin REST API | Terraform provider, Management API and SDKs |

---

## 9. References

Okta platform and architecture:

- Scaling Okta to billions of users (whitepaper): https://www.okta.com/resources/whitepapers/scaling-okta-to-billions-of-users/

Policies:

- Policy concepts: https://developer.okta.com/docs/concepts/policies/
- Okta policies and rules (Identity Engine help): https://help.okta.com/oie/en-us/content/topics/identity-engine/policies/about-policies.htm
- Policy API reference: https://developer.okta.com/docs/api/openapi/okta-management/management/tags/policy

Classic Engine and Identity Engine:

- The value of Identity Engine: https://developer.okta.com/docs/concepts/oie-value/
- Identity Engine upgrade overview: https://developer.okta.com/docs/guides/oie-upgrade-overview/main/
- API changes after the upgrade: https://developer.okta.com/docs/guides/oie-upgrade-api-changes/main/
- Feature changes after upgrade: https://help.okta.com/oie/en-us/content/topics/identity-engine-upgrade/features.htm

Redirect vs embedded login:

- Deployment models, redirect vs embedded: https://developer.okta.com/docs/concepts/redirect-vs-embedded/
- Hosted vs embedded: https://developer.okta.com/docs/concepts/hosted-vs-embedded/
- Identity Engine introduction: https://developer.okta.com/docs/guides/oie-intro
- Configure embedded sign-in support: https://help.okta.com/oie/en-us/Content/Topics/settings/embedded-sign-in-support.htm
- Options for inline authentication without redirection: https://support.okta.com/help/s/article/options-for-okta-inline-authentication-without-redirection-in-okta-identity-engine

Customization, Management API and Terraform:

- Branding and customizations announcement: https://okta.com/blog/2021/12/branding-and-customizations-made-easy
- Brands and multibrand concepts: https://developer.okta.com/docs/concepts/brands/
- Migrate customizations between orgs: https://developer.okta.com/docs/guides/migrate-customizations/-/main/
- Automations and hooks (help center): https://help.okta.com/en-us/content/topics/directory/workflow-overview.htm
- Implement OAuth for Okta with a service app: https://developer.okta.com/docs/guides/implement-oauth-for-okta-serviceapp/main/
- Terraform: enable org access: https://developer.okta.com/docs/guides/terraform-enable-org-access/-/main/
- Terraform: design access and security (OAuth 2.0): https://developer.okta.com/docs/guides/terraform-design-access-security/main/

Auth0:

- Configure a progressive profile form: https://auth0.com/docs/customize/forms/configure-progressive-profile-form
