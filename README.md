<div align="center">

# ChatSupport AI

**Embed an AI customer-support assistant on any website with a single script tag.**
Business owners add their policies and FAQs once, and Gemini answers customer questions using only that information.

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![ScaleKit](https://img.shields.io/badge/ScaleKit-Auth-0A66C2?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Gemini_AI-8E75B2?style=for-the-badge&logo=google&logoColor=white)

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit-0A66C2?style=for-the-badge)](https://chat-support-ai-tr.vercel.app/)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [High Level Design](#high-level-design)
- [How It Works](#how-it-works)
- [Screenshots](#screenshots)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Embedding the Chat Widget](#embedding-the-chat-widget)
- [API Reference](#api-reference)
- [Data Model](#data-model)
- [AI Behavior](#ai-behavior)
- [Authentication and Route Protection](#authentication-and-route-protection)
- [Deployment](#deployment)
- [Contributing](#contributing)

---

## Overview

**ChatSupport AI** is a full-stack Next.js app that lets a business add an AI support chatbot to its website without building any AI infrastructure itself.

1. The business owner signs in and enters their **business name, support email, and a knowledge base** (refund policy, delivery times, support hours, and so on).
2. The dashboard generates a **one-line embed script** that contains the owner's ID.
3. Once the script is on a website, visitors see a floating chat button. Their questions are sent to Gemini together with the saved business knowledge, and the model answers **strictly from that knowledge**.

If the answer isn't in the knowledge base, the bot falls back to a fixed reply (`Please contact support.`) instead of inventing policies or prices.

---

## Features

| Feature | Details |
| --- | --- |
| Secure sign-in | OAuth/SSO login through ScaleKit, with an `httpOnly` access-token cookie |
| Business knowledge management | Dashboard form for business name, support email, and a free-text knowledge base |
| Grounded AI answers | Gemini replies using only the saved business information, with a strict fallback rule |
| One-line embed | A single `<script>` tag adds a floating chat widget to any site |
| Framework-free widget | `chatbot.js` is plain JavaScript with inline styles, so it works on any site without extra dependencies |
| Live preview | The Embed page shows a mock website with the widget and a copy-to-clipboard button |
| Protected dashboard | Unauthenticated visitors are redirected away from `/dashboard` |
| Responsive UI | Home, dashboard, and embed pages work on desktop and mobile, with Motion animations |

---

## Tech Stack

| Technology | Purpose |
| --- | --- |
| [Next.js 16](https://nextjs.org/) (App Router) | Full-stack framework: pages, API routes, and request proxy |
| [React 19](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/) | UI and type safety |
| [Tailwind CSS 4](https://tailwindcss.com/) | Styling |
| [Motion](https://motion.dev/) | UI animations |
| [Axios](https://axios-http.com/) | Client-side HTTP requests |
| [MongoDB](https://www.mongodb.com/) + [Mongoose 9](https://mongoosejs.com/) | Storage for business settings |
| [ScaleKit](https://www.scalekit.com/) (`@scalekit-sdk/node`) | OAuth and SSO authentication |
| [Google Gemini](https://ai.google.dev/) (`@google/genai`, model `gemini-2.5-flash`) | Response generation |

---

## High Level Design

<div align="center">
<kbd>
<img
  width="6572"
  height="2493"
  alt="ChatSupport AI high level design diagram"
  src="https://github.com/user-attachments/assets/61195892-4a2d-479d-95b7-56618b2f695f"
  style="border-radius: 10px; max-width: 100%;"
/>
</kbd>
</div>

---

## How It Works

### Owner setup flow

```mermaid
flowchart LR
    A[Owner clicks Login] --> B[ScaleKit login]
    B --> C[Callback sets access_token cookie]
    C --> D[Dashboard]
    D --> E[Save business name,<br/>email and knowledge]
    E --> F[(MongoDB<br/>Settings)]
    D --> G[Embed page]
    G --> H[Copy script tag<br/>with data-owner-id]
    H --> I[Paste into website]
```

### Customer chat flow

```mermaid
sequenceDiagram
    participant V as Visitor's browser
    participant W as chatbot.js widget
    participant API as POST /api/chat
    participant DB as MongoDB
    participant G as Gemini

    V->>W: Opens page with the script tag
    W->>V: Renders floating chat button
    V->>W: Types a question
    W->>API: { ownerId, message }
    API->>DB: Find Settings by ownerId
    DB-->>API: businessName, supportEmail, knowledge
    API->>G: Prompt = rules + business info + question
    G-->>API: Generated answer
    API-->>W: JSON string (with CORS headers)
    W-->>V: Shows the reply in the chat window
```

---

## Screenshots

### Home

<table>
<tr>
<td align="center"><b>Desktop</b></td>
<td align="center"><b>Mobile</b></td>
</tr>
<tr>
<td align="center">
<img width="700" alt="Home page desktop preview" src="https://github.com/user-attachments/assets/037c9183-91ff-4f0e-8c94-0543437d9d6e" />
</td>
<td align="center">
<img width="260" alt="Home page mobile preview" src="https://github.com/user-attachments/assets/f6bbe8c6-b76d-407a-b331-bae4f2f714db" />
</td>
</tr>
</table>

### Dashboard

Where owners manage their business details and knowledge base.

<table>
<tr>
<td align="center"><b>Desktop</b></td>
<td align="center"><b>Mobile</b></td>
</tr>
<tr>
<td align="center">
<img width="700" alt="Dashboard page desktop preview" src="https://github.com/user-attachments/assets/0d835c20-a11b-4b3d-b5a5-3dd2190c4f2a" />
</td>
<td align="center">
<img width="260" alt="Dashboard page mobile preview" src="https://github.com/user-attachments/assets/e258fd64-133c-47bc-b2b6-1384be2cb4b0" />
</td>
</tr>
</table>

### Embed page

Shows the ready-to-copy script tag and a live preview of the widget.

<table>
<tr>
<td align="center"><b>Desktop</b></td>
<td align="center"><b>Mobile</b></td>
</tr>
<tr>
<td align="center">
<img width="700" alt="Embed page desktop preview" src="https://github.com/user-attachments/assets/a751bc17-a94a-46b7-b165-d080b808b32f" />
</td>
<td align="center">
<img width="260" alt="Embed page mobile preview" src="https://github.com/user-attachments/assets/0bf97fac-f199-4cf2-b37f-5c7b5247d1ee" />
</td>
</tr>
</table>

---

## Project Structure

```bash
.
├── public/
│   └── chatbot.js                  # Embeddable chat widget (vanilla JS)
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── auth/
│   │   │   │   ├── login/route.ts      # Redirect to ScaleKit
│   │   │   │   ├── callback/route.ts   # Exchange code, set cookie
│   │   │   │   └── logout/route.ts     # Clear cookie
│   │   │   ├── chat/route.ts           # Gemini chat endpoint (+ CORS)
│   │   │   └── settings/
│   │   │       ├── route.ts            # Create / update settings
│   │   │       └── get/route.ts        # Fetch settings by ownerId
│   │   ├── dashboard/page.tsx      # Settings page (protected)
│   │   ├── embed/page.tsx          # Embed code + live preview
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx                # Landing page
│   ├── components/
│   │   ├── HomeClient.tsx
│   │   ├── DashboardClient.tsx
│   │   └── EmbedClient.tsx
│   ├── lib/
│   │   ├── db.ts                   # Cached MongoDB connection
│   │   ├── getSession.ts           # Validates the access-token cookie
│   │   └── scalekit.ts             # ScaleKit client
│   ├── model/
│   │   └── settings.model.ts       # Mongoose Settings model
│   ├── proxy.ts                    # Protects /dashboard
│   └── types.d.ts                  # Global type for the DB cache
├── next.config.ts
├── tsconfig.json
└── package.json
```

---

## Getting Started

### Prerequisites

- **Node.js 20.9 or later** (required by Next.js 16)
- A **MongoDB** database, either local or on [MongoDB Atlas](https://www.mongodb.com/atlas)
- A **ScaleKit** account with an application configured
- A **Gemini API key** from [Google AI Studio](https://aistudio.google.com/app/apikey)

### 1. Clone and install

```bash
git clone https://github.com/<your-username>/ChatSupport-AI.git
cd ChatSupport-AI
npm install
```

### 2. Configure environment variables

Create a `.env.local` file in the project root (see [Environment Variables](#environment-variables)).

### 3. Configure ScaleKit

In your ScaleKit dashboard, register this redirect URL for your app:

```
http://localhost:3000/api/auth/callback
```

Add your production URL's `/api/auth/callback` as well when you deploy.

### 4. Run the app

```bash
npm run dev
```

### Local URLs

| URL | Page |
| --- | --- |
| `http://localhost:3000` | Home |
| `http://localhost:3000/dashboard` | Dashboard (login required) |
| `http://localhost:3000/embed` | Embed code and live preview |

### Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Run the production build |
| `npm run lint` | Run ESLint |

---

## Environment Variables

Create `.env.local` in the project root:

```env
# ScaleKit (authentication)
SCALEKIT_ENVIRONMENT_URL=https://your-env.scalekit.com
SCALEKIT_CLIENT_ID=your_client_id
SCALEKIT_CLIENT_SECRET=your_client_secret

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Database
MONGODB_URL=mongodb+srv://<user>:<password>@<cluster>/<db-name>

# Gemini
GEMINI_API_KEY=your_gemini_api_key
```

| Variable | Required | Purpose |
| --- | :---: | --- |
| `SCALEKIT_ENVIRONMENT_URL` | Yes | Your ScaleKit environment URL |
| `SCALEKIT_CLIENT_ID` | Yes | ScaleKit client ID |
| `SCALEKIT_CLIENT_SECRET` | Yes | ScaleKit client secret |
| `NEXT_PUBLIC_APP_URL` | Yes | Public base URL of the app, **without a trailing slash**. Used for OAuth redirects and for the embed script's `src` |
| `MONGODB_URL` | Yes | MongoDB connection string |
| `GEMINI_API_KEY` | Yes | Google Gemini API key |

> Never commit `.env.local`. Keep secrets out of the repository.

---

## Embedding the Chat Widget

After saving your settings, open the **Embed** page from the dashboard. It generates a snippet like this, with your own owner ID filled in:

```html
<script
  src="https://your-app-domain.com/chatbot.js"
  data-owner-id="YOUR_OWNER_ID"
></script>
```

Paste it just before the closing `</body>` tag of your website, then reload the page. A floating chat button appears in the bottom-right corner.

**What the widget does**

- Injects a round chat button and a 320 x 420 chat window using inline styles, so it won't clash with your site's CSS.
- Reads the owner ID from the script's `data-owner-id` attribute.
- Sends each message to `POST /api/chat` and shows a "Typing..." indicator while waiting.

> **Note for local testing:** `public/chatbot.js` has the production API URL hardcoded in its `api_url` constant. To test the widget against your local server, change that value to `http://localhost:3000/api/chat`.

---

## API Reference

| Method | Endpoint | Description | Auth |
| --- | --- | --- | :---: |
| `GET` | `/api/auth/login` | Redirects to the ScaleKit login page | No |
| `GET` | `/api/auth/callback` | Exchanges the OAuth `code` for tokens, sets the `access_token` cookie, and redirects home | No |
| `GET` | `/api/auth/logout` | Deletes the `access_token` cookie and redirects home | No |
| `POST` | `/api/chat` | Generates an AI reply for a customer message | No (identified by `ownerId`) |
| `OPTIONS` | `/api/chat` | CORS preflight for the chat endpoint | No |
| `POST` | `/api/settings` | Creates or updates (upsert) business settings | See [limitations](#known-limitations-and-roadmap) |
| `POST` | `/api/settings/get` | Returns business settings for an `ownerId` | See [limitations](#known-limitations-and-roadmap) |

### `POST /api/chat`

CORS is open (`Access-Control-Allow-Origin: *`) so the widget can call it from any website.

**Request**

```json
{
  "ownerId": "usr_123456",
  "message": "What is your refund policy?"
}
```

**Response `200`**: a JSON string containing the reply

```json
"We offer a 7-day return policy."
```

**Errors**

| Status | Body | Cause |
| --- | --- | --- |
| `400` | `{ "message": "message and owner id is required" }` | Missing `message` or `ownerId` |
| `400` | `{ "message": "chat bot is not configured yet" }` | No settings saved for that owner |
| `500` | `{ "message": "chat error ..." }` | Gemini or server error |

### `POST /api/settings`

```json
{
  "ownerId": "usr_123456",
  "businessName": "Acme Store",
  "supportEmail": "help@acme.com",
  "knowledge": "Refund policy: 7 days.\nDelivery: 3-5 working days.\nCash on delivery available."
}
```

Returns the saved settings document. `ownerId` is required (`400` otherwise).

### `POST /api/settings/get`

```json
{ "ownerId": "usr_123456" }
```

Returns the settings document, or `null` if none exists yet.

---

## Data Model

A single collection, **Settings**, with one document per business owner.

| Field | Type | Required | Notes |
| --- | --- | :---: | --- |
| `ownerId` | String | Yes | Unique ScaleKit user ID (unique index) |
| `businessName` | String | No | Shown to the AI so it can greet customers by name |
| `supportEmail` | String | No | Contact email included in the AI's context |
| `knowledge` | String | No | Free-text knowledge base the AI answers from |
| `createdAt` | Date | Auto | Added by Mongoose timestamps |
| `updatedAt` | Date | Auto | Added by Mongoose timestamps |

---

## AI Behavior

The chat route (`src/app/api/chat/route.ts`) builds a single prompt for **`gemini-2.5-flash`** that contains:

1. **Rules** for the assistant
   - Answer using only the provided business information
   - Don't use outside knowledge, guess missing details, or invent policies, pricing, or guarantees
   - Keep replies clear, polite, and concise
   - Answer only the supported part when the information is partial
   - Reply to plain greetings with a friendly hello that includes the company name
2. **A fixed fallback**: if the question can't be answered from the knowledge base, the model must reply exactly with `Please contact support.`
3. **Business information**: business name, support email, and the knowledge base
4. **The customer's question**

Each request is **stateless**: only the latest message is sent, so the bot has no memory of earlier turns in the conversation.

**Tips for a good knowledge base**

- Use short, factual lines (policies, timings, prices, contact methods).
- Put one topic per line or bullet.
- Include the details customers ask about most: refunds, shipping, payment methods, support hours.

---

## Authentication and Route Protection

- **Login:** `/api/auth/login` redirects to ScaleKit. After sign-in, `/api/auth/callback` exchanges the code for an access token and stores it in an `httpOnly`, `secure` cookie named `access_token`.
- **Session check:** `getSession()` reads the cookie, validates the token with ScaleKit, and loads the user.
- **Route protection:** `src/proxy.ts` (Next.js 16's replacement for `middleware.ts`) runs on `/dashboard/:path*` and redirects visitors without a valid session to the home page.
- **Owner ID:** the logged-in user's ScaleKit ID is the `ownerId` used to store settings and to identify the business in the embed script.
- **Logout:** `/api/auth/logout` deletes the cookie.

---

## Deployment

The app is designed for [Vercel](https://vercel.com/), but any host that supports Next.js works.

1. Push the repository to GitHub and import it into Vercel.
2. Add all [environment variables](#environment-variables) in the project settings. Set `NEXT_PUBLIC_APP_URL` to your production URL.
3. In ScaleKit, add `https://<your-domain>/api/auth/callback` to the allowed redirect URLs.
4. In `public/chatbot.js`, make sure `api_url` points to your deployed `/api/chat` endpoint.
5. If you use MongoDB Atlas, allow your host's IPs in Network Access (Vercel uses dynamic IPs, so many projects allow `0.0.0.0/0` and rely on a strong database password).
6. Deploy.

---

## Contributing

Contributions, issues, and feature requests are welcome.

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

<div align="center">

If this project helped you, consider giving it a star on GitHub.

</div>
