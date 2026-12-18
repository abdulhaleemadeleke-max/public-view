# BIG CEO Showcase v2 — Vercel + Upstash

Features: public project feed with website/image/video links, public likes/comments, creator-only posting/deleting, member signup/login, private deal messages from members to creator, creator inbox and private replies.

## Deploy / repair the Vercel 404
1. Upload the contents of this folder to your GitHub repository (the `public` folder, `api` folder, `package.json`, and `vercel.json` must be at the repository root—not nested inside another folder).
2. In Vercel, import/redeploy that repository. Set **Root Directory** to the folder containing `package.json` and `vercel.json`. The homepage is `public/index.html`; `vercel.json` routes `/` to it.
3. Create an Upstash Redis database and connect it to the Vercel project. Add these environment variables in Vercel → Settings → Environment Variables:
   - `UPSTASH_REDIS_REST_URL` = database REST URL
   - `UPSTASH_REDIS_REST_TOKEN` = database REST token
   - `ADMIN_PASSWORD` = your chosen admin password (you can set it to `PASSWORD`, but a strong private password is safer)
   - `ADMIN_KEY` = long random secret used to protect admin actions
4. Redeploy after adding variables. Open the Vercel deployment URL and test the homepage.
5. Creator: click **Creator sign in**, enter `ADMIN_PASSWORD`, then publish projects. Use **Load messages** in Creator Studio to view private deal inquiries and save private replies.
6. Visitors: click **Member login / signup**, make an account (username 3–24 letters/numbers/underscore; password 8+ characters), then **Private deal message** to contact creator. Users can see only their own messages; creator can see all messages.

## Notes
- Vercel serverless APIs need Upstash Redis configured; otherwise publishing, accounts, likes/comments, and private messaging return database errors.
- Never publish your Redis tokens or `ADMIN_KEY` in public posts or screenshots.
- This package is code ready for deployment, not already deployed to your Vercel account. After deployment, check API errors and browser console if any feature fails.
