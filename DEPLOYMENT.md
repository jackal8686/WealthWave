# Deployment Guide

## Architecture
- Frontend: Vercel from `client`
- Backend: Render from `server`
- Database: MongoDB Atlas

## 1. Deploy the backend on Render
Use the blueprint file at the project root: `render.yaml`.

Required Render environment variables:
- `MONGO_URI` = your MongoDB Atlas connection string
- `JWT_SECRET` = a long random secret
- `CLIENT_URL` = your deployed Vercel frontend URL, for example `https://wealthwave.vercel.app`
- `OPENAI_API_KEY` = optional
- `OPENAI_MODEL` = optional, for example `gpt-4.1-mini`

Backend health check:
- `/api/health`

## 2. Deploy the frontend on Vercel
Create a Vercel project using the `client` folder as the root directory.

Recommended Vercel settings:
- Framework Preset: `Vite`
- Root Directory: `client`
- Build Command: `npm run build`
- Output Directory: `dist`

Required Vercel environment variable:
- `VITE_API_URL` = your Render backend API URL plus `/api`
- Example: `https://wealthwave-api.onrender.com/api`

The `client/vercel.json` file rewrites all routes to `index.html`, which keeps React Router routes like `/dashboard` working after refresh.

## 3. MongoDB Atlas
Use Atlas instead of local MongoDB in production.

Example format:
- `mongodb+srv://<username>:<password>@<cluster-url>/wealthwave?retryWrites=true&w=majority`

## 4. Deployment order
1. Deploy Render backend first.
2. Copy the live Render backend URL.
3. Set `VITE_API_URL` in Vercel.
4. Deploy Vercel frontend.
5. Copy the live Vercel frontend URL.
6. Set `CLIENT_URL` in Render.
7. Redeploy Render if needed.

## 5. Current note
The frontend production build passes locally. Vite reported a large chunk warning, but that does not block deployment.
