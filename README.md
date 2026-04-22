<div align="center">
  <h1>Hi, I'm Khaled</h1>
  <h3>Software Engineer | Frontend Architecture & End-to-End Type Safety</h3>
  <p>Building purposeful, maintainable systems through rigorous static typing and intentional design.</p>
  
  <a href="https://www.linkedin.com/in/khaled-elmorsy"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:khaled.mg.a@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</div>

---

## 🧠 Engineering Philosophy

I specialize in the space where the frontend meets the backend. I don't just build UI, I design predictable, type-safe ecosystems that eliminate runtime errors and dramatically improve Developer Experience (DX). 

* **Contract-Driven Development:** I leverage advanced TypeScript (recursive mapped types, contravariance, generic constraints) and tools like Zod to create shared, E2E type-safe boundaries between client and server.
* **State & Architecture:** I prioritize localized, granular state management, flattened tree-traversals, and intentional framework-agnostic architectural patterns over monolithic global stores.
* **Engineering Standards:** I am a strong advocate for a clean Git history (rebase-squash workflows, conventional commits), deterministic testing environments (ephemeral Docker containers), and rigorous PR code-quality reviews.

---

## 🛠️ Open Source Core Contributor: Jest (`jestjs/jest`)
*Jest is a deeply entrenched JavaScript testing framework with over 45,000+ stars. I have contributed directly to the core engine to resolve edge cases and support modern JS standards.*

* [**#14297:**](https://github.com/jestjs/jest/pull/14297) Implemented `node:` URL import mocking to enable native support for projects utilizing modern Node module standards.
* [**#14894:**](https://github.com/jestjs/jest/pull/14894) Resolved a recursive stack-overflow in `toMatchObject()` for circular data, drastically improving deep-object match reliability.
* [**#14313:**](https://github.com/jestjs/jest/pull/14313) Resolved deep-engine edge cases in `test.failing` with snapshot matchers to eliminate unstable test behavior.

---

## 🏗️ Featured Engineering Ecosystems

I build projects to demonstrate enterprise-grade architectural patterns. Feel free to explore the codebases below to see my approach to E2E type safety, raw SQL optimization, and real-time event synchronization.

### 📝 The Blogfolio Ecosystem
A fully decoupled Content Management System demonstrating extreme type-safety boundaries and composable validation.
* 📦 **[Blogfolio Types (Shared Package):](https://github.com/KhaledElmorsy/blogfolio-types)** The SSoT of the ecosystem. Features a custom `uniqueIDTree` compiler that statically analyzes an entire application error dictionary at compile-time to prevent duplicate codes.
* 💻 **[Blogfolio Client (React FE):](https://github.com/KhaledElmorsy/blogfolio-client)** Features a custom `useRefinedState` hook that binds Zod schemas directly to React state for UI-localized, type-safe validation without heavy form libraries.
* 🚀 **[Blogfolio Server (Node BE):](https://github.com/KhaledElmorsy/blogfolio-server)** Ditches heavy ORMs for `PgTyped`, generating strict TypeScript interfaces directly from highly optimized, raw PostgreSQL `.sql` files.

### 💬 NextChat Architecture
* ⚡ **[Real-Time Messaging Desktop App:](https://github.com/KhaledElmorsy/next-chat-app)** Built with Next.js 14, this app tackles complex real-time states using Pusher WebSockets, debounced typing-indicator event triggers, and a hybrid cache-invalidation strategy using Server Actions. Features deterministic DB integration testing via custom programmatic Docker orchestration.

---

## 🏆 Career Highlights & Milestones
* **Fast-Tracked to Senior Frontend Engineer** within 15 months by establishing code-quality standards and bridging the collaborative gap between UI and Backend teams.
* **Two-Time Innovation Award Winner** (out of 20+ competing teams). Engineered a cross-stack React portal workflow. Directed a strike team to ship a feature-rich, FLIP-animated Lit RCS mobile preview simulator in a single sprint, utilizing a composed recursive type system and reduced dev time by ~65%.

---

## ⚙️ Technical Arsenal

| Domain | Technologies |
| :--- | :--- |
| **Languages** | TypeScript (Advanced), JavaScript (ES6+), SQL, HTML5, CSS3, SASS, Bash |
| **Frontend Architecture** | React 18, Next.js 14, Web Components, Lit, Tailwind CSS, Material UI |
| **Backend & Real-Time** | Node.js, Express, PostgreSQL, WebSockets, Pusher, NextAuth.js |
| **Type Safety & Data** | Zod, PgTyped, React Hook Form |
| **Testing & Infra** | Jest, Vitest, Docker, GitHub Actions, CI/CD, Ephemeral Containers |
