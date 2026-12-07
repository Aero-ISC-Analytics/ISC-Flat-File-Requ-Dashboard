# ISC Flat File Requirements Dashboard

This is a static website documenting the ISC flat-file process, templates, ownership, frequency, and upload paths.

## Simple Handoff: Start Here

**No Copilot/AI credits are required to edit or maintain this website.** AI assistance is optional and may require a separate license or allowance. The browser-only steps below need no downloads, terminal, or paid AI tools. Company account and software policies still apply.

Project repository: https://github.com/Aero-ISC-Analytics/ISC-Flat-File-Requ-Dashboard

Use this repository as the source of truth, not an older local copy or the similarly named ISC-FLAT-FILE-DASHBOARD repository.

### 1. New Maintainer: Get an Account

1. Go to https://github.com and create your own company-approved account, or sign in with your approved existing account.
2. Verify your email and enable two-factor authentication. Keep recovery codes somewhere secure.
3. Send your GitHub username to the current project owner. Do not share passwords or verification codes.

### 2. Current Owner: Give Access and Transfer Ownership

1. Open the project repository above. Go to **Settings > Collaborators** (or **Collaborators and teams**), invite the new maintainer, and have them accept. Give write access for edits where roles are available.
2. For a full ownership transfer, go to **Settings > General > Danger Zone > Transfer ownership**. Enter the repository name and the new maintainer's approved GitHub username, then follow the confirmation prompts. The recipient must accept the transfer when GitHub requests it. Transferring requires the current owner's account or sufficient owner permissions; collaborator access alone is not ownership.
3. Prefer a company-approved organization for long-term ownership if one is available. If an organization already owns the repository, give the maintainer repository **Admin** access instead; an organization owner may need to do this. GitHub currently lists Aero-ISC-Analytics as a user account, not an organization.
4. Send the maintainer the final repository link and the live website link from **Settings > Pages**, plus any outstanding work. Confirm they can open repository Settings before you remove your own access.

Do not delete the original repository or create a replacement to perform the handoff. A transfer preserves the project and its history, but the GitHub Pages website address can change. Check Pages after transfer and update any shared website links. Confirm the destination account supports the existing Pages setup before transferring, especially if changing repository visibility.

### 3. New Maintainer: Make a Routine Edit Without Downloads

1. Open the final repository link while signed in.
2. Open `app.js` for dashboard entries, owners, frequencies, and links; `index.html` for page text/layout; or `styles.css` for appearance. Click the pencil icon to edit. Keep existing code punctuation intact.
3. Make the change, click **Commit changes**, and enter a short description. Commit to `main` if permitted. If GitHub requires a branch, create the branch and pull request, then have an authorized reviewer merge it into `main`.
4. For template files, open `assets/template-csv`, choose **Add file > Upload files**, and commit the upload. If the filename changes, update the matching path in `app.js` too.
5. Wait for the Pages deployment to finish under **Actions**. Open the live link from **Settings > Pages**, refresh, and check the changed entry and its downloads. Changes on an unmerged branch are not live.
6. If something breaks, open the file's **History**, view the last working version, and restore the affected content through another edit and commit. Ask another maintainer for help if unsure; do not delete the repository.

The repository is currently public: never upload credentials, restricted company data, or sensitive templates. Do not change visibility without checking company policy and Pages availability.

### 4. Optional: Edit on Your Computer

Only needed if you prefer a local editor or want to preview before publishing:

1. Install company-approved versions of GitHub Desktop (https://desktop.github.com) and Visual Studio Code (https://code.visualstudio.com). Neither requires Copilot credits for ordinary editing.
2. Sign in to GitHub Desktop with your own account. On the final repository page, choose **Code > Open with GitHub Desktop > Clone**.
3. Open the cloned folder in VS Code, edit, and save. Always clone the final repository, not a parent folder containing multiple dashboard copies.
4. To use the local preview instructions below, install a company-approved Python version from https://www.python.org/downloads first. On Windows, `py -m http.server 8000` is an alternative to the `python` command.
5. In GitHub Desktop, review your changes, enter a summary, choose **Commit to main**, and **Push origin**. If branch rules require review, publish a branch and open a pull request instead. Check the live website after deployment.

### Handoff Is Complete When

- The new maintainer uses their own account and can edit files and manage repository Settings.
- They have successfully published one small change and checked it on the live website.
- They have the final repository URL, live website URL, and any separate internal-system contacts/access needed for linked resources. GitHub ownership does not grant access to those systems.
- The previous owner's access has been reviewed after the transfer and test.

## Repository Structure

- `index.html`: Page structure and section layout.
- `styles.css`: Styling, spacing, and table column widths.
- `app.js`: Dashboard row data and template links.
- `assets/`: Template files, CSV examples, and instructional images.

## Test Locally

From this repository folder, run:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/`.

Check that the table loads, template links open, long text wraps correctly, and the mobile layout remains readable.

## Publish to GitHub Pages

1. Push changes to the `main` branch.
2. In GitHub, open **Settings > Pages**.
3. Set the source to **Deploy from a branch**.
4. Select branch **main** and folder **/ (root)**.
5. Save and wait for the Pages build to complete.
6. Open the live URL shown in **Settings > Pages**.

If you cannot access repository Settings or Pages, ask a GitHub Enterprise administrator to grant repository settings access or enable GitHub Pages for the repository.

## Release Checklist

- Confirm no sensitive information is exposed.
- Confirm internal-only links are intentional.
- Confirm template links are valid.
- Test the page in an incognito window where appropriate.
- Confirm recent changes appear on the live URL.