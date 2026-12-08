# Konstantinos Theodoridis

**Electrical & Computer Engineering | Full-Stack Development | AI Integration & Business Automation**

Based in Greece, I build full-stack software around practical problems: tracking sales opportunities, preventing conflicting appointments, and keeping conversations and calls in one place. I focus on clear API and database boundaries, access control, and automated tests. I document how each project runs and where its limits are so another engineer can evaluate it and make changes.

![TypeScript, PostgreSQL, WebRTC](assets/technology-badges.svg)

## Featured projects

### SalesPilot AI

**AI-Powered Sales CRM & Business Automation Platform**

A portfolio CRM for managing leads, tracking deals through a sales pipeline, and organizing follow-ups. Its AI provider interface supports lead scoring and a sales assistant for drafting messages and suggesting next actions. PostgreSQL stores CRM activity for business analytics. Role-based access scopes records to the appropriate users, and automated tests cover business rules and browser workflows.

The demo uses a **mock AI provider** and labels its responses as simulated. The OpenAI integration is implemented and tested with mocked HTTP responses. Live execution with a valid API key has yet to be verified.

**Stack:** Next.js, React, TypeScript, PostgreSQL, Drizzle ORM, OpenAI SDK, Vitest, Playwright.

[Repository](https://github.com/kostasmariostheodoridis/salespilot-ai) · [Technical documentation](https://github.com/kostasmariostheodoridis/salespilot-ai/blob/main/docs/ARCHITECTURE.md) · [Screenshots](https://github.com/kostasmariostheodoridis/salespilot-ai/tree/main/docs/screenshots)

### SentinelSOC

**SentinelSOC — Defensive Cybersecurity & Security Operations Platform**

A full-stack defensive cybersecurity platform featuring normalized log ingestion, rule-based threat detection, security alert correlation, incident investigation, role-based access control, and AI-assisted security analysis.

The AI demo uses simulated responses. Live OpenAI integration remains unverified.

**Stack:** Python, FastAPI, SQLAlchemy, PostgreSQL, React, TypeScript, Docker, Pytest, Playwright.

[Repository](https://github.com/kostasmariostheodoridis/sentinelsoc) · [Technical documentation](https://github.com/kostasmariostheodoridis/sentinelsoc/blob/main/docs/ARCHITECTURE.md) · [Screenshots](https://github.com/kostasmariostheodoridis/sentinelsoc/tree/main/docs/screenshots)

### Barbershop

**Full-Stack Appointment Scheduling & Business Management Platform**

A booking and operations workspace for a single barbershop. Transactional scheduling and a PostgreSQL exclusion constraint prevent overlapping appointments. Server-Sent Events synchronize the owner’s calendar. Role-based access separates customer, employee, and owner workflows, and a background worker queues appointment notifications. Real PostgreSQL integration tests exercise booking and concurrency behavior.

**Stack:** Next.js, React, TypeScript, Fastify, PostgreSQL, Drizzle ORM, Vitest, Docker Compose.

[Repository](https://github.com/kostasmariostheodoridis/barbershop) · [Technical documentation](https://github.com/kostasmariostheodoridis/barbershop/blob/main/docs/architecture.md) · [Screenshots](https://github.com/kostasmariostheodoridis/barbershop/tree/main/docs/screenshots)

### OurCall

**Full-Stack Real-Time Communication Platform**

A browser-based workspace for one-to-one and group audio and video calls, screen sharing, real-time messaging, and shared spaces. WebRTC carries media, Socket.IO handles signaling and live events, and the React Progressive Web App includes a service worker and an offline fallback.

**Stack:** JavaScript, React, Vite, Node.js, Express, Socket.IO, WebRTC, SQLite.

[Repository](https://github.com/kostasmariostheodoridis/ourcall) · [Technical documentation](https://github.com/kostasmariostheodoridis/ourcall/blob/main/docs/ARCHITECTURE.md) · [Screenshots](https://github.com/kostasmariostheodoridis/ourcall/tree/main/docs/screenshots)

## Technical skills

- **Languages:** JavaScript, TypeScript, Python, SQL
- **Frontend:** React, Next.js, Tailwind CSS
- **Backend:** Node.js, Express, Fastify, FastAPI, Pydantic, REST APIs
- **Databases:** PostgreSQL, SQLite, Drizzle ORM, SQLAlchemy, Alembic
- **AI and automation:** OpenAI SDK, provider abstraction, structured outputs, Zod validation, workflow automation
- **Defensive cybersecurity:** Security monitoring, log analysis, rule-based detection, incident management
- **Real-time systems:** WebRTC, Socket.IO, Server-Sent Events
- **Testing:** Vitest, Pytest, Playwright, integration and end-to-end testing
- **Infrastructure:** Docker, Docker Compose, Git, GitHub Actions, Linux

## Engineering approach

I start with the workflow and the costly failure cases, such as a double booking or cross-account access. I use database constraints and server-side authorization where the rules must hold, then exercise the main paths with automated tests. I document setup, architectural decisions, and known limitations. I use AI-assisted development to explore and implement ideas, with testing and human review guiding what is ready to ship.

## Contact

I’m open to conversations about full-stack engineering, AI integration, and business automation. You can find my work and public activity on [GitHub](https://github.com/kostasmariostheodoridis).
