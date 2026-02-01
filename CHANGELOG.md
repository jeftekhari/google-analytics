# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-02-01

### Added

- Initial release
- `/add-analytics` skill for adding GA4 to projects
  - Framework detection (Next.js, Nuxt, Astro, SvelteKit, Vue, React, HTML)
  - TypeScript support with gtag type declarations
  - `--events` flag for custom event tracking helpers
  - `--consent` flag for GDPR-compliant consent mode
  - `--debug` flag for development debugging
- `/check-analytics` skill for auditing existing implementations
- `/remove-analytics` skill for safely removing analytics
- Examples for Next.js App Router and React + Vite
- Comprehensive documentation

### Supported Frameworks

- Next.js (App Router & Pages Router)
- Nuxt 3
- Astro
- SvelteKit
- React + Vite
- Vue 3 + Vite
- Create React App
- Plain HTML
