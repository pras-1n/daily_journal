# 日記 | Daily Journal

A small Japanese-English daily journal with a retro pixel-inspired interface and a prompt for each day.

**Live site:** [nikki-pixel-journal.netlify.app](https://nikki-pixel-journal.netlify.app/)

## Features

- Write entries by date, with Japanese prompts and English translations.
- Browse and search your archive; view your streak, entry count, and character count.
- Export and import journal backups as JSON.
- Use the journal offline with browser storage, or sign in to sync entries across devices with Supabase.
- Responsive, static web app: the site is implemented in `index.html` and needs no build step.

## Run locally

Open `index.html` in a browser, or serve the project directory with any static file server. For example:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Data and sync

Entries are stored in the browser's local storage, so they are not automatically shared between browsers or devices. Export a JSON backup periodically from the **Data** tab.

Cross-device login and sync use Supabase. The current Supabase project settings are in the script in `index.html`. If you deploy your own copy, configure it with your own Supabase project and publishable (or legacy anon) key, an `entries` table with `user_id`, `date`, `content`, and `updated_at` columns, a unique constraint on (`user_id`, `date`), and row-level security policies that limit access to the signed-in user's rows. Never put a Supabase service-role key in browser code.

Logging out clears the local journal copy on that device after syncing, so keep a JSON backup if needed.
