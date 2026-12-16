# Changelog

All notable changes to this project are listed here.

## 1.1.0 - 2026-12-17

### Added
- Cookieless usage statistics and error tracking with PostHog.

### Changed
- Relicensed under the MIT License.
- `robots.txt` allows AI training crawlers and lets crawlers fetch the sitemap.
- Toolchain and dependencies updated to their latest versions; the build now targets ES2025.
- Workers real-time issues are turned on.

### Fixed
- Pages carry a CSP nonce, so Cloudflare's bot detection script can run.
- Code quality findings from SonarQube resolved.
