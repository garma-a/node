# Node.js Learning Repository

This repository is a practical learning workspace built while studying backend and full-stack development with Node.js and TypeScript. It includes multiple standalone subprojects that cover API design, authentication patterns, Express fundamentals, real-time communication, and full-stack CRUD workflows.

<img src="NodejsBook.avif" alt="Node.js learning reference" />

## Highlights

- Hands-on API design project with Prisma and PostgreSQL
- JWT authentication flows in Express
- Better Auth + Next.js + Drizzle exploration
- Real-time channel-based messaging with WebSockets
- Full-stack movie CRUD app (React + Express + MongoDB)
- Focused exercises for Node core concepts and module systems

## Backend-Focused Learning Outcomes

- authentication and session strategies (JWT, cookies, Better Auth)
- API layering with routers, middleware, and controller modules
- data modeling in both relational and document databases
- real-time communication patterns with WebSockets
- local deployment and containerized service orchestration

## Repository Structure

- `api_Design/` - typed Express API with Prisma models (`User`, `Product`, `Update`, `UpdatePoint`)
- `Authentication/backend/` - JWT auth and protected user routes with MongoDB
- `auhtentication_PRO/` - Next.js authentication experiment using Better Auth + Drizzle + PostgreSQL
- `Express/` - Express fundamentals and request/response references
- `FullStackApp/` - full-stack movie management app (frontend + backend + Docker Compose)
- `web_sockets/` - WebSocket server with channel-based broadcasting
- `Ch1And2/`, `Ch5/`, `NodeModuleSystem/`, `play_with_Node/` - language/runtime practice and algorithms

## Additional Notable Projects

- `Authentication/backend/` focuses on JWT auth and protected Express routes.
- `api_Design/` implements cookie-based auth plus product/update domain APIs.
- `web_sockets/` demonstrates channel-based real-time broadcasting with HTTP fallback publish.

## Included READMEs

Detailed docs are available in:

- `Express/README.md`
- `auhtentication_PRO/README.md`
- `FullStackApp/frontend/README.md`

## Getting Started

This is a multi-project workspace. Run each subproject independently from its own folder.

General workflow:

```bash
cd <subproject-folder>
npm install
npm run dev
```

Example:

```bash
cd api_Design
npm install
npm run dev
```

## Notes

- Each folder is intentionally isolated to experiment with a specific concept.
- Some projects are production-oriented prototypes, while others are learning sandboxes.
- Keep environment variables local to each subproject and avoid committing secrets.

## Recruiter Context

If you are reviewing this repository for backend roles, start with:

1. `api_Design/`
2. `Authentication/backend/`
3. `web_sockets/`
4. `auhtentication_PRO/`


