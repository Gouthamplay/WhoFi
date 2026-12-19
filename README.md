# Manga Studio

A local-first comic production planner: story intake, lightweight character extraction, character bible, storyboard planning and prompt-pack export.

## Current capabilities
- Import a .txt or .md script or paste text.
- Detect screenplay-style character cues (for example, `ARIN:`).
- Edit character descriptions, roles and outfits; attach local reference images.
- Generate an editable page/panel storyboard with varied camera directions.
- Export a structured JSON prompt pack and project backup.
- Persist work in browser local storage.

## Important limitations
This is the first working frontend build, not a complete AI image-generation service. It does not call an image model yet. The endpoint field is a placeholder for a future secure backend adapter. Do not put provider API secrets in this public frontend. A Supabase Edge Function or Cloudflare Worker should hold secrets and manage queued generation jobs.

## Deploy
Enable GitHub Pages for the `manga-studio` branch, root folder. Open the Pages URL after deployment. The app is a static single-file frontend and requires no build step.

## Data
Project data stays in local browser storage until exported. It is not synced between devices. Uploaded character references are embedded in the exported project JSON and may make the file large.

Not affiliated with MangaFlow.
