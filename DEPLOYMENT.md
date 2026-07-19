# Deploying Staffly HRMS

The application has three production components:

1. MongoDB Atlas for application data.
2. A Node.js/Express backend.
3. A React static frontend.

## Before deploying

1. Create a MongoDB Atlas database user and allow connections from the hosting provider. Copy its `mongodb+srv://...` connection string.
2. Set a long, random `JWT_SECRET` and a non-default `ADMIN_PASSWORD`.
3. The converted Node backend provides an AI-chat fallback response. Add an OpenAI, Anthropic, or Gemini adapter before enabling live AI replies in production.
4. The frontend now has no private Emergent build dependency. It currently has no lockfile, so after the first successful `yarn install`, commit the generated `yarn.lock` to make future builds reproducible.

## Render blueprint deployment

1. Push the contents of this directory to a GitHub repository.
2. In Render, choose **New +** -> **Blueprint** and select that repository. Render reads `render.yaml`.
3. Supply the values marked as secret/manual: `MONGO_URL`, `FRONTEND_URL`, `CORS_ORIGINS`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, and optionally `EMERGENT_LLM_KEY`.
4. Deploy `staffly-api` first. Its health check is `https://<api-host>/api/health` and should return `{ "status": "ok" }`.
5. Copy the API service URL into `staffly-web` as `REACT_APP_BACKEND_URL`, then redeploy the static site. Do not add `/api` to this value.
6. Update the backend `FRONTEND_URL` and `CORS_ORIGINS` with the final frontend URL, then redeploy the API.

`REACT_APP_BACKEND_URL` is compiled into the React build. Changing it always requires a frontend rebuild/redeploy.

## Vercel frontend alternative

Use `frontend` as the Vercel root directory, set the build command to `corepack enable && yarn install && yarn build`, output directory to `build`, and set `REACT_APP_BACKEND_URL` to the Render API URL. Add the Vercel domain to the backend `FRONTEND_URL` and `CORS_ORIGINS`.

## Docker deployment

Build the backend from `node-backend/` and provide the variables listed in `node-backend/.env.example`. Build the frontend from `frontend/`, passing `--build-arg REACT_APP_BACKEND_URL=https://your-api-host`.
