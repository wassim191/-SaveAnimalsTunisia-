<h1 align="center">SaveAnimals Tunisia 🐾</h1>

<p align="center">
  A civic tech platform connecting donors with verified animal shelters 
  and NGOs across Tunisia through transparent, campaign-based fundraising.
  <br/><br/>
  <a href="https://www.saveanimalstunisia.com">🌐 Live Website</a>
  &nbsp;•&nbsp;
  <a href="https://vimeo.com/1182315258">🎥 Platform Demo</a>
</p>

---

## 📌 Overview

SaveAnimals Tunisia is a full-stack donation and volunteer coordination platform designed to modernize and bring transparency to animal welfare fundraising in Tunisia. Rather than generic donations, the platform operates on a **campaign-based model** — shelters and NGOs create specific campaigns (vet clinic construction, emergency operations, feeding programs) and donors can track exactly where their money goes at every step.

> ⚠️ Currently in active development. Payment processing and Facebook login are pending legal/financial setup.

---

## ✨ Features

### Public Platform
- 🐕 Campaign-based donation system — targeted fundraising per shelter/NGO
- 📊 Real-time campaign progress tracking — donors follow each milestone
- 🏥 Campaign categories — vet clinic construction, emergency surgeries, feeding programs, rescue operations
- 🔍 Shelter and NGO directory with verified profiles
- 💬 Feedback and bug reporting system
- 🧠 Brainstorming and community engagement tools
- 🤝 Volunteering programs — event coordination and signup
- 🌐 Multilingual support
- 🌙 Dark/Light mode toggle

### User Accounts
- 👤 User registration, login, and profile management
- 📜 Personal donation history and campaign tracking
- 🔔 Campaign update notifications

### Shelter / NGO Dashboard
- 🏛️ Dedicated dashboard per organization
- 📋 Campaign creation and management
- 📈 Donation tracking and milestone updates
- 👥 Volunteer coordination tools

### Admin Dashboard (CMS)
- ✏️ Platform-wide content management
- 🛡️ Organization verification workflow
- 📬 Feedback and report management

---

## 🔒 Security Features

- **Row Level Security (RLS)** — Supabase PostgreSQL with hardened `is_admin()` SECURITY DEFINER
- **File upload validation** — type, extension, and size filtering on frontend and Supabase storage
- **Rate limiting** — submission throttling per IP
- **Honeypot fields** — invisible bot detection on all forms
- **Input sanitization** — all fields sanitized before processing
- **Supabase Auth** — secure multi-role authentication (user, shelter, admin)
- **Vercel geo-blocking** — edge-level access control

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, Framer Motion |
| Backend | Supabase (PostgreSQL, Auth, RLS, Storage) |
| Media | Cloudinary |
| Deployment | Vercel |
| Analytics | Vercel Analytics, Google Search Console |

---

## 🗺 Roadmap

- [ ] Payment processing integration (pending legal/financial setup)
- [ ] Facebook OAuth login
- [ ] Mobile app (Flutter)
- [ ] SMS campaign update notifications

---

## 👤 Role

Sole developer — designed, built, and deployed end-to-end by Wassim Mansour.

---

> 🔐 *Source code is confidential. Live platform available at [saveanimalstunisia.com](https://www.saveanimalstunisia.com)*
