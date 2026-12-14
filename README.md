<div align="center">

# Atunde Toheeb Ayomide — Portfolio

**Full-Stack Software Developer · IT Support Specialist · Python & JavaScript Developer · Cybersecurity Learner**

Built from the ground up to feel like the portfolio of a senior engineer — glassmorphism, smooth motion, a dual dark/light theme, and a "systems console" visual identity that ties software, IT support, and security together.

[Live Demo](https://atunde-portfolio-web.vercel.app/) · [GitHub](https://github.com/ceezign)

</div>

---

## ✨ Features

- **Personal brand-first hero** — animated role-title typing effect, a live "status console" widget, and clear calls to action
- **Dark / light mode** — instant toggle, no flash of unstyled content
- **Every section a real recruiter looks for** — About, Skills (categorized, animated progress bars), Experience & Education timelines, filterable Projects grid, Services, Certifications, animated stat counters, GitHub activity, Blog, Testimonials, Resume, and a working Contact form
- **Real, working contact form** — backed by a Next.js API route + [Resend](https://resend.com), with server-side validation, a spam honeypot, and basic rate limiting
- **Scroll-reveal animations** throughout, powered by Framer Motion
- **Fully responsive** — desktop, tablet, and mobile
- **Type-safe & modular** — every section is its own component, all content lives in one typed data file

## 🛠 Tech Stack

| Layer | Choice |
|---|---|
| Framework | [Next.js 14](https://nextjs.org/) (App Router) |
| Language | [TypeScript](https://www.typescriptlang.org/) |
| UI | [React 18](https://react.dev/) |
| Styling | [Tailwind CSS](https://tailwindcss.com/) |
| Animation | [Framer Motion](https://www.framer.com/motion/) |
| Icons | [Lucide](https://lucide.dev/) |
| Fonts | Space Grotesk, Inter, JetBrains Mono — self-hosted via [Fontsource](https://fontsource.org/) |
| Contact form backend | [Resend](https://resend.com) via a Next.js Route Handler |

## 🚀 Getting Started

```bash
git clone https://github.com/ceezign/your-repo-name.git
cd your-repo-name
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## 📁 Project Structure

```
app/
  layout.tsx          Root layout, fonts, page metadata
  page.tsx             Assembles every section in order
  globals.css           Design tokens (CSS variables) + Tailwind base
  api/contact/route.ts   Backend route that sends contact form emails via Resend
components/            One component per section (Hero, About, Skills, Projects, ...)
  ThemeProvider.tsx     Dark/light theme context
  Reveal.tsx             Scroll-reveal animation wrapper
  Icon.tsx                Dynamic Lucide icon resolver
hooks/
  useTypingEffect.ts    Hero role-title typing animation
  useCountUp.ts          Animated stat counters
lib/
  data.ts               ⭐ All editable content — name, skills, experience,
                          projects, certifications, testimonials, etc.
  types.ts               Shared TypeScript types
public/
  images/profile.jpg    Profile photo
  resume/                Downloadable resume PDF
```

**To update any content on the site** — your name, skills, jobs, projects, whatever — almost everything lives in **`lib/data.ts`**. Change it there and the whole site updates.

## ✉️ Setting Up the Contact Form

The contact form sends real emails through your own backend route (`app/api/contact/route.ts`) using [Resend](https://resend.com).

1. Sign up free at [resend.com](https://resend.com) — 100 emails/day free, no card required.
2. Create an **API key** in the dashboard (`re_xxxxxxxxxx`).
3. Copy the env template:
   ```bash
   cp .env.local.example .env.local
   ```
4. Add your key:
   ```
   RESEND_API_KEY=re_xxxxxxxxxx
   ```
5. Restart `npm run dev`.

This works immediately using Resend's shared sandbox sender — but it can only deliver **to the email address you signed up to Resend with**. Sign up with the same address as your `CONTACT_TO_EMAIL` (defaults to `atundetoheeb1@gmail.com`) and it'll just work.

> ⚠️ **Don't** set `CONTACT_FROM_EMAIL` to a personal address like Gmail — Resend requires the *sending* domain to be one you've verified you own, and nobody can verify `gmail.com`. Leave it unset unless you've verified your own domain at [resend.com/domains](https://resend.com/domains).

Built-in protections: server-side validation, a hidden honeypot field for bots, and a small in-memory rate limit (5 submissions per IP per 10 minutes).

## 🌐 Deployment

Deployed on [Vercel](https://vercel.com) — built by the Next.js team, so it's zero-config and fully supports the API route this project needs.

1. Push this repo to GitHub.
2. Import it at [vercel.com/new](https://vercel.com/new).
3. Add environment variables before deploying: `RESEND_API_KEY` (and optionally `CONTACT_TO_EMAIL`, `CONTACT_FROM_EMAIL`).
4. Click **Deploy**. Every future push to `main` redeploys automatically.

## 📋 To-Do / Personalize Before Sharing

- [ ] Swap the preview screenshot above once deployed
- [ ] Add real testimonials (great source: Fiverr/Upwork 5-star reviews)
- [ ] Add real blog posts, or remove the Blog section
- [ ] Add live demo links for projects that are deployed
- [ ] Verify a custom domain in Resend if you want mail sent from your own domain
- [ ] Update the `[Live Demo](#)` link at the top of this file once deployed

🔗 Project live on Railway: [Atunde_Poerfolio](https://atunde-portfolio-web.vercel.app/)

## 👨‍💻 Author

Atunde Toheeb Ayomide (Jiggy)  
📍 Lagos, Nigeria  
📧 [atundetoheeb1@gmail.com](mailto:atundetoheeb1@gmail.com)  
🔗 [GitHub](https://github.com/ceezign) | [LinkedIn](https://www.linkedin.com/in/atunde-toheeb-551826313)
💼 [Website](https://atunde-portfolio-web.vercel.app/)
---

## 📄 License

MIT — free to use, modify, and share.
