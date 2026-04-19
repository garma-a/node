# FullStackApp Frontend

React + Vite frontend for the FullStackApp movie management project. The UI communicates with the Express backend to list, search, add, update, and delete movie records.

## Features

- Home view with movie list
- Search by title
- Add new movie entries
- Delete movie entries
- Client-side routing with React Router

## Stack

- React 19
- Vite 6
- TypeScript
- React Router
- Tailwind CSS

## Related Backend

This frontend depends on the backend in:

- `../backend`

The UI fetches data from endpoints served on `http://localhost:8080`.

Backend API operations used by this UI:

- `GET /getAllMovies`
- `GET /GetAllMoviesByTitle?title=...`
- `POST /sendmovie`
- `DELETE /deleteMovie?by=title&title=...`

## Run Locally

### 1) Install dependencies

```bash
npm install
```

### 2) Start frontend

```bash
npm run dev
```

### 3) Make sure backend API is reachable on `http://localhost:8080`

Recommended: use the Docker workflow below from `FullStackApp/` to run frontend, backend, and MongoDB together.

## Docker Workflow (Project Root)

From `FullStackApp/`:

```bash
docker compose up --build
```

This starts frontend, backend, and MongoDB together.

## Scripts

- `npm run dev` - Vite dev server
- `npm run build` - production build
- `npm run preview` - preview production build
- `npm run lint` - run linter
