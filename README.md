# Builder AI

Builder AI turns a written idea into a React website. Enter a prompt, preview the generated site, ask for changes in chat, edit its files, and download the project as a ZIP.

## Features

- Generate a project plan and React files from a prompt using an OpenRouter model.
- Watch generation progress and preview the result in the browser.
- Ask the AI to create, update, or remove files.
- Edit project files and save changes to your account.
- Register and log in; projects are private to their owner until published.
- Publish a project and share its public URL, or download its source as a ZIP.

## Tech stack

- **Frontend:** React, Vite, Tailwind CSS, Sandpack
- **Backend:** Node.js, Express
- **Database:** MongoDB with Mongoose
- **AI:** OpenRouter, Vercel AI SDK, and Zod schemas
- **Authentication:** JWT in an HTTP-only cookie, with passwords hashed using bcrypt

## Run locally

You need Node.js, npm, a MongoDB database, and an OpenRouter API key.

1. Install the frontend and backend dependencies:

   ```sh
   cd client
   npm install
   cd ../server
   npm install
   ```

2. Create `server/.env`:

   ```dotenv
   PORT=3000
   MONGODB_URI2_WORKING=mongodb://127.0.0.1:27017/builder-ai
   OPENROUTER_API_KEY=your_openrouter_api_key
   OPENROUTER_MODEL=openrouter/free
   JWT_SECRET=replace_this_with_a_long_random_secret
   ORIGINS=http://localhost:5173
   NODE_ENV=development
   ```

   Replace the MongoDB URL if you use MongoDB Atlas or another database. The database must be running and reachable by the server.

3. Create `client/.env`:

   ```dotenv
   VITE_BASE_URL=http://localhost:3000
   ```

4. Start the backend and frontend in separate terminals:

   ```sh
   cd server
   npm run dev
   ```

   ```sh
   cd client
   npm run dev
   ```

   Open the local URL printed by Vite, usually `http://localhost:5173`.

Vite reads its environment variables when it starts. Restart the frontend development server after changing `client/.env`.

## Environment variables

| Variable               | Used by  | Purpose                                                      |
| ---------------------- | -------- | ------------------------------------------------------------ |
| `MONGODB_URI2_WORKING` | Server   | MongoDB connection string                                    |
| `OPENROUTER_API_KEY`   | Server   | API key used for AI requests                                 |
| `OPENROUTER_MODEL`     | Server   | OpenRouter model ID; defaults to `openrouter/free`           |
| `JWT_SECRET`           | Server   | Secret used to sign login tokens; use a strong private value |
| `ORIGINS`              | Server   | Comma-separated frontend origins allowed by CORS             |
| `PORT`                 | Server   | Server port; defaults to `3000`                              |
| `NODE_ENV`             | Server   | Set to `production` when deployed                            |
| `VITE_BASE_URL`        | Frontend | Backend base URL, without `/api` at the end                  |

Keep real environment files and API keys out of Git. Frontend variables beginning with `VITE_` are included in the browser build, so never put secrets in them.

## Deployment

The frontend and backend are deployed separately. For example, deploy the `client` directory to Vercel and the `server` directory to a Node.js host such as Render.

- Set `VITE_BASE_URL` in the frontend host to the backend's base URL, such as `https://your-backend.example.com`.
- Set the server variables in the backend host's environment settings. Use a production MongoDB database, a strong `JWT_SECRET`, and `NODE_ENV=production`.
- Set `ORIGINS` to the exact deployed frontend origin, such as `https://your-site.vercel.app` (no trailing slash).
- Redeploy the frontend after changing `VITE_BASE_URL`; it is read during the build.

The server allows credentialed CORS requests, and the frontend sends cookies with API requests. In production, the session cookie is configured for HTTPS cross-site requests.

## Useful commands

Run these from the relevant directory:

| Directory | Command         | Purpose                           |
| --------- | --------------- | --------------------------------- |
| `client`  | `npm run dev`   | Start the Vite development server |
| `client`  | `npm run build` | Build the frontend for deployment |
| `client`  | `npm run lint`  | Run Oxlint                        |
| `server`  | `npm run dev`   | Start the backend with Nodemon    |
| `server`  | `npm start`     | Start the backend with Node.js    |

## Project layout

```text
client/   React application, pages, components, and browser utilities
server/   Express API, authentication, database models, and AI services
```

The project-generation flow is: the server saves a pending project, asks the AI to plan the files, generates the files with bounded concurrency, validates the responses, and saves progress in MongoDB. The frontend polls for progress and displays the generated files in the builder and live preview.
