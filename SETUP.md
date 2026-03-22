# Mad Life — Netlify Deployment Guide

## What's in this folder

```
madlife_site/
├── index.html              ← The game (your main file)
├── netlify.toml            ← Netlify config
├── netlify/
│   └── functions/
│       └── chat.js         ← API proxy (keeps your key safe)
└── SETUP.md                ← This file
```

## Step 1 — Get an Anthropic API Key

1. Go to https://console.anthropic.com
2. Sign up or log in
3. Click "API Keys" in the left sidebar
4. Click "Create Key"
5. Copy the key — it looks like: `sk-ant-api03-...`
6. Save it somewhere safe — you only see it once

## Step 2 — Upload to Netlify

1. Go to https://netlify.com and sign up free
2. On your dashboard click **"Add new site"** → **"Deploy manually"**
3. Drag the entire **madlife_site folder** into the upload box
   - Make sure you drag the FOLDER, not just index.html
   - Netlify needs to see the netlify.toml and functions folder
4. Wait ~30 seconds for it to deploy
5. You'll get a URL like `https://random-name.netlify.app`

## Step 3 — Add Your API Key (IMPORTANT)

Without this step the game shows "API key not configured" errors.

1. In Netlify, go to your site dashboard
2. Click **"Site configuration"** → **"Environment variables"**
3. Click **"Add a variable"**
4. Set:
   - **Key:** `ANTHROPIC_API_KEY`
   - **Value:** paste your key from Step 1
5. Click Save
6. Go to **"Deploys"** tab → click **"Trigger deploy"** → **"Deploy site"**
   (This restarts the site with your key active)

## Step 4 — Play

Visit your Netlify URL. The game loads. Create your character. Begin.

## Troubleshooting

**"Failed to fetch"** — API key not set. Repeat Step 3.

**"API key not configured on server"** — Same fix. Check the variable name is exactly `ANTHROPIC_API_KEY` with no spaces.

**Blank page** — Make sure you uploaded the whole folder not just index.html.

**Functions not working** — Make sure netlify.toml is in the root of what you uploaded.

## Changing your site name

In Netlify: Site configuration → General → Site details → Change site name
You can set it to something like `mad-life-rpg.netlify.app`
