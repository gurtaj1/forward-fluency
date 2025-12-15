# Forward Fluency - Tech Stack & File Structure Plan

## Tech Stack Summary

### Core Framework
- **Next.js 15** (App Router) with **Hybrid Deployment**
- **TypeScript** for type safety
- **Vanilla CSS** (CSS Variables, Nesting, Flexbox/Grid)
- **Serverless Functions** for secure API proxying

### Architecture
**Hybrid Approach:** Static pages + Serverless backend

```
┌─────────────┐      ┌──────────────────┐      ┌─────────────┐
│   Browser   │ ───► │  Static Pages    │      │             │
│             │      │  (HTML/CSS/JS)   │      │             │
└─────────────┘      └──────────────────┘      │             │
                              │                 │  Serverless │
                              │ Demo API calls  │  Functions  │
                              ▼                 │  (Secure)   │
                     ┌──────────────────┐      │             │
                     │  API Routes      │ ───► │  API Keys   │
                     │  /api/ai/*       │      │  Live Here  │
                     └──────────────────┘      └─────────────┘
                                                      │
                                                      ▼
                                              ┌──────────────┐
                                              │  OpenAI API  │
                                              │ Anthropic API│
                                              └──────────────┘
```

### Security Approach
- **Informational pages**: Statically rendered (fast, SEO-optimized, minimal attack surface)
- **Demo API calls**: Proxied through serverless functions (API keys never exposed to browser)
- **Zero client-side secrets**: All sensitive keys stored server-side only
- **Rate limiting**: Implement usage caps on API routes to prevent abuse
- **Managed hosting**: Vercel/Netlify handle infrastructure security patches
- **Minimal server runtime**: Only API routes use server capabilities, not the full site

### Why This Is Secure
- API keys NEVER appear in browser source code
- Users cannot steal or abuse your AI credits
- Serverless functions are isolated and auto-scale
- You control rate limits and usage monitoring
- Still avoids most Next.js server CVEs (only API routes use server runtime)

### Future Capabilities
- Already set up for e-commerce backend (Stripe, Shopify)
- Easy to add authentication/user accounts
- Scalable for complex interactive features
- Database integration ready when needed

---

## File Structure

```
forward-fluency/
├── app/
│   ├── layout.tsx                 # Root layout (fonts, metadata, analytics)
│   ├── page.tsx                   # Homepage
│   ├── globals.css                # CSS variables, reset, global styles
│   │
│   ├── api/                       # Serverless API routes (SECURE)
│   │   └── ai/
│   │       ├── chat/
│   │       │   └── route.ts       # POST /api/ai/chat (OpenAI/Anthropic proxy)
│   │       ├── analyze-document/
│   │       │   └── route.ts       # POST /api/ai/analyze-document
│   │       └── workflow/
│   │           └── route.ts       # POST /api/ai/workflow
│   │
│   ├── services/
│   │   └── page.tsx               # Services overview page
│   │
│   ├── demos/
│   │   ├── layout.tsx             # Shared demo layout/styling
│   │   ├── page.tsx               # Demos gallery/index
│   │   ├── ai-chatbot/
│   │   │   └── page.tsx           # Individual demo pages
│   │   ├── document-analyzer/
│   │   │   └── page.tsx
│   │   └── workflow-automation/
│   │       └── page.tsx
│   │
│   ├── about/
│   │   └── page.tsx               # About/team page
│   │
│   └── contact/
│       └── page.tsx               # Contact form page
│
├── components/
│   ├── ui/                        # Reusable UI components
│   │   ├── Button.tsx
│   │   ├── Card.tsx
│   │   ├── Header.tsx
│   │   └── Footer.tsx
│   │
│   └── demos/                     # Demo-specific components
│       ├── ChatInterface.tsx
│       ├── DocumentUploader.tsx
│       └── DemoWrapper.tsx
│
├── lib/
│   ├── ai/                        # AI service integrations (SERVER-SIDE)
│   │   ├── openai.ts              # OpenAI SDK wrapper
│   │   ├── anthropic.ts           # Anthropic SDK wrapper
│   │   └── rate-limiter.ts        # Rate limiting logic
│   │
│   └── utils/
│       ├── constants.ts           # App-wide constants
│       ├── helpers.ts             # Utility functions
│       └── api-client.ts          # Client-side API call helper
│
├── public/
│   ├── images/
│   │   ├── logo.svg
│   │   └── demos/                 # Demo screenshots/assets
│   ├── fonts/                     # Custom fonts (if not using Google)
│   └── favicon.ico
│
├── styles/
│   ├── components/                # Component-specific CSS modules
│   │   ├── header.module.css
│   │   └── demo.module.css
│   │
│   └── themes/
│       └── dark.css               # Theme-specific variables
│
├── types/
│   └── index.ts                   # TypeScript type definitions
│
├── .env.local                     # API keys (gitignored)
├── .env.example                   # Template for environment vars
├── .gitignore
├── next.config.js                 # Static export config
├── tsconfig.json
├── package.json
└── README.md
```

---

## Key Design Decisions

### 1. App Router Structure
- Each folder in `app/` becomes a route automatically
- `layout.tsx` files wrap child pages (good for shared demo styling)
- **`app/api/`** folder contains serverless API routes (run server-side only)
- Co-location keeps related files together

### 2. Separation of Concerns
- **`components/ui/`**: Reusable design system components
- **`components/demos/`**: Demo-specific interactive components (client-side)
- **`app/api/`**: Secure serverless functions (server-side only, never exposed to browser)
- **`lib/ai/`**: AI SDK wrappers used by API routes (server-side)
- **`lib/utils/api-client.ts`**: Client-side helper for calling your API routes

### 3. Security Layers
- **Client (Browser)**: Demo components call YOUR API routes (e.g., `/api/ai/chat`)
- **Server (API Routes)**: Validate requests, add rate limiting, proxy to AI services
- **AI Services**: OpenAI/Anthropic APIs (keys never leave server)

### 4. Static Assets
- Images organized by purpose in `public/`
- Vanilla CSS split into:
  - Global styles (`globals.css`)
  - CSS Modules (`.module.css`) for component-specific styles

### 5. Future-Proofing
- API routes ready for authentication, database queries, payment processing
- `types/` for scaling TypeScript definitions
- Demo routes organized for easy expansion

---

## Example Configuration Files

### `next.config.js`
```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Hybrid mode - static pages + API routes (NO output: 'export')
  images: {
    domains: ['yourdomain.com'],  // Add domains for external images
    formats: ['image/avif', 'image/webp']
  },

  // Security headers
  async headers() {
    return [
      {
        source: '/:path*',
        headers: [
          {
            key: 'X-Frame-Options',
            value: 'DENY'
          },
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff'
          },
          {
            key: 'Referrer-Policy',
            value: 'strict-origin-when-cross-origin'
          }
        ]
      }
    ]
  }
}

module.exports = nextConfig
```

### `app/globals.css` (Design Tokens)
```css
:root {
  /* Color Palette - Premium Tech */
  --color-bg-primary: #0a0a0f;
  --color-bg-secondary: #1a1a2e;
  --color-accent: #6366f1;
  --color-accent-hover: #818cf8;
  --color-text-primary: #f8f9fa;
  --color-text-secondary: #a0a0b0;

  /* Spacing */
  --spacing-xs: 0.5rem;
  --spacing-sm: 1rem;
  --spacing-md: 1.5rem;
  --spacing-lg: 2rem;
  --spacing-xl: 3rem;

  /* Typography */
  --font-family-primary: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  --font-size-base: 1rem;
  --font-size-lg: 1.25rem;
  --font-size-xl: 1.5rem;
  --font-size-2xl: 2rem;

  /* Border Radius */
  --radius-sm: 0.25rem;
  --radius-md: 0.5rem;
  --radius-lg: 1rem;

  /* Shadows - Glassmorphism */
  --shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.2);
  --shadow-md: 0 4px 16px rgba(0, 0, 0, 0.3);
  --shadow-lg: 0 8px 32px rgba(0, 0, 0, 0.4);
}
```

### `.env.local` (Server-side keys - NEVER commit this file)
```env
# AI API Keys (SERVER-SIDE ONLY - no NEXT_PUBLIC_ prefix)
OPENAI_API_KEY=sk-your-openai-key-here
ANTHROPIC_API_KEY=sk-ant-your-anthropic-key-here

# Rate Limiting (optional)
MAX_REQUESTS_PER_HOUR=100

# Analytics (client-side, uses NEXT_PUBLIC_ prefix)
NEXT_PUBLIC_GA_ID=your_google_analytics_id
```

### `.env.example` (Commit this as a template)
```env
# AI API Keys (SERVER-SIDE ONLY)
OPENAI_API_KEY=your_openai_key_here
ANTHROPIC_API_KEY=your_anthropic_key_here

# Rate Limiting
MAX_REQUESTS_PER_HOUR=100

# Analytics
NEXT_PUBLIC_GA_ID=your_google_analytics_id
```

---

## Security Best Practices

### Critical Rules
1. **Never commit `.env.local`** - Must be in `.gitignore`
2. **Never use `NEXT_PUBLIC_` prefix for API keys** - This exposes them to the browser
3. **Only use `NEXT_PUBLIC_` for non-sensitive data** (analytics IDs, public config)

### API Route Security
4. **Validate all inputs** in API routes before calling AI services
5. **Implement rate limiting** - Prevent abuse and control costs
   ```ts
   // Example: lib/ai/rate-limiter.ts
   const rateLimiter = new Map<string, number[]>();

   export function checkRateLimit(ip: string): boolean {
     const now = Date.now();
     const requests = rateLimiter.get(ip) || [];
     const recentRequests = requests.filter(time => now - time < 3600000);
     return recentRequests.length < 100; // 100 per hour
   }
   ```
6. **Add request validation** - Check content length, types, etc.
7. **Log API usage** - Monitor for suspicious patterns

### General Security
8. **Keep dependencies updated** - Run `npm audit` regularly
9. **Use security headers** - Already configured in `next.config.js`
10. **Test API routes** - Ensure they reject invalid/malicious requests

---

## Next Steps

1. **Initialize Next.js project**: `npx create-next-app@latest forward-fluency`
2. **Configure hybrid mode** in `next.config.js` (add security headers)
3. **Set up environment variables**: Create `.env.local` and `.env.example`
4. **Set up CSS design tokens** in `globals.css`
5. **Build component library** in `components/ui/`
6. **Create API routes** in `app/api/ai/` with rate limiting
7. **Build demo components** that call your API routes (not AI APIs directly)
8. **Create demo pages** in `app/demos/`
9. **Test the build**: `npm run build` and `npm start`
10. **Deploy to Vercel/Netlify** with environment variables configured

---

## Example API Route Structure

### `app/api/ai/chat/route.ts`
```ts
import { NextRequest, NextResponse } from 'next/server';
import OpenAI from 'openai';
import { checkRateLimit } from '@/lib/ai/rate-limiter';

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY, // Server-side only
});

export async function POST(request: NextRequest) {
  const ip = request.ip || 'unknown';

  // Rate limiting
  if (!checkRateLimit(ip)) {
    return NextResponse.json(
      { error: 'Rate limit exceeded' },
      { status: 429 }
    );
  }

  try {
    const { message } = await request.json();

    // Validation
    if (!message || message.length > 500) {
      return NextResponse.json(
        { error: 'Invalid message' },
        { status: 400 }
      );
    }

    // Call OpenAI
    const completion = await openai.chat.completions.create({
      model: 'gpt-4',
      messages: [{ role: 'user', content: message }],
      max_tokens: 150,
    });

    return NextResponse.json({
      response: completion.choices[0].message.content,
    });
  } catch (error) {
    console.error('AI API Error:', error);
    return NextResponse.json(
      { error: 'Failed to process request' },
      { status: 500 }
    );
  }
}
```

### Client-side usage (`components/demos/ChatInterface.tsx`)
```tsx
'use client';

import { useState } from 'react';

export default function ChatInterface() {
  const [message, setMessage] = useState('');
  const [response, setResponse] = useState('');

  const handleSubmit = async () => {
    // Call YOUR API route (not OpenAI directly)
    const res = await fetch('/api/ai/chat', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ message }),
    });

    const data = await res.json();
    setResponse(data.response);
  };

  return (
    <div>
      <input value={message} onChange={(e) => setMessage(e.target.value)} />
      <button onClick={handleSubmit}>Send</button>
      <p>{response}</p>
    </div>
  );
}
```

---

## Notes

- **Design Aesthetic**: Premium tech vibe with deep dark mode, smooth gradients, glassmorphism
- **Performance**: Pages are statically rendered for speed; only API routes run server-side
- **Security**: API keys never exposed to browser; rate limiting prevents abuse
- **Scalability**: Structure supports easy addition of new demos and future e-commerce features
- **Cost Control**: Rate limiting and input validation help manage AI API costs
