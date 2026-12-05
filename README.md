# TripSync_Prototype[README.md](https://github.com/user-attachments/files/35901969/README.md)
# TripSync Business: interactive prototype

One-file prototype of the TripSync Business wireframes (Part B of the final report).
Open `index.html` in a browser, or publish it with GitHub Pages.

## Demo accounts
Password for every account: `tripsync`

| Role | Email |
|---|---|
| Employee | rebecca.agababian@tripsync.demo |
| Department manager (Marketing) | priya.raman@tripsync.demo |
| Travel coordinator | marcus.lee@tripsync.demo |
| Finance admin | helen.park@tripsync.demo |
| Corporate analyst | omar.haddad@tripsync.demo |

## Publish on GitHub Pages
1. Create a repository and upload `index.html` (and this README) to the main branch.
2. Go to Settings > Pages, set Source to "Deploy from a branch", choose `main` and `/ (root)`, then Save.
3. After about a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Editing together
- Add teammates under Settings > Collaborators (or use an organization with teams).
- Anyone with write access can open `index.html` on GitHub, click the pencil icon, edit and commit. Pages republishes automatically.
- Press `.` on the repository page to open the full browser editor (github.dev).
- For bigger changes, work on a branch and open a pull request so the team can review first.

## Where to change things
Everything is in `index.html`. Search for these names:
- `POLICY`: per-diem, lead-time and budget-cap values.
- `COST_CENTERS` and `USERS`: departments, cost codes and demo people.
- `buildSeed`: the demo trips, requests, expense reports and ERP sync records.
- `STORAGE_KEY`: change the version number (for example `-v3`) whenever you change `buildSeed`,
  so browsers that saved the old demo data load the new one.

## Notes
- This is a front-end demo. Data is saved in each visitor's own browser, so people do not see each other's changes.
- Receipt OCR, the ERP (SAP) sync and email notifications are simulated.
