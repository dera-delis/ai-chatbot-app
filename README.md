# 💬 **AI Chat Frontend**

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-12-black?logo=framer&logoColor=white)](https://www.framer.com/motion/)
[![Axios](https://img.shields.io/badge/Axios-1.13-5A29E4?logo=axios&logoColor=white)](https://axios-http.com/)
[![Status](https://img.shields.io/badge/Status-Live%20Production-brightgreen)](https://ai-chatbot-app-three.vercel.app/)
[![Live App](https://img.shields.io/badge/Live%20App-Vercel-black?style=for-the-badge&logo=vercel&logoColor=white)](https://ai-chatbot-app-three.vercel.app/)

A calm, premium chat interface that consumes the **AI Chatbot API**. Built to feel like a modern 2025/2026 product—clean, focused, and fast.

> ✨ **Minimal UI** · 🧠 **Conversation Memory** · 🔐 **JWT Auth** · 🎞️ **Subtle Motion**

**Live App:**  
[![Open App](https://img.shields.io/badge/Open%20App-Live%20Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://ai-chatbot-app-three.vercel.app/)

**API ([ai-chatbot-api](https://github.com/dera-delis/ai-chatbot-api)):**  
[![Open API](https://img.shields.io/badge/Open%20API-Live%20Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://ai-chatbot-api-taupe.vercel.app)

---

## 📌 **Table of Contents**
- [✨ Overview](#-overview)
- [🏗️ Architecture](#️-architecture)
- [🎨 Design System](#-design-system)
- [✅ Features](#-features)
- [⚙️ Environment](#️-environment)
- [🚀 Development](#-development)
- [📦 Production](#-production)
- [🚀 Deployment & Workflow](#-deployment--workflow)

---

## ✨ **Overview**
This frontend delivers a premium AI chat experience: sidebar navigation, history-aware sessions, and a focused chat surface. Designed for clarity, not clutter.

---

## 🏗️ **Architecture**
- `app/lib/api.ts`: Axios API client
- `app/lib/auth-context.tsx`: Auth state + login/signup/logout
- `app/lib/chat-context.tsx`: Chat state + history/send
- `app/components/`: Chat shell UI components
- `app/login`, `app/signup`, `app/chat`: App Router pages

---

## 🎨 **Design System**
- Monochrome base with soft accents
- Spacious typography and rhythm
- Subtle motion (Framer Motion)
- Focus-first layout inspired by modern AI products (ChatGPT, Linear, Arc)

---

## ✅ **Features**
- JWT-based authentication flow
- Protected `/chat` route with conversation history
- Pinned sidebar with new chat + logout
- Optimistic message rendering + typing indicator
- ChatGPT-like scroll-to-bottom behavior

---

## ⚙️ **Environment**
Create `.env.local`:
```env
NEXT_PUBLIC_API_URL=https://ai-chatbot-api-taupe.vercel.app
```

---

## 🚀 **Development**
```bash
npm run dev
```

---

## 📦 **Production**
```bash
npm run build
npm run start
```

---

## 🚀 **Deployment & Workflow**
This repository is connected directly to **Vercel** via the GitHub integration (`dera-delis/ai-chatbot-app` → `victor-delis-projects/ai-chatbot-app`):

1. **Automatic Production Deploys**: Every push to `main` automatically triggers a production build and deployment on Vercel (`https://ai-chatbot-app-three.vercel.app/`).
2. **Preview Deploys**: Pull requests and non-`main` branches automatically generate isolated Vercel preview URLs.
3. **Environment Variables**: Configure `NEXT_PUBLIC_API_URL` in the Vercel project settings (Production, Preview, Development) to point to your API host.
4. **Manual CLI Deploy (optional)**:
   ```bash
   vercel link --project ai-chatbot-app
   vercel --prod
   ```
