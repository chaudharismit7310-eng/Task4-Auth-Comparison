# Task 4 — Authentication Patterns: API Keys vs JWT vs OAuth2

## Overview
This task is part of the FastAPI and REST API Design module.
It compares the three dominant authentication patterns used in HTTP APIs
so the team can reason about which is appropriate for a given use case
in the AI Interview System orchestrator.

## Intern Details
| Field | Details |
|---|---|
| Intern Name | Smit Chaudhari |
| Task Number | Task 4 |
| Captain | Shweta Sonar |
| Date Given | 24/06/2026 |

## Objective
Compare API Key, JWT, and OAuth2 authentication patterns and recommend
which pattern fits different orchestrator use cases.

## What This Task Covers
- API Key Authentication — how it works, pros and cons
- JWT Authentication — token structure, flow, expiry, refresh tokens
- OAuth2 — four roles, authorization code flow, client credentials flow
- Comparison table across all three patterns
- Recommendations for 2 real orchestrator scenarios

## File Structure
Task4-Auth-Comparison/
+-- 04_auth_comparison.md
+-- README.md

## Quick Summary
| Pattern | Best For | Complexity |
|---|---|---|
| API Key | Internal service-to-service calls | Low |
| JWT | User login and session management | Medium |
| OAuth2 | Third-party delegated access | High |

## Recommendations
- Service-to-Service (internal) ? API Key
- User-facing login (candidate portal) ? JWT with Refresh Tokens
- Third-party login (Login with Google) ? OAuth2

## Deliverable
- 04_auth_comparison.md — full comparison document
