# Nkambule Sibonginkosi S — IT Internship Portfolio

A static portfolio website (HTML, CSS, vanilla JavaScript — no database, no backend).

| File | Purpose |
|---|---|
| `index.html` | The **public** website everyone sees |
| `edit.html` | The **private editor** you use to change the website |
| `project.html` | Project detail page (opened from each project card) |
| `data/content.js` | All website text, lists and links. Rewritten by the editor |
| `assets/documents/` | Your CV (PDF) |
| `assets/evidence/<project>/` | Screenshots, reports and videos for each project |

Open `index.html` by double-clicking it to preview locally.

---

## 1. Publish on GitHub Pages (one time)

1. Sign in at <https://github.com> and click **New repository**.
2. Name it `YOUR-USERNAME.github.io` (address: `https://YOUR-USERNAME.github.io`) — or any name such as `portfolio` (address: `https://YOUR-USERNAME.github.io/portfolio/`). Choose **Public** and create it.
3. Upload the files — pick one:
   - **Website:** click **uploading an existing file**, drag in the **contents** of this folder (so `index.html` is at the top level, not inside another folder), then **Commit changes**. Include the `data` and `assets` folders and `.nojekyll`.
   - **Git:**
     ```bash
     cd Nkambule_IT_Portfolio
     git init -b main
     git add .
     git commit -m "Initial portfolio"
     git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
     git push -u origin main
     ```
4. In the repo open **Settings → Pages**. Under **Build and deployment** choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
5. After 1–2 minutes your site is live at the address shown on that page.

## 2. Editing the website with `edit.html`

Open `https://YOUR-USERNAME.github.io/edit.html` (or double-click `edit.html` on your computer — both work).

- Tabs on the left: **Profile & hero, About, Skills, Projects, Certifications, Achievements, Education, Strengths, Important info, Contact details, Site & layout, Publish & backup**.
- Every change shows instantly in the **live preview** (use **Preview** on a phone).
- **+ Add** buttons create projects, certifications, achievements, information boxes and links. Reorder with ↑ ↓, delete with ✕.
- **Projects:** open a project to edit its overview, objectives, technologies, contributions, implementation, challenges, outcomes and future improvements. Under *Evidence* upload screenshots, PDFs or videos; under *Links* add a live demo or source-code link. Each project automatically gets its own page.
- **Certifications:** add a certificate image/PDF and a verification link when you have them.
- **Contact details:** email, phone numbers, location, LinkedIn/GitHub and other links.
- **Profile & hero:** upload your **CV** (PDF). Until you do, the “Download CV” button stays hidden instead of showing a broken link.
- **Site & layout:** show/hide sections, change their order and menu entries, set the page title and default theme. The navy/gold colours stay as designed.
- Tip: in titles, put `*asterisks*` around words to show them in gold, e.g. `Technical *toolkit.*`.

### Connect the editor to GitHub (one time, ~2 minutes)

1. Open <https://github.com/settings/personal-access-tokens/new>.
2. **Repository access → Only select repositories →** choose your portfolio repo.
3. **Permissions → Repository permissions → Contents → Read and write.**
4. Set an expiry (e.g. 90 days), **Generate token** and copy it (starts with `github_pat_`).
5. In `edit.html` open **Publish & backup**, enter your username, repository, branch (`main`) and the token, then **Test connection**.

### Publishing a change

Click **Publish**. Your changes and any uploaded files are saved to GitHub in one commit, and GitHub Pages refreshes the live site in about a minute (hard-refresh with Ctrl+Shift+R if you still see the old version).

### Security notes

- `edit.html` can be opened by anyone who knows the address, **but nobody can change your site without your token**. Never share the token.
- By default the token is forgotten when you close the tab. Tick *Remember the token on this device* only on your own computer.
- Prefer not to publish the editor at all? Don't upload `edit.html` (or delete it from the repo) and run it from your computer — it publishes to GitHub the same way.
- Everything you publish is public. Don't add ID numbers, passwords or private client data, and only publish evidence you have permission to share.

### No token? Manual method

In **Publish & backup** click **Download content.js**, then in GitHub open `data/content.js` → **Edit** (or upload to replace it) and commit. Upload any new images/PDFs to the folders shown in the editor.

## Files and sizes

Images over 1.5 MB are shrunk automatically. Keep each file under 25 MB and use short file names. For long videos, link to YouTube or similar instead (add it under the project’s *Links*).

## Troubleshooting

| Problem | Fix |
|---|---|
| “GitHub said 404” | Check the username/repository spelling and that the token has *Contents: Read and write* for **this** repository. |
| “GitHub said 401” | Token wrong or expired — generate a new one. |
| “repository looks empty” | Upload the website files first (step 3 above). |
| Site didn’t change | Wait a minute, hard-refresh, and check the repo’s **Actions** tab for the Pages build. |
| Lost unsaved edits | The editor keeps a local draft; reopen `edit.html` and click **Restore them**. |
