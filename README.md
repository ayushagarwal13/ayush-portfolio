# Ayush Agarwal — AI Engineer Portfolio

This is a self-contained static portfolio. All artwork, styles, and JavaScript are embedded in `index.html`. No backend, npm install, API key, or build command is required.

## Local preview
Open `index.html` in Chrome.

## Deploy with Netlify
1. Create an empty GitHub repository (suggested name: `ayush-portfolio`).
2. Commit `index.html`, `netlify.toml`, and this README at the repository root.
3. Push the main branch to your new GitHub repository.
4. In Netlify, import that GitHub repository. Use root as the base/publish directory and leave the build command empty. The included `netlify.toml` sets the publish directory to `.`.
5. Publish, then open the production URL and test mobile layout, navigation, theme, project details, resume summary, and GitHub feed.

The script fetches public repositories from the GitHub API only as needed; it has no embedded credentials. A failure or rate limit leaves the curated project links available.

To update the portfolio, edit `index.html`, commit and push to the connected branch.
