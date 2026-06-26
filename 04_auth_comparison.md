# Task 4 � Authentication Patterns: API Keys vs JWT vs OAuth2

**Intern Name:** Smit Chaudhari
**Date:** 11/06/2026
**Captain:** Shweta Sonar

---

## 1. API Key Authentication

### How It Works
An API key is a long, randomly generated string issued to a client (user or service).
The client includes this key in every request, usually in the request header.
The server validates the key against its stored records and allows or denies access.

### Pros
- Very simple to implement and use
- Easy to understand for developers
- Works well for server-to-server communication
- No complex token generation or expiry logic needed

### Cons
- No built-in expiry � if leaked, stays valid forever unless manually revoked
- No scoping � one key usually has full access
- Not suitable for user-facing applications
- Difficult to rotate without breaking existing clients

---

## 2. JWT Authentication (JSON Web Token)

### How It Works
JWT is a compact, self-contained token that carries all necessary information
(user ID, roles, expiry time) inside the token itself.

A JWT has 3 parts separated by dots: header.payload.signature

- **Header**: token type and signing algorithm (e.g. HS256)
- **Payload**: user data like user_id, role, expiry time
- **Signature**: proves the token has not been tampered with

### How the Flow Works
1. User logs in with username and password
2. Server validates and returns a JWT token
3. Client stores the JWT
4. Client sends JWT in Authorization header for every request
5. Server verifies the signature � no database lookup needed

### Pros
- Stateless � server does not store session data
- Contains user info directly inside the token
- Supports expiry and scoping
- Works well across multiple microservices

### Cons
- Cannot revoke a token before it expires
- Token payload is not encrypted � do not store passwords in it
- Slightly larger request size compared to API keys

---

## 3. OAuth2

### How It Works
OAuth2 is an authorization framework that allows a third-party application
to access a user's resources without exposing the user's password.

### The Four Roles
| Role | Description |
|---|---|
| Resource Owner | The user who owns the data |
| Client | The application requesting access |
| Authorization Server | Issues access tokens after authentication |
| Resource Server | Hosts the protected resources (API) |

### Common Flows

**Authorization Code Flow (for user-facing apps):**
1. User clicks Login with Google
2. App redirects user to Google's login page
3. User logs in and grants permission
4. Google redirects back with an authorization code
5. App exchanges code for an access token
6. App uses access token to call Google's API

**Client Credentials Flow (for service-to-service):**
1. Service A sends its client_id and client_secret to Authorization Server
2. Authorization Server returns an access token
3. Service A uses the token to call Service B's API

### Pros
- Industry standard for delegated authorization
- Fine-grained scopes (e.g. read-only access)
- Users never share passwords with third-party apps
- Tokens can be revoked

### Cons
- Complex to implement correctly
- Requires a separate Authorization Server
- Multiple round-trips involved
- Overkill for simple internal APIs

---

## 4. Comparison Table

| Feature | API Key | JWT | OAuth2 |
|---|---|---|---|
| Setup Complexity | Low | Medium | High |
| Statefulness | Stateless | Stateless | Depends on flow |
| Expiry Support | No (manual only) | Yes (exp claim) | Yes |
| Revocability | Yes (manual) | Difficult | Yes |
| Scoping/Permissions | No | Limited (claims) | Yes (scopes) |
| Best For | Internal APIs | User auth, microservices | Third-party delegation |
| Token Size | Small | Medium | Medium to Large |

---

## 5. Recommendations

### Scenario 1: Service-to-Service Calls (Internal Microservices)
**Recommended: API Key**

### Scenario 2: User-Facing Flows (Candidate Logging into Interview Portal)
**Recommended: JWT with Refresh Tokens**

---

## Summary

| Use Case | Recommended Pattern |
|---|---|
| Internal API calls between services | API Key |
| User login and session management | JWT with Refresh Tokens |
| Third-party delegated access | OAuth2 Authorization Code Flow |
| Machine-to-machine with token expiry | JWT Client Credentials |

---

*Report prepared by: Smit Chaudhari*
*Date: 11/06/2026*
