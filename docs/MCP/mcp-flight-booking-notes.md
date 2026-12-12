# MCP and IAM: An AI Flight-Booking Assistant (Learning Notes)

*Compiled 12 December 2026. Based on the public MCP specification and vendor documentation. MCP and its authorization extensions are evolving quickly, so verify details against the linked sources before relying on them. Related notes: `okta-architecture-notes.md` and `auth0-notes.md`.*

## Contents

1. [Scope and confidence](#1-scope-and-confidence)
2. [MCP in five minutes](#2-mcp-in-five-minutes)
3. [The scenario and its actors](#3-the-scenario-and-its-actors)
4. [Flow 1: tool discovery and search](#4-flow-1-tool-discovery-and-search)
5. [Flow 2: authorization and booking](#5-flow-2-authorization-and-booking-separate-airline-login)
6. [IAM design checklist](#6-iam-design-checklist)
7. [Login patterns: one login or two](#7-login-patterns-one-login-or-two)
8. [Spring Boot MCP server notes](#8-spring-boot-mcp-server-notes)
9. [Flow 3: Enterprise-Managed Authorization (ID-JAG)](#9-flow-3-enterprise-managed-authorization-id-jag)
10. [References](#10-references)

---

## 1. Scope and confidence

The goal is to understand how a chat assistant can search and book a flight through MCP servers, and how identity and authorization work at each step.

**Example request:** "Book the cheapest flight from Bangalore to Mumbai on 12 Dec 2026, departing between 7 pm and 8 pm." Note that 12 Dec 2026 is the date these notes were written, so a real assistant must give the model the current date, time and timezone (IST) and handle same-day booking cut-offs.

| Topic | Status |
|---|---|
| MCP roles, tool discovery (`tools/list`), tool calls (`tools/call`), transports | Documented |
| OAuth-based authorization for HTTP servers (resource metadata, PKCE, `resource` parameter, audience validation, no token passthrough) | Documented in the MCP specification |
| Client ID Metadata Documents | IETF Internet-Draft, not an RFC. Details may change. |
| Enterprise-Managed Authorization (ID-JAG) | Documented as an MCP extension. The ID-JAG spec itself is an IETF draft and implementations track different revisions. |
| Which airlines actually offer MCP servers | Not verified. Many expose REST, NDC or GDS APIs. The design works the same with any provider that does offer MCP. |
| Keycloak and Auth0 support for Enterprise-Managed Authorization | Not verified. Okta is documented as the first supported IdP. |
| Spring Security helpers for MCP discovery endpoints | Not verified. Check what your library versions provide. |
| Spring AI and Spring Boot version compatibility | Check the Spring AI documentation for your versions. |

---

## 2. MCP in five minutes

- **Host:** the AI application (here, your website's backend). The host creates one **MCP client** per MCP server, and each client keeps a dedicated connection to its server.
- **MCP server:** exposes **tools** (actions), **resources** (context data) and **prompts** (templates). In this scenario the server wraps the airline's REST booking system.
- **Protocol:** JSON-RPC 2.0. Transports: **stdio** for local servers and **Streamable HTTP** for remote servers. A company-facing server uses Streamable HTTP.
- **Discovery:** the client calls `tools/list` and receives each tool's name, description and JSON input schema.
- **Invocation:** the client sends `tools/call` with the tool name and arguments, and the server returns a result.

### How the LLM "knows" the tools

The model knows nothing about airlines in advance. The host passes the tool definitions to the model with each request (using the LLM API's tool-calling feature). The model reads the descriptions and chooses a tool and arguments. The host, not the model, executes the call through the MCP client and returns the result to the model. The model never holds credentials.

### Is the MCP server just a wrapper over REST?

Mostly, but it is an adapter designed for AI use, not a transparent pass-through. Tools should be a small set of outcome-oriented operations with clear descriptions and strict input schemas, not one tool per endpoint. A `tools/call` request looks like this:

```json
{ "jsonrpc": "2.0", "id": 7, "method": "tools/call",
  "params": { "name": "search_flights",
              "arguments": { "origin": "BLR", "destination": "BOM",
                             "date": "2026-12-12", "depart_after": "19:00",
                             "depart_before": "20:00", "sort_by": "price" } } }
```

The latest revision of the specification changes how protocol versions are carried (in reserved `_meta` keys instead of a handshake), so details differ by spec revision. Check that your clients and servers support the same revision.

---

## 3. The scenario and its actors

| Actor | Role |
|---|---|
| User | Chats with the website in natural language |
| Web app | The MCP host. Runs the MCP clients, talks to the LLM, holds tokens server-side. |
| LLM | Chooses tools and arguments, and summarizes results |
| Airline MCP server | Exposes flight tools and calls the airline's REST API. An OAuth resource server. |
| Airline authorization server | Issues access tokens for the MCP server. An OAuth authorization server. |
| Your IdP | Authenticates the user to your website (Keycloak, Okta or Auth0) |

With several airlines, the host can fan out the same search to each airline's server in parallel, using namespaced tools such as `airlineA_search_flights`. A travel aggregator exposing one MCP server is simpler: one integration and one login.

---

## 4. Flow 1: tool discovery and search

The client discovers tools when it connects (steps 1 and 2). The model chooses a tool (step 5), and the host executes it (step 6). Searching can often be public or need only a minimal scope.

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant W as Web app - MCP host and clients
    participant L as LLM
    participant M as Airline MCP server

    W->>M: tools/list on connect
    M-->>W: Tool names, descriptions and input schemas
    U->>W: Cheapest BLR to BOM flight on 12 Dec, 7 to 8 pm
    W->>L: Prompt, tool definitions, current date and time in IST
    L-->>W: Tool call - search_flights with arguments
    W->>M: tools/call search_flights
    M-->>W: Flights as JSON with total price including taxes
    W->>L: Tool result
    L-->>W: Cheapest option and a request to confirm
    W-->>U: Show options and ask for confirmation
```

<!-- Optional raster version of the diagram:
![Tool discovery and search](images/mcp-flight-search.png)
-->

### Tool design notes

- **Filter and sort in the tool.** Give `search_flights` parameters such as `depart_after`, `depart_before` and `sort_by`, so the server returns the cheapest options. Do not ask the LLM to compare many prices in its head. Make sure prices include taxes and fees.
- **The model maps natural language to arguments.** "Bangalore" becomes `BLR`, "Mumbai" becomes `BOM`, "12 Dec" becomes `2026-12-12`. It may need to ask about passengers, cabin and baggage first.
- **Descriptions are prompts.** Write them clearly, because the model chooses tools based on them.
- **Treat tool results as untrusted data.** A malicious listing could contain text that tries to instruct the model (prompt injection).
- **Separate read and write tools.** Make write tools idempotent where possible, and validate all arguments as if they came from an untrusted user.

---

## 5. Flow 2: authorization and booking (separate airline login)

Booking is a write action that needs a user-bound token. This flow assumes the airline's authorization server authenticates the user itself, so the user logs in a second time at the airline (see section 7 for alternatives).

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant W as Web app - MCP host and client
    participant M as Airline MCP server
    participant A as Airline authorization server

    W-->>U: Booking summary for approval
    U->>W: Approves
    W->>M: tools/call create_booking without a token
    M-->>W: 401 with WWW-Authenticate resource_metadata URL
    W->>M: Fetch protected resource metadata
    M-->>W: authorization_servers list
    W->>A: Fetch authorization server metadata
    Note over W,A: Client is pre-registered or identified by a Client ID Metadata Document
    W->>A: Authorization request - code flow, PKCE, resource is the MCP server
    A->>U: Login and consent in the browser
    U->>A: Credentials and consent
    A-->>W: Authorization code, exchanged for an access token with audience and scopes
    W->>M: tools/call create_booking with Bearer token
    Note over M: Validate signature, expiry, audience and scopes, then call the REST API
    M-->>W: Booking reference
    W-->>U: Confirmation
```

<!-- Optional raster version of the diagram:
![Authorization and booking](images/mcp-flight-booking-auth.png)
-->

### Key points

1. **Discovery.** The server answers `401` and points to its Protected Resource Metadata (RFC 9728) in the `WWW-Authenticate` header. That document lists the authorization servers. The client then reads the authorization server's metadata.
2. **Client registration.** The MCP specification lists three mechanisms: Client ID Metadata Documents when there is no prior relationship, pre-registration when there is one, and Dynamic Client Registration for backwards compatibility. A Client ID Metadata Document means the `client_id` is an HTTPS URL that serves the client's metadata. Details and security considerations (SSRF, domain trust, phishing) are in the IETF draft.
3. **Authorization code flow with PKCE,** with the `resource` parameter (RFC 8707) on both the authorization and token requests, so the token is issued for that specific MCP server.
4. **The server validates every token:** signature, expiry, audience and scope. It returns `401` or `403` challenges when needed.
5. **Token passthrough is forbidden.** The MCP server must not forward the user's inbound token to downstream APIs. Use service credentials or token exchange with the user's identity as context, and enforce authorization on each downstream call.

---

## 6. IAM design checklist

1. **User to your website.** The user signs in with your IdP using OIDC. Your backend holds the MCP clients, so tokens stay off the browser.
2. **Your website to the airline.** OAuth as in flow 2. Your site is the OAuth client. The consent screen shows its name and domain.
3. **Token handling.** Store tokens server-side per user and per airline, encrypted, with refresh and revocation. Never put tokens in prompts or model context. The MCP client attaches the token at the HTTP layer, and the model only sees tool results.
4. **Scopes and step-up.** Use a minimal scope (or none) for search. Request the booking scope when booking is needed. The server can challenge for the extra scope.
5. **Human approval for writes.** The confirmation must come from the user in your UI, not from the model. Show the flight, total price and passenger before any booking tool runs.
6. **Server-side authorization.** The airline MCP server enforces per-user access, so a user can only see or cancel their own bookings. Add idempotency keys to `create_booking` and rate limits.
7. **Identity linking.** Your site's identity and the airline account are different identities. Consent links them. Guest booking is a separate option.
8. **Payment.** Never pass raw card details through the chat or the LLM. Use a hosted payment page or tokenized credentials. Involve your compliance team for card data scope.
9. **Privacy and audit.** Passenger names, IDs and dates of birth would reach the LLM provider if they go through the prompt. Minimize what the model sees. Log who approved what, when, and for which token.
10. **Trust the servers you connect to.** Allowlist vetted MCP servers. Tool descriptions and results are untrusted input to the model.

### Risks called out for MCP

Unauthenticated servers, local server compromise, tool poisoning and token passthrough are the main documented risk areas. Token passthrough and audience validation are the ones most relevant to a multi-service design.

---

## 7. Login patterns: one login or two

The number of logins depends on whether the airline's authorization server trusts an identity provider the user has already used.

| Scenario | Login experience | Mechanism |
|---|---|---|
| Public consumer site, airline account | Second login at the airline, plus consent | OAuth code flow with PKCE (flow 2) |
| Airline trusts a social or partner IdP the user already uses | Redirects, often no password prompt, consent usually remains | Identity brokering plus account linking |
| Corporate travel portal, company IdP trusted by the airline or travel provider | One login at your portal, nothing at the airline | Enterprise-Managed Authorization with ID-JAG (flow 3) |

**Identity brokering** is the same mechanism as Keycloak identity providers, Okta IdP discovery and routing policies, or Auth0 enterprise and social connections. The airline's authorization server redirects to the IdP. If the user already has a session there, they may see no password prompt. The airline must trust that IdP, and the IdP identity must be linked to the airline account (loyalty number or passenger profile) at least once. Consent for your site acting on the user's behalf usually remains.

---

## 8. Spring Boot MCP server notes

A Spring Boot app exposes MCP tools with Spring AI. The MCP starters support STDIO, Streamable HTTP and stateless modes (the older SSE mode is deprecated), selected with a property. Tools are annotated methods. Spring AI builds the tool definition from the method signature at startup.

```java
@Service
public class FlightTools {
    private final RestClient rest;

    public FlightTools(RestClient.Builder builder) {
        this.rest = builder.baseUrl("https://flights.internal.example.com").build();
    }

    @McpTool(name = "search-flights",
             description = "Search one-way flights. Returns total price including taxes and fees.")
    public List<Flight> searchFlights(
            @McpToolParam(description = "Origin IATA code, e.g. BLR", required = true) String origin,
            @McpToolParam(description = "Destination IATA code, e.g. BOM", required = true) String destination,
            @McpToolParam(description = "Date as YYYY-MM-DD", required = true) String date) {
        return rest.get()
                .uri("/api/flights?from={o}&to={d}&date={dt}&sort=price", origin, destination, date)
                .retrieve().body(new ParameterizedTypeReference<List<Flight>>() {});
    }
}
```

```properties
spring.ai.mcp.server.protocol=STREAMABLE
```

*Imports omitted. Dependency names and versions depend on your Spring Boot and Spring AI versions.*

- **Tomcat** is only the web container that serves the MCP endpoint (for example `/mcp`). MCP authorization happens in the application layer.
- **Resource server.** Add Spring Security and the OAuth2 Resource Server starter so JWT bearer tokens are validated before requests reach the tool code. Validate the audience, not only the signature.
- **MCP discovery pieces.** Your app must serve the Protected Resource Metadata document and return the `WWW-Authenticate` header on `401`. Check what your library versions provide and test with a real MCP client.
- **Other credentials.** The HTTP transport also allows API keys and custom headers, but generic clients then have no standard way to discover how to obtain credentials, and you lose per-user identity.
- **stdio servers** are local and normally get credentials from the environment, not through the HTTP authorization flow.

---

## 9. Flow 3: Enterprise-Managed Authorization (ID-JAG)

This flow answers "does the user really have to log in twice?" for corporate scenarios. The **Enterprise-Managed Authorization** extension lets an organization control MCP server access centrally through its existing IdP. Instead of each employee authorizing each server individually, IT manages the access policy in one place. Okta calls it **Cross App Access (XAA)**.

### The idea

If the MCP client and the MCP server's authorization server both already trust the same IdP for single sign-on, that shared trust is enough to authorize access between them, with no per-server login or consent screen. The mechanism uses a token called an **ID-JAG** (Identity Assertion JWT Authorization Grant). It is not an access token and not an ID token. It is a signed assertion issued by the IdP for one specific downstream authorization server.

### Diagram

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant C as Web app - MCP host and client
    participant I as Enterprise IdP
    participant A as Airline authorization server
    participant M as Airline MCP server

    C->>U: Redirect to the enterprise IdP
    U->>I: Logs in once
    I-->>C: Identity assertion - OIDC ID token or SAML assertion
    Note over C: Client stores the assertion for later token requests
    C->>M: tools/call create_booking without a token
    M-->>C: Authorization metadata says enterprise-managed flow is required
    C->>I: Request an ID-JAG - assertion, audience is the airline authorization server, resource is the MCP server
    Note over I: Admin policy check - is this user assigned access to this MCP server
    I-->>C: ID-JAG signed for the airline authorization server
    C->>A: Token request - JWT bearer grant presenting the ID-JAG
    Note over A: Validate type, signature, audience, client_id and subject
    A-->>C: Access token with audience set to the MCP server
    C->>M: tools/call create_booking with Bearer token
    Note over M: Validate signature, expiry, audience and scopes, then call the REST API
    M-->>C: Booking reference
    C-->>U: Confirmation
```

<!-- Optional raster version of the diagram:
![Enterprise-Managed Authorization with ID-JAG](images/mcp-ema-id-jag.png)
-->

### How it differs from flow 2

| | Flow 2 (separate login) | Flow 3 (ID-JAG) |
|---|---|---|
| Browser redirect to the airline | Yes | No. The spec tells clients not to redirect the user to the MCP authorization server's authorization endpoint. |
| User login at the airline | Yes | No. One enterprise login at the start. |
| Consent screen per server | Yes | No. An admin authorizes the server once in the IdP. |
| Who decides access | The user, at consent | The enterprise IdP policy |
| Token | Issued by the airline authorization server after the user's login | Issued by the airline authorization server after it validates the ID-JAG. The resource server keeps control of its own access tokens. |
| Precondition | None beyond OAuth support | Client and the server's authorization server trust the same IdP |

### Details

- **Client responsibilities:** support SSO with the enterprise IdP and keep the identity assertion from login. When the server says enterprise-managed authorization is required, request an ID-JAG from the IdP using that assertion, then exchange it at the MCP authorization server. SAML-based clients can exchange the assertion for a refresh token and send that instead.
- **ID-JAG fields:** the request carries the subject token and its type. The audience is the issuer identifier of the MCP authorization server. The IdP sets the resource to the MCP server URL.
- **Server responsibilities:** declare the extension in the authorization metadata so clients know to use the enterprise-managed flow, and validate the ID-JAG (type, signature, audience, client ID, subject) before issuing an access token.
- **One product can fill several roles:** the enterprise IdP and the MCP server's authorization server can be the same product.
- **Governance benefits:** central visibility and policy, lifecycle alignment (user status and group changes), and fewer consent prompts. Okta records each issued ID-JAG in its System Log.

### Fit for the flight-booking scenario

- **Corporate travel portal** where the company IdP is trusted by the airline or a travel provider: a good fit. One login, no per-airline prompts, with central control over which MCP servers employees may use.
- **Public consumer site:** not applicable. The airline has no trust relationship with a user's arbitrary IdP, so use flow 2, with identity brokering where available.

### Caveats

- Okta is documented as the first supported IdP. Check whether your IdP (Keycloak, Auth0 or another) supports it.
- ID-JAG is defined in an IETF draft (`draft-ietf-oauth-identity-assertion-authz-grant`). Implementations track different draft revisions, so check each vendor's documentation for the revision it targets.
- Server-side controls remain the same as in the other flows: audience and scope validation, per-user authorization, human approval before writes, and secure token handling.

---

## 10. References

MCP core:

- Specification (latest): https://modelcontextprotocol.io/specification/latest
- Architecture: https://modelcontextprotocol.io/docs/draft/learn/architecture
- Authorization (2025-11-25 revision): https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization
- Authorization server discovery (latest): https://modelcontextprotocol.io/specification/latest/basic/authorization/authorization-server-discovery
- What is MCP authorization (WorkOS): https://workos.com/blog/what-is-mcp-authorization

Client registration:

- OAuth Client ID Metadata Document (IETF draft): https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/

Enterprise-Managed Authorization and ID-JAG:

- MCP extension page: https://modelcontextprotocol.io/extensions/auth/enterprise-managed-authorization
- Extension announced as stable (MCP blog): https://blog.modelcontextprotocol.io/posts/enterprise-managed-auth/
- Inside the ID-JAG (WorkOS): https://workos.com/blog/mcp-enterprise-managed-authorization-id-jag
- Atlassian Rovo MCP server with XAA: https://www.atlassian.com/blog/development/enterprise-managed-authorization-rovo-mcp-xaa-id-jag
- AWS Sign-In enterprise-managed authorization: https://docs.aws.amazon.com/signin/latest/userguide/enterprise-managed-authorization.html
- Okta Cross App Access guide: https://developer.okta.com/docs/guides/xaa-agent-to-app/main/
- ID-JAG IETF draft: https://datatracker.ietf.org/doc/draft-ietf-oauth-identity-assertion-authz-grant/

Spring:

- Spring AI MCP server starters: https://docs.spring.io/spring-ai/reference/api/mcp/mcp-server-boot-starter-docs.html
- Spring AI MCP server annotations: https://docs.spring.io/spring-ai/reference/api/mcp/mcp-annotations-server.html
- Baeldung, Spring AI MCP annotations: https://www.baeldung.com/spring-ai-mcp-annotations
