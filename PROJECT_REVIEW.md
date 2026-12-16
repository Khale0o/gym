# Apex Gym · Engineering review

This review tracks risks identified in the dashboard prototype. The findings refer to the reviewed snapshot and need verification against the current branch before a release decision.

## How to use this checklist

Review authentication and test data isolation first. Then verify that member visits, check-ins and sales reconcile with their reports. Record the tested revision and environment when closing an item.

## Issues by Priority

### Critical

- Hardcoded demo credentials are used for admin login.
- Authentication is not backed by a secure identity provider.
- Dashboard logic can automatically seed demo data into Firestore when collections are empty.
- The app should not be considered safe for real production data in its current state.

### High

- Check-in and occupancy updates are not handled transactionally.
- AI service silently falls back to mock output when backend calls fail.
- Key business panels still use hardcoded values instead of live computed metrics.
- Firebase setup appears incomplete for some platforms.
- Error handling is weak in login, backend communication, and async write flows.

### Medium

- Direct Firestore usage in providers limits testability and architectural growth.
- There is no repository or service abstraction for core business data.
- `flutter analyze` reports 71 issues, including deprecated API usage and unused imports.
- Existing test coverage does not reflect the actual app.
- Some UI logic and backend behavior are too tightly mixed for long-term maintainability.

### Low

- README was previously still the default Flutter placeholder.
- Some labels and date values are hardcoded for presentation.
- A few comments and strings show encoding or formatting artifacts.
- Several screens are clearly demo-first rather than production-realistic.

## Recommended Improvements

- Replace mocked authentication with a secure auth solution
- Introduce role-based access control and secure session persistence
- Remove runtime demo-data seeding from user-facing flows
- Add transaction-safe backend logic for occupancy and check-in operations
- Move Firestore reads and writes behind repositories/services
- Make AI backend status explicit to the user instead of silently mocking
- Replace hardcoded KPIs with real derived metrics
- Add feature-level tests and integration coverage
- Standardize error handling and loading behavior
- Clean up analyzer warnings and deprecated APIs

## Production-Ready Roadmap

### Phase 1: Security and Safety

- Replace hardcoded auth with Firebase Auth or another secure provider
- Add role/permission checks
- Remove demo credentials from the app
- remove automatic Firestore seeding from dashboard access
- move sensitive operational writes to trusted backend workflows where appropriate

### Phase 2: Data Integrity

- Make check-in and occupancy updates transactional
- define proper Firestore schema and validation rules
- separate demo data tooling from runtime application logic
- add stronger error handling and user feedback for all critical writes

### Phase 3: Architecture Hardening

- add repository and service layers
- isolate backend concerns from UI state
- create clearer module boundaries for auth, members, finance, check-ins, and AI
- introduce environment-based configuration for endpoints and build modes

### Phase 4: Testing and Quality

- replace the starter widget test with real tests
- add unit tests for models, providers, and helpers
- add widget tests for major screens
- add integration tests for login, members, and check-in flows
- resolve analyzer warnings and deprecated API usage

### Phase 5: Product Maturity

- replace hardcoded metrics with live analytics
- improve observability with logging and crash reporting
- add audit trails and admin activity tracking
- refine responsive behavior across all target platforms
- validate Firebase configuration across Android, iOS, web, macOS, and Windows
