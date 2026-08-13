Full-Stack Deployment Guide Summary

This guide explains how to deploy a full-stack To-Do application so it can be accessed publicly on the internet instead of only through localhost.

1. What Deployment Means

Deployment is the process of publishing an application online. During development, the frontend and backend usually run on local URLs such as http://localhost:3000 and http://localhost:5000. After deployment, they receive public URLs such as:

- Frontend: https://your-app.vercel.app
- Backend: https://your-api.onrender.com

Deployment is useful for sharing projects, building a portfolio, testing with real users, and making the app available 24/7.

2. Frontend vs Backend Deployment

The frontend is the user interface that runs in the browser. It is usually built into static HTML, CSS, and JavaScript files and hosted on platforms such as Vercel, Netlify, GitHub Pages, or Cloudflare Pages.

The backend is the server-side application that handles API requests, authentication, business logic, and database operations. It runs as a live server process on platforms such as Render, Railway, Fly.io, or Koyeb.

Recommended beginner setup:

- Frontend: Vercel
- Backend: Render
- Database: MongoDB Atlas, Supabase, Neon, or another cloud database

3. How a Full-Stack App Works in Production

In production, the user opens the frontend URL in a browser. The frontend loads from a hosting platform or CDN, then sends API requests to the deployed backend. The backend processes the request, communicates with the database if needed, and returns JSON data to the frontend.

Typical flow:

Browser -> Frontend Host -> Backend Server -> Database -> Backend Server -> Browser

4. Environment Variables

Environment variables store configuration values outside the source code. They are used for database URLs, API keys, JWT secrets, backend URLs, and allowed frontend origins.

Important rules:

- Do not hardcode secrets or deployment URLs in source code.
- Never commit `.env` files to GitHub.
- Add `.env`, `.env.local`, `node_modules`, `dist`, and `build` to `.gitignore`.
- Frontend environment variables need framework-specific prefixes.

Common frontend prefixes:

- Vite: `VITE_API_URL`
- Create React App: `REACT_APP_API_URL`
- Next.js: `NEXT_PUBLIC_API_URL`

Common backend variables:

- `DATABASE_URL`
- `JWT_SECRET`
- `CLIENT_URL`
- `PORT`
- `NODE_ENV=production`

5. Build and Production Concepts

Frontend apps usually require a build step before deployment. This converts development code into optimized production files.

Common build outputs:

- Vite: `dist`
- Create React App: `build`
- Angular: `dist`
- Next.js: `.next`

Common frontend build command:

```bash
npm run build
```

Most basic backend apps do not need a build step unless they use TypeScript or another compiled language.

6. Backend Deployment on Render

Basic backend deployment steps:

1. Make sure the backend works locally.
2. Replace hardcoded values with environment variables.
3. Add a proper `start` script in `package.json`.
4. Configure CORS using the frontend URL through `CLIENT_URL`.
5. Push backend code to GitHub.
6. Create a Render Web Service.
7. Set build command, start command, and environment variables.
8. Deploy and test the backend URL.

Example backend start script:

```json
{
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js"
  }
}
```

Example backend CORS setup:

```javascript
app.use(cors({
  origin: process.env.CLIENT_URL,
  credentials: true
}));
```

7. Frontend Deployment on Vercel

Basic frontend deployment steps:

1. Make sure the frontend works locally.
2. Replace localhost API URLs with environment variables.
3. Add `.gitignore`.
4. Add `vercel.json` if using client-side routing.
5. Push frontend code to GitHub.
6. Import the project into Vercel.
7. Set the API URL environment variable.
8. Deploy and test the frontend URL.

Example Vite API URL setup:

```javascript
const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:5000/api';
```

Example `vercel.json` for single-page apps:

```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

8. Connecting Frontend and Backend

After both apps are deployed:

1. Copy the deployed backend URL.
2. Add it to the frontend environment variable, such as `VITE_API_URL`.
3. Copy the deployed frontend URL.
4. Add it to the backend environment variable, such as `CLIENT_URL`.
5. Redeploy if needed.
6. Test all features in an incognito/private browser window.

The frontend should call the deployed backend URL, not localhost.

9. Keeping the Backend Awake

Render free-tier services may sleep after about 15 minutes of inactivity. The first request after sleep can be slow.

To reduce cold starts, use a free ping service such as:

- cron-job.org
- UptimeRobot

Configure it to call a public backend endpoint such as:

```text
https://your-backend.onrender.com/api/health
```

10. Monorepo Deployment

A monorepo stores frontend and backend in one GitHub repository:

```text
my-fullstack-app/
  client/
  server/
```

For Vercel, set the root directory to `client`.

For Render, set the root directory to `server`.

11. Pre-Deployment Checklist

Before deploying, confirm:

- The app works locally.
- No hardcoded localhost URLs remain.
- `.env` files are ignored by Git.
- Secrets are not committed to GitHub.
- Backend has a valid start command.
- Backend CORS is configured.
- Database is cloud-hosted and accessible.
- Frontend API URL uses environment variables.
- Frontend builds successfully.
- `vercel.json` exists if using client-side routing.

12. Common Troubleshooting

API calls fail:

- Check the browser Network tab.
- Confirm requests are going to the deployed backend URL.
- Verify the frontend API environment variable.
- Make sure the backend is running.

CORS error:

- Set `CLIENT_URL` to the exact frontend URL.
- Do not include a trailing slash.
- Redeploy the backend.

Blank page:

- Check the browser Console tab.
- Verify environment variables.
- Check file import casing.
- Confirm the frontend build succeeds.

404 on refresh:

- Add `vercel.json` for single-page app routing.

Build failure:

- Read deployment logs.
- Install missing packages.
- Add missing build scripts.
- Fix syntax or TypeScript errors.

Backend service unavailable:

- Check Render logs.
- Verify `DATABASE_URL`.
- Confirm database network access.
- Make sure the app listens on `process.env.PORT`.

13. Updating a Deployed App

To update either frontend or backend:

```bash
git add .
git commit -m "Describe your changes"
git push
```

Vercel and Render can automatically redeploy after changes are pushed to GitHub.

If an environment variable changes, trigger a new deployment so the latest values are used.

14. Useful Reference Links

- Vercel Documentation: https://vercel.com/docs
- Render Documentation: https://docs.render.com
- MongoDB Atlas: https://www.mongodb.com/docs/atlas
- Supabase: https://supabase.com/docs
- Neon: https://neon.tech/docs
- Vite Environment Variables: https://vite.dev/guide/env-and-mode
- MDN CORS Guide: https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS
- GitHub Repository Guide: https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository
- cron-job.org: https://cron-job.org
- UptimeRobot: https://uptimerobot.com
