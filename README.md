# 🎬 Far-Out-Media Portfolio & Studio

A premium, cinematic videography portfolio and booking platform. Crafted with Next.js, Sanity.io CMS, Resend, and Tailwind CSS. Fully optimized for high-performance edge deployment on **Cloudflare Pages** using **OpenNext**.

---

## ✨ Features

- **Cinematic Visuals**: Vibrant dark mode aesthetics, premium typography, custom cursor, smooth micro-animations, and full-screen premium video banners.
- **Dynamic Content Management**: Fully dynamic layout sections, project categories, video embeds, and portfolio pieces managed through **Sanity.io**.
- **Edge Contact & Inquiry API**: Ultra-fast edge contact endpoint utilizing **Resend** with rate-limiting, auto-reply, and beautifully formatted email templates.
- **Modern Cloudflare Adapter**: Built to compile natively on Cloudflare Workers/Pages with Node.js runtime support via **OpenNext** (`@opennextjs/cloudflare`).
- **Resilient Static Build**: Graceful error handling that allows successful static site generation and local building even if CMS credentials or API keys are not yet configured.

---

## 🛠️ Tech Stack

- **Framework**: [Next.js](https://nextjs.org/)
- **CMS**: [Sanity.io Studio](https://www.sanity.io/)
- **Email Delivery**: [Resend](https://resend.com/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **Animations**: [Framer Motion](https://www.framer.com/motion/)
- **Adapter**: [OpenNext Cloudflare Adapter](https://open-next.js.org/)

---

## 🚀 Getting Started

### 1. Local Installation

```bash
# Clone the repository
git clone <your-repository-url>
cd Far-Out-Media

# Install dependencies
npm install --legacy-peer-deps
```

### 2. Configure Environment Variables

Create a `.env` or `.env.local` file at the project root:

```env
# Resend API Key & Configurations
RESEND_API_KEY=re_your_api_key
RESEND_FROM_EMAIL=your-verified-resend-sender@yourdomain.com
CONTACT_TO_EMAIL=your-destination-inbox@yourdomain.com

# Branding and Site Configuration
NEXT_PUBLIC_BRAND_NAME="Far Out Media"
NEXT_PUBLIC_SITE_URL=https://yourdomain.com

# Sanity.io Credentials
NEXT_PUBLIC_SANITY_PROJECT_ID=your_sanity_project_id
NEXT_PUBLIC_SANITY_DATASET=production
NEXT_PUBLIC_SANITY_API_VERSION=2026-03-18
```

### 3. Local Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view it.

---

## ☁️ Cloudflare Pages Deployment

This project is configured out of the box to build and deploy to **Cloudflare Pages** using the modern OpenNext adapter.

### Build and Test Locally

To test compiling the Cloudflare Pages Worker and static assets locally, run:

```bash
npm run build:cf
```

This compiles your application into `.open-next/worker.js` and `.open-next/assets` ready to run on Cloudflare.

### CI/CD Deployment Settings

When setting up your project on Cloudflare Pages:

1. Connect your **GitHub** repository.
2. Select **Next.js** framework preset (or **Empty**).
3. Update the **Build Command** to:
   ```bash
   npm run build:cf
   ```
4. Update the **Destination Directory** (Output) to:
   ```text
   .open-next/assets
   ```
5. In **Settings > Environment Variables**, add your production credentials:
   - `NEXT_PUBLIC_SANITY_PROJECT_ID`
   - `NEXT_PUBLIC_SANITY_DATASET`
   - `RESEND_API_KEY`
   - `RESEND_FROM_EMAIL`
   - `CONTACT_TO_EMAIL`
   - `NEXT_PUBLIC_BRAND_NAME`
   - `NEXT_PUBLIC_SITE_URL`

---

## 📝 CMS & Customization

The project uses Sanity.io for CMS. The local studio environment is mapped to `/studio` in your browser.

- To manage schemas or configure fields, refer to `sanity.config.ts` and `src/sanity/schemaTypes`.
- To create a fresh Sanity dataset or project, run:
  ```bash
  npx sanity init
  ```
