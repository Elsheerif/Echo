# Echo

Echo is a social feed application built with React. Sign up or log in to browse a protected feed, share text and image posts, open post details, and join conversations with comments.

## Features

- Register and sign in with form validation
- Browse a feed of posts after authentication
- Create text posts and upload images
- View post details and comments
- Add comments to posts
- Protected routes for the feed and account pages

## Tech stack

- [React 19](https://react.dev/) and [Vite](https://vite.dev/)
- [React Router](https://reactrouter.com/) for client-side navigation
- [HeroUI](https://www.heroui.com/) and [Tailwind CSS](https://tailwindcss.com/) for the interface
- [React Hook Form](https://react-hook-form.com/) and [Zod](https://zod.dev/) for form validation
- [Axios](https://axios-http.com/) for API requests
- [Route Academy Linked Posts API](https://linked-posts.routemisr.com/) for accounts, posts, and comments

## Getting started

### Prerequisites

- Node.js
- npm

### Install dependencies

```bash
npm install
```

### Start the development server

```bash
npm run dev
```

Vite prints the local URL in the terminal when the server is ready.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server with hot reload |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Application routes

| Route | Description |
| --- | --- |
| `/` | Authenticated post feed |
| `/login` | Sign-in form |
| `/register` | Account registration form |
| `/PostDetailsPage/:id` | Post details and comments |
| `/profile` | Profile page placeholder |

The feed and account pages use client-side routing. A production host should serve `index.html` as a fallback for application routes.

## API and authentication

The app sends requests to `https://linked-posts.routemisr.com/`. After login, the API token is stored in browser `localStorage` and sent with authenticated requests. The API base URL is currently defined in the service files under `src/services/`; no environment variables are required for the default setup.

## Project structure

```text
src/
|-- components/      # Posts, comments, navigation, and post creation UI
|-- contexts/        # Authentication and shared app state
|-- layouts/         # Authentication and main application layouts
|-- pages/           # Feed, login, registration, and post pages
|-- ProtectedRoutes/ # Route guards
|-- schemas/         # Zod form schemas
`-- services/        # API calls for accounts, posts, and comments
```

## Production build

Run `npm run build`, then deploy the generated `dist/` directory to a static host configured to return `index.html` for client-side routes. The application depends on the external Linked Posts API for authentication and feed data.
