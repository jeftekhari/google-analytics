# React + Vite Example

Complete example of GA4 integration with React and Vite.

## File Structure

```
src/
├── main.tsx
├── App.tsx
├── lib/
│   ├── analytics.ts
│   └── analytics-events.ts
└── types/
    └── gtag.d.ts
```

## Implementation

### src/lib/analytics.ts

```typescript
export const GA_MEASUREMENT_ID = import.meta.env.VITE_GA_MEASUREMENT_ID

declare global {
  interface Window {
    gtag: Gtag.Gtag
    dataLayer: object[]
  }
}

export const initGA = (): void => {
  if (typeof window === 'undefined' || !GA_MEASUREMENT_ID) return

  // Create script element
  const script = document.createElement('script')
  script.src = `https://www.googletagmanager.com/gtag/js?id=${GA_MEASUREMENT_ID}`
  script.async = true
  document.head.appendChild(script)

  // Initialize dataLayer and gtag
  window.dataLayer = window.dataLayer || []
  window.gtag = function gtag(...args: unknown[]) {
    window.dataLayer.push(args)
  }
  window.gtag('js', new Date())
  window.gtag('config', GA_MEASUREMENT_ID)
}

export const pageview = (url: string): void => {
  if (!GA_MEASUREMENT_ID) return
  window.gtag('config', GA_MEASUREMENT_ID, {
    page_path: url,
  })
}

export const event = (
  action: string,
  params?: Record<string, unknown>
): void => {
  window.gtag('event', action, params)
}
```

### src/main.tsx

```tsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import App from './App'
import { initGA } from './lib/analytics'
import './index.css'

// Initialize GA in production only
if (import.meta.env.PROD) {
  initGA()
}

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>
)
```

### Route Change Tracking (React Router)

```tsx
// src/components/AnalyticsProvider.tsx
import { useEffect } from 'react'
import { useLocation } from 'react-router-dom'
import { pageview } from '../lib/analytics'

export function AnalyticsProvider({ children }: { children: React.ReactNode }) {
  const location = useLocation()

  useEffect(() => {
    pageview(location.pathname + location.search)
  }, [location])

  return <>{children}</>
}
```

### Using in App.tsx

```tsx
import { Routes, Route } from 'react-router-dom'
import { AnalyticsProvider } from './components/AnalyticsProvider'
import Home from './pages/Home'
import Dashboard from './pages/Dashboard'

function App() {
  return (
    <AnalyticsProvider>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/dashboard" element={<Dashboard />} />
      </Routes>
    </AnalyticsProvider>
  )
}

export default App
```

### Custom Event Example

```tsx
import { event } from '../lib/analytics'

function ProductCard({ product }: { product: Product }) {
  const handleAddToCart = () => {
    event('add_to_cart', {
      currency: 'USD',
      value: product.price,
      items: [{
        item_id: product.id,
        item_name: product.name,
        price: product.price,
      }]
    })
    // ... add to cart logic
  }

  return (
    <div>
      <h3>{product.name}</h3>
      <button onClick={handleAddToCart}>Add to Cart</button>
    </div>
  )
}
```

## Environment Variables

```bash
# .env
VITE_GA_MEASUREMENT_ID=G-XXXXXXXXXX
```

## TypeScript Types

```typescript
// src/types/gtag.d.ts
declare namespace Gtag {
  interface Gtag {
    (command: 'config', targetId: string, config?: ConfigParams): void
    (command: 'event', eventName: string, eventParams?: EventParams): void
    (command: 'js', date: Date): void
    (...args: unknown[]): void
  }

  interface ConfigParams {
    page_path?: string
    page_title?: string
    [key: string]: unknown
  }

  interface EventParams {
    event_category?: string
    event_label?: string
    value?: number
    [key: string]: unknown
  }
}

declare global {
  interface Window {
    gtag: Gtag.Gtag
    dataLayer: object[]
  }
}

export {}
```
