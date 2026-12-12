# Villa Serenity - Luxury Real Estate Website

Premium scroll-driven real estate website with canvas animation.

## 🚀 Quick Deploy

### Deploy to Vercel (Recommended)
1. Push to GitHub
2. Import to Vercel: https://vercel.com/new
3. Vercel will auto-detect Next.js and deploy

### Deploy to Netlify
1. Push to GitHub
2. Import to Netlify: https://app.netlify.com/start
3. Build command: `npm run build`
4. Publish directory: `out`

## 📦 Installation

```bash
npm install
npm run dev
```

Open http://localhost:3000

## 🎬 Features

- Canvas scroll animation with 225 frames
- GSAP + Lenis smooth scrolling
- Luxury design system
- Fully responsive
- SEO optimized

## 🔧 Customization

- **Property details**: Edit `components/PropertyHighlights.tsx`
- **WhatsApp number**: Edit `components/ContactForm.tsx` line 25
- **Contact info**: Edit `components/ContactForm.tsx` and `components/Footer.tsx`

## 📸 Frames

225 video frames are in `public/frames/` (f_0001.jpg - f_0225.jpg)

To swap: Extract new frames with ffmpeg, update `app/page.tsx` frameCount

## 🌐 Stack

- Next.js 15
- React 18
- TypeScript
- Tailwind CSS
- GSAP
- Lenis
- Framer Motion

Built with ❤️ for luxury real estate
