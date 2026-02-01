# Claude Code Google Analytics Plugin

> Add Google Analytics 4 to any project with a single command. Framework-aware, privacy-first, TypeScript-ready.

A [Claude Code](https://claude.ai/code) plugin that intelligently adds GA4 tracking to your project. It detects your framework, implements best practices, and handles the boring stuff so you can focus on building.

## Features

- **Framework Detection** - Automatically detects Next.js, Nuxt, Astro, SvelteKit, Vue, React, and plain HTML
- **Type-Safe** - Full TypeScript support with proper gtag declarations
- **Privacy-First** - Optional GDPR-compliant consent mode integration
- **Event Helpers** - Pre-built tracking for common events (sign up, purchase, forms, etc.)
- **Debug Mode** - Development-friendly debugging configuration
- **Audit Tool** - Check existing analytics implementations for issues

## Installation

### Option 1: Clone to your Claude plugins directory

```bash
# Clone the plugin
git clone https://github.com/yourusername/claude-google-analytics-skill.git

# Use it with Claude Code
claude --plugin-dir ./claude-google-analytics-skill
```

### Option 2: Add to a specific project

Copy the `skills/` directory to your project's `.claude/` folder:

```bash
# In your project root
mkdir -p .claude/skills
cp -r claude-google-analytics-skill/skills/* .claude/skills/
```

### Option 3: Global installation

```bash
# Copy to your global Claude skills
mkdir -p ~/.claude/skills
cp -r claude-google-analytics-skill/skills/* ~/.claude/skills/
```

## Usage

### Add Analytics to a Project

```
/add-analytics G-XXXXXXXXXX
```

With options:
```
/add-analytics G-XXXXXXXXXX --events --consent --debug
```

| Flag | Description |
|------|-------------|
| `--events` | Add custom event tracking helpers |
| `--consent` | Add GDPR-compliant consent mode |
| `--debug` | Enable debug mode for development |

### Audit Existing Analytics

```
/check-analytics
```

Generates a comprehensive report of your current analytics setup, including:
- Issues and deprecations
- Missing best practices
- Event coverage gaps
- Optimization opportunities

### Remove Analytics

```
/remove-analytics
```

Safely removes all Google Analytics code from your project.

## Supported Frameworks

| Framework | Router Type | Status |
|-----------|------------|--------|
| Next.js | App Router | ✅ Full support |
| Next.js | Pages Router | ✅ Full support |
| Nuxt 3 | - | ✅ Full support |
| Astro | - | ✅ Full support |
| SvelteKit | - | ✅ Full support |
| React + Vite | - | ✅ Full support |
| Vue 3 + Vite | - | ✅ Full support |
| Create React App | - | ✅ Full support |
| Plain HTML | - | ✅ Full support |
| Angular | - | 🟡 Basic support |
| Remix | - | 🟡 Basic support |
| Gatsby | - | 🟡 Basic support |

## What Gets Added

### Basic Setup

```
your-project/
├── components/
│   └── GoogleAnalytics.tsx    # (or framework equivalent)
├── lib/
│   └── analytics.ts           # Core tracking utilities
├── types/
│   └── gtag.d.ts              # TypeScript declarations
└── .env.example               # Updated with GA env var
```

### With `--events` flag

```
├── lib/
│   ├── analytics.ts
│   └── analytics-events.ts    # Event tracking helpers
```

### With `--consent` flag

```
├── lib/
│   ├── analytics.ts
│   └── analytics-consent.ts   # Consent mode utilities
```

## Event Tracking API

When using the `--events` flag, you get these helpers:

```typescript
import {
  trackClick,
  trackSignUp,
  trackLogin,
  trackPurchase,
  trackSearch,
  trackShare,
  trackFormStart,
  trackFormSubmit,
  trackError,
  createCustomEvent,
} from '@/lib/analytics-events'

// Track a button click
trackClick('cta-button', 'hero-section')

// Track sign up
trackSignUp('google')

// Track purchase
trackPurchase({
  transactionId: 'T-12345',
  value: 99.99,
  currency: 'USD',
  items: [{ itemId: 'SKU-1', itemName: 'Pro Plan', price: 99.99, quantity: 1 }]
})

// Create custom events
const trackFeatureUsed = createCustomEvent('feature_used')
trackFeatureUsed({ feature_name: 'dark_mode', enabled: true })
```

## Consent Mode

When using the `--consent` flag, analytics respects user privacy choices:

```typescript
import {
  acceptAll,
  acceptAnalyticsOnly,
  denyAll,
  updateConsent,
} from '@/lib/analytics-consent'

// In your cookie banner component
<button onClick={acceptAll}>Accept All</button>
<button onClick={acceptAnalyticsOnly}>Analytics Only</button>
<button onClick={denyAll}>Reject All</button>
```

## Getting Your Measurement ID

1. Go to [Google Analytics](https://analytics.google.com/)
2. Create a GA4 property (or use existing)
3. Go to Admin → Data Streams → Web
4. Copy your Measurement ID (starts with `G-`)

> **Note**: Universal Analytics (UA-) IDs are deprecated. You need a GA4 Measurement ID.

## Environment Variables

The plugin sets up environment variables for your framework:

| Framework | Variable |
|-----------|----------|
| Next.js | `NEXT_PUBLIC_GA_MEASUREMENT_ID` |
| Vite (React/Vue/Svelte) | `VITE_GA_MEASUREMENT_ID` |
| Nuxt | `NUXT_PUBLIC_GA_MEASUREMENT_ID` |

## FAQ

### Do I need a Google Cloud account?

No. GA4 is free and doesn't require Google Cloud. Just create a property at analytics.google.com.

### What about ad blockers?

This plugin uses the official gtag.js which may be blocked. For critical analytics, consider server-side tracking or privacy-focused alternatives.

### Is this GDPR compliant?

With the `--consent` flag, yes. The plugin implements Google's Consent Mode v2, which is compliant with GDPR, CCPA, and other privacy regulations.

### Can I use this with Google Tag Manager?

This plugin uses gtag.js directly. If you prefer GTM, you can modify the generated code or request GTM support in an issue.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License - see [LICENSE](LICENSE) for details.

## Acknowledgments

- Built for [Claude Code](https://claude.ai/code) by Anthropic
- Uses [Google Analytics 4](https://developers.google.com/analytics/devguides/collection/ga4) and [gtag.js](https://developers.google.com/tag-platform/gtagjs)
