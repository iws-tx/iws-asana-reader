# Asana structure report

A single web page that reads how an Asana workspace is set up (teams, projects, sections, custom fields, templates, tags) and produces a report about that setup, without any of the work data inside it.

## Privacy model

- Everything runs in the browser tab. There is no server and no analytics; the page is one static file (`index.html`) you can read top to bottom.
- A Content Security Policy in the page lets the browser connect only to `https://app.asana.com`. The browser blocks any other destination.
- The Asana personal access token is held in memory only, is never stored, and is cleared when the scan ends or the tab closes.
- The page only makes GET requests. It cannot change anything in Asana.
- Never in the report: task names, notes, comments, attachments, people's names or emails, custom field values, status update text.
- In the report: counts, types, settings, and the names of structural things (projects, sections, fields, options, tags, templates). Before saving, the person running it reviews each name and can show it, replace it with a neutral code, or hide it. Project names are coded by default, and names that share a word with a project name are flagged and coded.

## Use

1. Create a personal access token in Asana's developer console.
2. Open the page, paste the token, scan, review names, preview, and save the `.md` and `.json` files.
3. Delete the token in Asana's developer console.

Add `?demo` to the URL to try it with made-up data; demo mode never contacts Asana.

## What Asana's API does not expose

Rules/automations, forms, saved views and dashboards, project template contents, installed integrations, and notification settings.
