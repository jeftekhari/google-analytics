# Next.js App Router Example

Complete example of GA4 integration with Next.js App Router.

## File Structure

```
app/
├── layout.tsx          # Root layout with GA component
├── page.tsx
└── dashboard/
    └── page.tsx
components/
└── GoogleAnalytics.tsx # GA component
lib/
├── analytics.ts        # Core analytics
└── analytics-events.ts # Event helpers
types/
└── gtag.d.ts          # TypeScript types
```

## Implementation

### components/GoogleAnalytics.tsx

```tsx
'use client'

import Script from 'next/script'

const GA_MEASUREMENT_ID = process.env.NEXT_PUBLIC_GA_MEASUREMENT_ID

export function GoogleAnalytics() {
  if (!GA_MEASUREMENT_ID) {
    return null
  }

  return (
    <>
      <Script
        src={`https://www.googletagmanager.com/gtag/js?id=${GA_MEASUREMENT_ID}`}
        strategy="afterInteractive"
      />
      <Script id="google-analytics" strategy="afterInteractive">
        {`
          window.dataLayer = window.dataLayer || [];
          function gtag(){dataLayer.push(arguments);}
          gtag('js', new Date());
          gtag('config', '${GA_MEASUREMENT_ID}');
        `}
      </Script>
    </>
  )
}
```

### app/layout.tsx

```tsx
import type { Metadata } from 'next'
import { GoogleAnalytics } from '@/components/GoogleAnalytics'

export const metadata: Metadata = {
  title: 'My App',
}

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>
        <GoogleAnalytics />
        {children}
      </body>
    </html>
  )
}
```

### lib/analytics.ts

```tsx
'use client'

export const GA_MEASUREMENT_ID = process.env.NEXT_PUBLIC_GA_MEASUREMENT_ID

export const pageview = (url: string) => {
  if (!GA_MEASUREMENT_ID) return
  window.gtag('config', GA_MEASUREMENT_ID, {
    page_path: url,
  })
}

export const event = (
  action: string,
  params?: Gtag.EventParams
) => {
  window.gtag('event', action, params)
}
```

### Using Events in Components

```tsx
'use client'

import { event } from '@/lib/analytics'

export function SignUpButton() {
  const handleClick = () => {
    event('sign_up', {
      method: 'email',
    })
    // ... rest of sign up logic
  }

  return <button onClick={handleClick}>Sign Up</button>
}
```

### Tracking Route Changes

For App Router, page views are automatically tracked. For custom tracking:

```tsx
'use client'

import { usePathname, useSearchParams } from 'next/navigation'
import { useEffect } from 'react'
import { pageview } from '@/lib/analytics'

export function NavigationEvents() {
  const pathname = usePathname()
  const searchParams = useSearchParams()

  useEffect(() => {
    const url = pathname + searchParams.toString()
    pageview(url)
  }, [pathname, searchParams])

  return null
}
```

## Environment Variables

```bash
# .env.local
NEXT_PUBLIC_GA_MEASUREMENT_ID=G-XXXXXXXXXX
```
