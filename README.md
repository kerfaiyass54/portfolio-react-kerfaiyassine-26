# React Developer Portfolio

[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)](https://vite.dev/)

[![My Skills](https://skillicons.dev/icons?i=react,ts,vite,css,tailwind,materialui,git,github,githubactions,npm)](https://skillicons.dev)

A responsive, animated personal portfolio built with **React 18**, TypeScript and Vite. It introduces the developer, presents education, languages, technical skills and projects, and includes a Gemini-powered chatbot to answer visitor questions about the portfolio.

---

## ✨ Features

- **Hero and introduction:** profile summary and calls to action.
- **About section:** professional overview and education information.
- **Skills explorer:** interactive categories for programming, frameworks, databases, DevOps/cloud, AI and other tools.
- **Languages section:** language information presented with the portfolio.
- **Projects showcase:** featured repositories and technology tags.
- **Contact section:** contact information and the embedded chatbot.
- **AI chatbot:** uses Google's Gemini `gemini-2.5-flash` generation endpoint with a portfolio-specific system context.
- **Four-language interface:** English, Arabic, German and French translations managed by `LanguageContext`.
- **Motion effects:** scroll-triggered entrance transitions and hover animations.
- **Responsive layout:** adapts sections and grids for smaller screens.

## 🧠 Gemini Chatbot

The chatbot lives in `src/components/Chat.tsx`. It keeps a conversation history in React state and sends the conversation plus a structured portfolio profile to the Gemini API. The profile context contains the developer's skills, education, project summaries and languages.

Configuration expected by the component:

- `VITE_GEMINI_API_KEY` — Google AI Studio API key.

**Security:** Vite variables prefixed with `VITE_` are bundled into browser code. A Gemini key exposed this way is visible to visitors and must not be treated as a secret. For a public deployment, move the Gemini call to a protected backend/serverless endpoint, validate requests there, apply rate limits and keep the provider key in server-side secrets. The repository also contains `src/components/api/gemini.js`, a serverless-style handler, but the current Vite frontend does not configure a serverless runtime for it.

## 🏗️ Architecture

```mermaid
flowchart TD
  Visitor[Portfolio visitor] --> App[React application]
  App --> Provider[LanguageProvider]
  Provider --> Navigation[Navigation]
  Provider --> Sections[Hero / About / Languages / Skills / Projects / Contact]
  Contact --> Chat[Chat component]
  Chat --> Context[Portfolio system context + chat history]
  Context --> Gemini[Google Gemini API]
  Sections --> Motion[Motion animations + in-view triggers]
  App --> Vite[Vite development/build tooling]
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| UI framework | React 18.3, React DOM |
| Language | TypeScript |
| Build / dev server | Vite 6, React SWC plugin |
| Component primitives | Radix UI |
| UI / styling libraries | Material UI, Emotion, utility-class helpers |
| Animation | Motion |
| Charts / visualization | Recharts |
| Icons | Lucide React, React Icons |
| Interaction | React Hook Form, Embla Carousel, React Intersection Observer |
| Feedback | Sonner |
| AI | Google Gemini API, `@google/genai` dependency |
| Container | Docker, Nginx |
| CI | GitHub Actions, SonarCloud workflow |

The package manifest includes several UI dependencies and helper packages. Not every installed UI primitive is necessarily used by the current portfolio sections.

## 📁 Repository Structure

```text
portfolio-react-kerfaiyassine-26/
├── .github/workflows/ci.yml
├── src/
│   ├── components/
│   │   ├── About.tsx
│   │   ├── Chat.tsx
│   │   ├── Contact.tsx
│   │   ├── Footer.tsx
│   │   ├── Hero.tsx
│   │   ├── Languages.tsx
│   │   ├── Navigation.tsx
│   │   ├── Projects.tsx
│   │   ├── Skills.tsx
│   │   ├── api/gemini.js
│   │   ├── figma/
│   │   └── ui/                 # reusable Radix-based UI components
│   ├── contexts/LanguageContext.tsx
│   ├── assets/
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── Dockerfile
├── index.html
├── package.json
└── vite.config.ts
```

## 🚀 Getting Started

### Prerequisites

- Node.js 22 (the CI workflow uses Node 22)
- npm
- Git

### Installation

```bash
git clone https://github.com/kerfaiyass54/portfolio-react-kerfaiyassine-26.git
cd portfolio-react-kerfaiyassine-26
npm ci
```

Create a local `.env.local` file:

```env
VITE_GEMINI_API_KEY=your_google_ai_studio_key
```

This variable is suitable only for local experimentation because it is exposed to the browser bundle. Do not commit the file or deploy a production API key in the frontend.

Start the development server:

```bash
npm run dev
```

Vite prints the local URL (normally [http://localhost:5173](http://localhost:5173)).

## 🧪 Build

```bash
npm run build
```

The production assets are generated in `dist/`.

## 🐳 Docker

The Dockerfile builds the Vite app with Node and serves the static output using Nginx.

```bash
docker build -t portfolio-react-kerfaiyassine-26 .
docker run --rm -p 8080:80 portfolio-react-kerfaiyassine-26
```

Open [http://localhost:8080](http://localhost:8080).

## 🔄 CI

The workflow in `.github/workflows/ci.yml` installs dependencies and runs a SonarCloud analysis for pushes and pull requests targeting `main`. Configure SonarCloud credentials as GitHub Actions secrets. Any credential that has ever been committed directly to a workflow should be rotated and replaced with a repository secret; do not copy credentials into documentation.

The current package scripts provide `dev` and `build`; a dedicated automated test or lint script is not currently defined in the root package manifest.

## ⚙️ Customization

- Update portfolio text and project entries in the relevant components.
- Add or edit translations in `src/contexts/LanguageContext.tsx`.
- Add skill categories and values in `Skills.tsx`.
- Update chatbot facts in the portfolio context inside `Chat.tsx`.
- Keep provider credentials outside source control and, for production, outside the browser bundle.

## 🤝 Contributing

1. Create a focused branch.
2. Keep components and shared UI primitives reusable.
3. Update all four language translations when changing visible text.
4. Run `npm run build`.
5. Open a pull request with a concise summary and screenshots for UI changes.

---

**A multilingual, animated React portfolio with an integrated Gemini visitor assistant.**
