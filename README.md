# j-maintenance.com — home page

JESA AM Maintenance Hub: one static page (`index.html`, logo in `assets/`) listing the maintenance team's applications, in English and French.
Published by GitHub Pages from `main` (root) at https://j-maintenance.com (`CNAME`).

**Add or change an application:** edit the `APPS` list at the top of the `<script>` in `index.html`
(`cat` = category id, name and text in `en` / `fr`, `url`, `icon` = meet / broom / scaffold, `feats`).

**Orbit:** categories are the `CATS` list (one ring each, centre outwards); each app has a `cat`. Empty categories show a dashed "coming soon" dot.

**Ideas:** "Suggest an idea" posts to the Meetings Supabase function `submit_idea` (public publishable key; nobody can read ideas with it).
Administrators review them in the Meetings app, Admin › Ideas.
