# Building and Automating a GitHub Profile SVG

## Table of Contents

- [Building and Automating a GitHub Profile SVG](#building-and-automating-a-github-profile-svg)
  - [What You Will Build](#what-you-will-build)
  - [Prerequisites](#prerequisites)
  - [How the Generator Works](#how-the-generator-works)
  - [Gathering the Required Credentials](#gathering-the-required-credentials)
  - [Running the Generator Locally](#running-the-generator-locally)
  - [Publishing the SVG with GitHub Actions](#publishing-the-svg-with-github-actions)
  - [Customizing the Profile Card](#customizing-the-profile-card)
  - [Troubleshooting](#troubleshooting)

This guide walks through creating a script and GitHub workflow for generating a GitHub profile card; from setting up the required credentials to publishing the finished image with GitHub Pages. It also explains how the data gets into the SVG and what to check when an API or workflow does not return the expected result.

## What You Will Build

![kingstondoesit profile card](kingstondoesit.png)

The generator creates a Neofetch-style SVG profile card. It combines an ASCII version of the GitHub profile image with information from GitHub, WakaTime, and GitHub streak statistics.

The generated file is `output/neofetch.svg`. GitHub Actions uploads that folder as a Pages artifact and deploys it to:

```text
https://[username].github.io/[repository]/neofetch.svg
```

The SVG is deployed to GitHub Pages; it is not committed back into the repository. The profile README displays it using the deployed image URL.

## Prerequisites

- A GitHub account. The profile repository must be named exactly after your username.
- Node.js 20 or newer.
- An API League account and API key for converting the profile image to ASCII.
- A WakaTime account and a WakaTime plugin installed in your machine for coding-time statistics, editor, and language data.

The generator needs network access to the GitHub, WakaTime, GitHub Readme Streak Stats, and API League services.

If you already have these accounts and WakaTime data, skip the account-creation steps in [Gathering the Required Credentials](#gathering-the-required-credentials).

## Start with a README-Only Profile Repository

GitHub displays a profile README when a public repository has the same name as your username. For example, if your username is `trumpdonald`, the repository must be named `trumpdonald`. If you already created that repository and it contains only `README.md`, that is a good starting point.

If you have not created it yet, go to [github.com/new](https://github.com/new), enter your username as the repository name, choose **Public**, select **Add a README file**, and create the repository. You now have the profile repository where you will add the generator.

The README by itself can display an image, but it cannot generate one.
The following are the accompanying files for the svg generator and github workflow. Create them accordingly based on the table below:

| File to create | Where it goes in your profile repository | What it will do |
| --- | --- | --- |
| [`generate-svg.js`](https://github.com/kingstondoesit/kingstondoesit/blob/main/generate-svg.js) | `root` | Fetch the profile data and builds the SVG. |
| [`package.json`](https://github.com/kingstondoesit/kingstondoesit/blob/main/package.json) | `root` | List the Node.js dependency and build command. |
| [`build-svg.yml`](https://github.com/kingstondoesit/kingstondoesit/blob/main/.github/workflows/build-svg.yml) | `.github/workflows/` | Run the generator and deploy the result to Pages. |
| [`.env.example`](https://github.com/kingstondoesit/kingstondoesit/blob/main/.env.example) | `root` | Show the local environment variables needed for a local build. |
| [`.gitignore`](https://github.com/kingstondoesit/kingstondoesit/blob/main/.gitignore) | `root` | Keep local secrets and generated files out of commits. |
| [`.npmrc`](https://github.com/kingstondoesit/kingstondoesit/blob/main/.npmrc) | `root` | Enforce the Node.js version declared in `package.json`. |

To create each file directly on GitHub:

1. Click the linked file name in the first column. This opens the existing source file.
2. Click **Copy Raw File** to copy the file content to your clipboard.
3. Open your profile repository in another browser tab. Select **Add file → Create new file**.
4. In the **Name your file...** field, enter the same name as shown in the first column. For files in a subfolder, enter the full path (eg. `.github/workflows/build-svg.yml`); GitHub will create the folders.
5. Paste the copied content into the editor.
6. Select **Commit changes**, enter a short message, and commit directly to the default branch.
7. Repeat these steps for each row in the table.

If you prefer working locally, clone your profile repository with GitHub Desktop or your preferred IDE. Create the files listed in the table in the clone, using the linked source files for their contents and preserving the paths shown. Commit and push the changes.

> **Important**: Some file content may bear details specific to the author of this guide. You will need to change those details to your own. A good place to begin is to search and replace all instances of `kingstondoesit` with your GitHub username. The generator may not work correctly if you do not make this change.

Once the files are in your profile repository, add this near the top of its existing `README.md`, replacing both instances of `YOUR_USERNAME` with your GitHub username:

```html
<picture>
  <img src="https://YOUR_USERNAME.github.io/YOUR_USERNAME/neofetch.svg" alt="YOUR_USERNAME's GitHub profile stats" />
</picture>
```

For example, the URL for `trumpdonald/trumpdonald` is `https://trumpdonald.github.io/trumpdonald/neofetch.svg`. After the first Pages deployment, the image loads from this URL.

## How the Generator Works

When `generate-svg.js` runs, it:

1. Requests the authenticated GitHub user's profile and avatar.
2. Requests total coding time and coding statistics from WakaTime.
3. Reads contribution and streak values from an SVG produced by the GitHub Readme Streak Stats action. Locally, it can read a provided SVG file or fetch one directly.
4. Converts the GitHub avatar to ASCII art through API League.
5. Combines the data and static profile text into an SVG and writes `output/neofetch.svg`.

The card currently displays the top three editors and languages returned by WakaTime. It filters several general-purpose languages, such as Markdown, JSON, HTML, and CSS. Other profile details—including operating systems, frameworks, role, and status—are static values in `getUserData()` and can be changed in the source.

## Gathering the Required Credentials

The GitHub Actions workflow reads credentials from repository **Actions secrets**. You can also use them for a local build. The generator needs three credentials:

### API League

![](./apileague.png)

If you do not have an API League account yet, visit [apileague.com](https://apileague.com/) and choose **Get a Free API Key**. Sign up, then copy your key from the [API League console](https://apileague.com/console/). The generator uses it for the image-to-ASCII conversion.

### GitHub

Create a personal access token for the account whose profile you want to display. In GitHub, open **Settings → Developer settings → Personal access tokens → Tokens (classic)**, or go directly to [GitHub token settings](https://github.com/settings/tokens), and select **Generate new token (classic)**. Give it a name, choose an expiration, and grant `read:user` (scroll down the page). Add `repo` only if you need private-repository totals or private contribution data. Copy the token when GitHub displays it; you may not be able to view it again.

![](./github-token.png)

The token should belong to the GitHub account whose profile you want to display. The generator calls `https://api.github.com/user`, so the account associated with the token determines the displayed GitHub profile.

### WakaTime

![](./wakatime.png)

If you do not have a WakaTime account, [sign up](https://wakatime.com/signup). Then set up the data source before generating the card:

1. Find your code editor in the [WakaTime plugins directory](https://wakatime.com/plugins) and follow its installation instructions.
2. Connect the plugin to your WakaTime account. If it asks for an API key, find it in [WakaTime account settings](https://wakatime.com/settings/account). The editor plugin sends coding activity to WakaTime; it may take a little time for the dashboard to show the first statistics.
3. The profile card will display coding time, your code editor(s), and programming languages, open WakaTime's **Edit Profile** page and enable public display for those items.

![](./wakatime-editprofile.png)

4. Open [WakaTime OAuth](https://wakatime.com/oauth) and copy the OAuth token shown there. This is the token the generator uses to read your statistics.

> WakaTime uses two different credentials for these tasks. The editor plugin uses your WakaTime API key to send coding activity. The generator uses the OAuth token to read that activity. Do not substitute the plugin API key for the OAuth token.

The environment variable and secret are named `WAKATIME_API_KEY` for compatibility with the current code, but the value must be the OAuth token.

## Running the Generator Locally

This section is optional. If you only want GitHub Actions to build the SVG, skip to [Publishing the SVG with GitHub Actions](#publishing-the-svg-with-github-actions); the hosted runner already has Node.js.

1. Install the current LTS version of Node.js from [nodejs.org](https://nodejs.org/), or check that your existing installation is version 20.6 or newer. After installation, open a new PowerShell window and confirm the versions:

   ```powershell
   node --version
   npm --version
   ```

2. Get a local copy of your profile repository. Clone it with GitHub Desktop, or select **Code → Download ZIP** in your profile repository and extract the ZIP. In File Explorer, open the extracted repository folder, right-click an empty area, and choose **Open in Terminal**.

3. Copy the example environment file:

   ```powershell
   Copy-Item .env.example .env
   ```

4. Open `.env` and replace the example values:

   ```dotenv
   API_LEAGUE_KEY=your-api-league-key
   GH_API_TOKEN=your-github-token
   WAKATIME_API_KEY=your-wakatime-oauth-token
   ```

   Do not include quotation marks around the values. The `.env` file is ignored by Git; keep it private. The WakaTime value here is the OAuth token, not the API key used by the editor plugin.

5. Install the project dependencies and generate the SVG:

   ```powershell
   npm install
   npm run build
   ```

6. Open `output/neofetch.svg` in a browser to review the result.

`npm run build` loads `.env` and runs `generate-svg.js`. The workflow supplies `STREAK_SVG_PATH` automatically. For a local build, that variable is optional: if unset, the generator fetches streak data directly. You can set it to a local streak SVG file if you want to provide one yourself.

## Publishing the SVG with GitHub Actions

### Add repository secrets

In your profile repository—the one named after your GitHub username—open **Settings → Secrets and variables → Actions**. Select **New repository secret**, enter the first name and value from the table, and save it. Repeat for all three secrets:

| Secret name | Value |
| --- | --- |
| `API_LEAGUE_KEY` | Your API League API key |
| `GH_API_TOKEN` | Your GitHub personal access token |
| `WAKATIME_API_KEY` | Your WakaTime OAuth token |

![Add repository secrets](./secret-vars.png)

These can be the same as local `.env` values. GitHub masks secrets in logs, but never print them intentionally. Do not put secret values in `README.md` or commit them to the repository.

### Enable GitHub Pages

In your profile repository, open **Settings → Pages → Build and deployment**, set **Source** to **GitHub Actions**, and save. The workflow has the `pages: write` and `id-token: write` permissions needed to deploy.

![](./ghpages.png)

### Run the workflow

The workflow is `.github/workflows/build-svg.yml`. After it has been committed to the default branch, open **Actions**, select **Build README SVG**, select **Run workflow**, choose the default branch, and start the run. It is also scheduled every 12 hours using the `0 */12 * * *` cron expression (UTC).

There is no `push` trigger in the current workflow. Pushing code changes does not immediately generate or deploy a new SVG; use **Run workflow** to test a change, or wait for the next scheduled run.

![Run workflow](./run-workflow.png)

The build job creates `output/neofetch.svg` and uploads the `output` directory as a Pages artifact. The deploy job publishes that artifact. A successful deployment updates the file served by GitHub Pages, but does not add the generated SVG to the Git repository.

The profile README points to the deployed SVG. If the README continues to show an older image after a successful deployment, open the Pages URL directly or use a cache-busting query string, for example:

```text
https://YOUR_USERNAME.github.io/YOUR_USERNAME/neofetch.svg?v=1
```

Change the query value when checking a fresh deployment. GitHub's image cache may take time to refresh.

## Customizing the Profile Card

Edit `getUserData()` function in `generate-svg.js` to update static items shown on the card, such as operating systems, frameworks, role, and status.

Dynamic values — GitHub profile information, WakaTime data, and streak statistics — are fetched at build time.

The SVG layout and styling are assembled later in the same file. `generateSVGArt()` positions the ASCII portrait; `generateSVGText()` lays out the profile sections. The current SVG canvas is 2500 by 1282 pixels. If you add many more profile rows, review the text positions and spacing so the content still fits.

The README image uses the GitHub Pages URL. If you deploy the SVG somewhere else or change the output filename, update that image URL as well.

## Troubleshooting

### The workflow does not run when I push

That is expected with the current triggers. Use **Actions → Build README SVG → Run workflow** to start it manually. To run it on pushes, add a `push` trigger to `.github/workflows/build-svg.yml`.

### WakaTime returns `401 Unauthorized`

Check that `WAKATIME_API_KEY` in **Settings → Secrets and variables → Actions** contains the OAuth token from WakaTime, not the API key from account settings. Updating `.env` locally does not change the GitHub Actions secret.

### WakaTime returns no editors or languages

The token can have permission to read stats while those stats are hidden from public display. In WakaTime, open **Edit Profile** and enable public display for editor and language usage. The API response includes `is_editor_usage_visible` and `is_language_usage_visible`; both need to be `true` for the expected data to be returned.

### WakaTime reports `0 secs`, but the dashboard shows time

Check the API response for `is_up_to_date` and `percent_calculated`. WakaTime can return a temporary `0 secs` value while it calculates stats. If `is_up_to_date` is `false`, the zero may not be the final total. Wait for the API calculation to finish and run the workflow again.

### Pages deployment fails with `404 Not Found`

Confirm that GitHub Pages is enabled and **Settings → Pages → Build and deployment → Source** is set to **GitHub Actions**. The workflow must also retain its `pages: write` and `id-token: write` permissions.

### The deployed SVG looks unchanged

Confirm that both the build and deploy jobs succeeded in the Actions run. Open the Pages URL directly with a cache-busting query string; a successful Pages deployment does not commit the generated file into the repository, and GitHub may cache images displayed in the profile README.

### I see `punycode` or `url.parse()` deprecation warnings

These warnings come from Node.js dependencies used by GitHub Actions. They are not generator errors. If the artifact uploads and the Pages deployment succeeds, the warnings did not prevent that run from publishing.

Once the secrets are configured and Pages is enabled, the workflow takes care of generating and publishing the SVG.

---

Have fun! 🍺
