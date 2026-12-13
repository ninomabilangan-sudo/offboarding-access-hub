# Handover: Offboarding Access Hub

Plain-English guide for maintaining this site. No engineering skills needed.

## What it is

A free website with a checklist generator and one guide page per app. There is nothing to pay for hosting, and nothing stores customer data.

## Where everything lives

| Item | Where | Notes |
|---|---|---|
| Source code | GitHub repository `offboarding-access-hub` | Private |
| Website | GitHub Pages (once turned on for `main`) or Cloudflare Pages | [fill in address] |
| Domain | [registrar and login location] | Renewal date: [fill in] |

## Monthly costs

Hosting: $0. Domain: [fill in] per year.

## How to add a new app

1. Open `data/apps.json` on GitHub.
2. Copy one block, change the `slug` (lowercase, hyphens) and the `name`, and write the steps.
3. Create a matching page in `apps/` by copying an existing page and changing the title, the description, and the checklist.
4. Add a link to the new page only if the generator needs it. The app list on the home page updates automatically from `apps.json`.

Keep commas and quotation marks exactly as they are. A missing comma stops the generator from loading.

## Monthly checklist (15 minutes)

- [ ] Open the home page. Confirm the app list loads and the generator works.
- [ ] Check each app guide's steps against the vendor's current menus. Update any that changed.
- [ ] Read any feedback and fix confirmed errors within a week.

## Quality rules

- Every step must be something a manager can check. Avoid vague steps like "remove access."
- Keep the note on each guide that menu names change.
- Do not add features that store employee names or dates on a server.

## Handing it over

Transfer the repository to the new owner in GitHub (Settings, Transfer ownership), and move the domain and hosting logins through the password manager.
