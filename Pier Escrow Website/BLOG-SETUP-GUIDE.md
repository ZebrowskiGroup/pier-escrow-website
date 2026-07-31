# Pier Escrow Website — Blog & Login Setup Guide

Your site now includes a blog (blog.html) and a content manager (the /admin page) where your marketing person can log in and write posts — no code needed. It's free. One-time setup below takes about 20 minutes.

## How it works

The site is hosted free on Netlify, with the files stored in a free GitHub account. When your marketing person publishes a post at yoursite.com/admin, it saves the post and the site updates automatically within a minute or two.

## One-time setup

### Step 1 — Create a GitHub account and upload the site

1. Go to github.com and sign up (free).
2. Click the "+" (top right) → "New repository". Name it `pier-escrow-website`, leave it Private, click "Create repository".
3. On the new repo page, click "uploading an existing file".
4. Drag in EVERYTHING inside your "Pier Escrow Website" folder (index.html, blog.html, the admin, data, and images folders). Do not upload Pier-Escrow-Preview-SHARE-THIS.html or this guide — not needed.
5. Click "Commit changes".

Important: the site expects the main branch to be called `main` (GitHub's default — you don't need to change anything).

### Step 2 — Host on Netlify

1. Go to netlify.com and sign up using "Sign up with GitHub" (free).
2. Click "Add new site" → "Import an existing project" → GitHub → choose `pier-escrow-website`.
3. Leave all build settings empty/default and click "Deploy".
4. In a minute you'll have a live URL like `random-name.netlify.app`. You can rename it under Site settings → Change site name (e.g., `pierescrow.netlify.app`), or later connect your real domain (pierescrow.com) under Domain settings.

### Step 3 — Turn on the login system

1. In your Netlify site dashboard: Site configuration → Identity → click "Enable Identity".
2. Still in Identity settings: Registration → set to "Invite only" (important — stops strangers from signing up).
3. Identity → Services → click "Enable Git Gateway".

### Step 4 — Invite your marketing person

1. Go to the Identity tab → click "Invite users" → enter their email.
2. They'll receive an email — clicking it lets them set a password.
3. From then on they log in at: `yoursite.netlify.app/admin`

## Daily use (for your marketing person)

1. Go to yoursite/admin and log in.
2. Click "Blog" → "Blog Posts".
3. Click "Add Posts" to add a post: title, date, optional image, short excerpt, and the article itself (with formatting, headers, links, photos).
4. Click "Publish". The live site updates automatically in about a minute.

Editing or deleting an existing post works the same way — open it in the list, change or remove it, publish.

## Connecting your GoDaddy domain (pierescrow.com)

Your domain stays registered at GoDaddy — you only point it at the new site. Do this AFTER Steps 1–4 above.

1. In Netlify: Domain management → "Add a domain" → type pierescrow.com.
2. Netlify shows two DNS records it needs. Log in to GoDaddy → My Products → pierescrow.com → DNS, and edit:
   - A record, name "@" → value 75.2.60.5
   - CNAME record, name "www" → value: your something.netlify.app address
3. Do NOT change nameservers — just those two records, so your email keeps working.
4. Wait (usually under an hour, up to a day). Netlify adds free HTTPS automatically.
5. Once pierescrow.com shows the new site, cancel the old GoDaddy Website Builder subscription — but NOT the domain.

After that: site at pierescrow.com · blog at pierescrow.com/blog.html · marketing login at pierescrow.com/admin

## Notes

- The blog only works on the hosted site (or a local test server) — opening blog.html directly from the folder shows "posts could not be loaded". That's normal.
- The contact form can also be made functional for free while you're in Netlify: it takes a small change to the form code — ask Claude to "wire the contact form for Netlify" and re-upload.
- Costs: GitHub free, Netlify free tier is more than enough for this site. Identity free for up to 1,000 users.
