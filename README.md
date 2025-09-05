# Minimal Blog App (React + Netlify Functions + MongoDB)

Features:
- Create a blog post (title, content, author, timestamp added by backend)
- Read all posts and a single post
- Update blog post **content only**
- Delete a blog post

## Quick Start

1. **Install**  
   ```bash
   npm install
   ```

2. **Environment variables**  
   Create a `.env` file in the project root based on `.env.example`:
   ```bash
   MONGODB_URI=your_mongodb_connection_string
   MONGODB_DB_NAME=your_database_name
   ```

   On Netlify, set these as Site settings → Build & deploy → Environment.

3. **Run locally with Netlify CLI (recommended)**  
   ```bash
   npm install -g netlify-cli
   netlify dev
   ```

4. **Build & Deploy**  
   - Push to GitHub and connect the repo to Netlify.
   - Ensure Functions directory is `netlify/functions` (configured in `netlify.toml`).

## API Endpoints (Netlify Functions)

- `GET /.netlify/functions/getPosts`
- `GET /.netlify/functions/getPostById?id=<id>`
- `POST /.netlify/functions/createPost` (JSON: { title, content, author })
- `PUT /.netlify/functions/updatePost?id=<id>` (JSON: { content })
- `DELETE /.netlify/functions/deletePost?id=<id>`

## Notes
- The edit flow updates **content** only, as per requirements.
- Client is mobile-first with simple responsive CSS.
