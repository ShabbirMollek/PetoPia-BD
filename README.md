# 🌿 PetoPiaBD Founder — Premium Personal Business Website

A world-class, cinematic personal brand website for the Founder of PetoPiaBD — 
Bangladesh's premier Agro & Feed Network.

---

## ✨ Features

- **Full-screen cinematic hero** with animated particles and floating grain effects
- **Premium dark luxury design** — Black, Emerald Green (#1FA774), Gold (#D4AF37)
- **Framer Motion animations** throughout — scroll reveals, hover interactions, floating elements
- **Glassmorphism UI** cards with glow effects and gradient borders
- **8 complete sections**: Hero, About, Stats, Businesses, Services, Vision, Gallery, Testimonials, Contact
- **Mobile-first & ultra-responsive** for all screen sizes
- **SEO optimized** with full Open Graph, Twitter Card, and metadata
- **PWA-ready** with web manifest and theme colors
- **Fast performance** — optimized fonts, minimal dependencies

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Next.js 14** | React framework with App Router |
| **TypeScript** | Type safety throughout |
| **Tailwind CSS** | Utility-first styling |
| **Framer Motion** | Animations and transitions |
| **Lucide React** | Premium icon library |

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18.17+ 
- npm or yarn

### Local Development

```bash
# 1. Clone or extract the project
cd petopiaBD

# 2. Install dependencies
npm install

# 3. Start development server
npm run dev

# 4. Open in browser
# http://localhost:3000
```

### Production Build

```bash
npm run build
npm start
```

---

## 📁 Project Structure

```
petopiaBD/
├── src/
│   ├── app/
│   │   ├── globals.css          # Global styles, animations, utilities
│   │   ├── layout.tsx           # Root layout with SEO metadata
│   │   └── page.tsx             # Main page assembling all sections
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Navbar.tsx       # Sticky glass navbar with mobile menu
│   │   │   └── Footer.tsx       # Premium luxury footer
│   │   └── sections/
│   │       ├── HeroSection.tsx      # Cinematic full-screen hero
│   │       ├── StatsSection.tsx     # Animated counter stats bar
│   │       ├── AboutSection.tsx     # Founder bio with cards grid
│   │       ├── BusinessesSection.tsx # 3 business division cards
│   │       ├── ServicesSection.tsx  # 6 service animated cards
│   │       ├── VisionSection.tsx    # Quote + timeline
│   │       ├── GallerySection.tsx   # Product showcase with filters
│   │       ├── TestimonialsSection.tsx # Customer testimonials
│   │       └── ContactSection.tsx   # Form + social channels
│   ├── hooks/
│   │   └── useInView.ts         # Intersection Observer hook
│   └── lib/
│       └── utils.ts             # Animation variants, utility functions
├── public/
│   ├── robots.txt
│   └── site.webmanifest
├── tailwind.config.ts           # Custom colors, animations, fonts
├── next.config.js
├── vercel.json                  # Vercel deployment config
└── tsconfig.json
```

---

## 🌐 Deploy to Vercel (Recommended)

### Option 1: Vercel CLI (Fastest)

```bash
# Install Vercel CLI
npm install -g vercel

# From project root
vercel

# Follow prompts — it auto-detects Next.js
# Your site will be live in ~2 minutes!
```

### Option 2: GitHub + Vercel Dashboard

1. Push code to a GitHub repository
2. Go to [vercel.com](https://vercel.com) → **New Project**
3. Import your GitHub repository
4. Vercel auto-detects Next.js — click **Deploy**
5. Your site is live! 🎉

### Option 3: Manual Build + Any Host

```bash
npm run build
# Deploy the `.next` folder with `npm start`
```

---

## 🎨 Customization Guide

### Replace Founder Information
- `src/components/sections/AboutSection.tsx` — Edit bio text, card details
- `src/components/sections/HeroSection.tsx` — Change headline/subheadline
- `src/components/layout/Navbar.tsx` — Update logo/brand name

### Update Contact Details
- `src/components/sections/ContactSection.tsx`
  - Replace `8801XXXXXXXXX` with real WhatsApp number
  - Replace `petopiaBD.com` email with actual email
  - Update Facebook profile URL

### Add Real Product Images
Replace the emoji placeholders in `GallerySection.tsx` with:
```tsx
<Image src="/products/feed-mix.jpg" alt="Premium Bird Feed Mix" fill />
```

### Update SEO Metadata
- `src/app/layout.tsx` — Update title, description, OG image URL
- Add real `og-image.jpg` (1200×630px) to `/public/`

### Color Customization
All brand colors are in `tailwind.config.ts` under `theme.extend.colors`.

---

## 📱 Responsive Breakpoints

| Breakpoint | Screen |
|------------|--------|
| `sm` | 640px+ |
| `md` | 768px+ |
| `lg` | 1024px+ |
| `xl` | 1280px+ |

---

## ⚡ Performance Tips

1. **Add real images**: Use Next.js `<Image>` component for auto-optimization
2. **Font preloading**: Already configured in `layout.tsx`
3. **Enable Vercel Analytics**: Add `@vercel/analytics` for real-time insights
4. **Add a CDN**: Vercel Edge Network handles this automatically

---

## 📞 Business Contact Form

The contact form is a frontend demo. To make it functional:

**Option A — Formspree (easiest)**
```tsx
// In ContactSection.tsx, replace handleSubmit with:
const res = await fetch('https://formspree.io/f/YOUR_FORM_ID', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(form),
});
```

**Option B — Next.js API Route**
Create `src/app/api/contact/route.ts` with email sending logic using Nodemailer or Resend.

---

## 🇧🇩 Made with Pride for Bangladesh

> *"Trust grows faster than profit when quality stays consistent."*
> — Founder, PetoPiaBD

---

© 2024 PetoPiaBD. All rights reserved.
