# Changelog

## 1.12.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

### Added
- **pHash distance display in duplicate pairs modal**: Enhanced `phash_distance()` docstring documents return value semantics (0 = identical, 64 = maximally different). Modal displays `pHash distance: N` below each duplicate image pair, helping users understand similarity level.

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

### Added
- **pHash distance in duplicate pairs modal**: Duplicate detection API now returns the perceptual hash Hamming distance for each duplicate pair. The modal displays "pHash distance: N" below each duplicate image, helping users understand similarity level (0 = identical, higher = more different).

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.1.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.
### Added
- **Duplicate pairs review modal** (Images page): After running duplicate detection, a modal displays side-by-side thumbnails of each canonical/duplicate pair with filename, dimensions, and format. Duplicate images are marked with a badge. Users can review pairs before deciding on further action.

All notable changes to this project will be documented in this file.

## [1.0.1] - 2026-10-15

### Fixed
- **Auth endpoint URLs in frontend API client**: Corrected `getLoginUrl()`, `logout()`, and `fetchMe()` to use `/api/auth/` prefix matching backend routes (was `/api/login`, `/api/logout`, `/api/me`).


## [1.0.0] - 2026-10-09

### Added
- **Image Upload & Analysis** (Workflow 1): Upload images (JPEG, PNG, GIF, WebP, TIFF, BMP) with automatic dimension extraction, EXIF privacy-issue detection (GPS, camera make/model, author, software metadata), perceptual hash fingerprinting (pHash, aHash, dHash), and Laplacian-variance quality scoring.
- **Duplicate Detection** (Workflow 2): Hamming-distance comparison of pHashes across dataset images; configurable threshold (0–64); marks secondary copies as duplicates with reference to the canonical image.
- **Split Curation & Manifest Export** (Workflow 3): Deterministic (SHA-256-based) or seeded-random train/val/test split assignment; JSONL, CSV, and COCO-lite manifest export.
- **EXIF Stripping**: Server-side EXIF removal with updated `exif_stripped` flag.
- **Dataset Management**: Create, list, update, and delete datasets with configurable split ratios (train/val/test, summing to 1.0) and label taxonomy.
- **OIDC/Keycloak authentication**: Backend-managed sessions with HttpOnly SameSite=Lax cookies, PKCE state/nonce/code-challenge flow, CSRF protection on all write endpoints. Three roles: viewer, analyst, admin.
- **SAML identity brokering**: Keycloak realm import with documented SAML IdP setup.
- **Demo mode**: Local-only demo authentication for development (startup refuses demo mode when `PRODUCTION=true`).
- **Optional LLM advisories**: Opt-in LLM descriptions for images and dataset quality summaries; labeled advisory, grounded in actual records, supports OpenAI-compatible, Anthropic, and Gemini providers.
- **Audit log**: All mutating operations recorded with actor sub, role, entity type/ID, and payload.
- **React/TypeScript frontend**: Dashboard, image gallery with filtering, dataset management, split assignment, manifest export, and EXIF-strip workflow. Typed API client derived from backend routes.
- **Docker Compose**: Multi-service stack (backend, frontend, Keycloak) with persistent volumes and healthchecks.
- **CI**: GitHub Actions workflow testing backend (pytest), frontend (npm build + vitest), and Docker builds.

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
