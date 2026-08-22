# Sandip Karki — Static Professional Blog/Profile

A privacy-conscious, dependency-light static website designed for GitHub Pages.

## Why this version is safer for a public site

- No analytics, cookies, trackers, external fonts, CDN assets or third-party JavaScript.
- No contact form or backend endpoint.
- No precise workplace/unit location in the public page.
- No private email, phone number, internal system detail or investigative case information.
- Content Security Policy is supplied through a `<meta>` tag for restrictions that browsers support in document-delivered CSP.
- `referrer=no-referrer` reduces outbound referrer leakage.
- All visual assets are local SVG files that can be audited in the repository.
- External profile links are intentionally not included until you choose accounts that are safe to publish.

## Folder structure

```text
.
├── index.html
├── 404.html
├── .nojekyll
├── README.md
├── SECURITY.md
└── assets
    ├── css/style.css
    ├── js/main.js
    └── img/*.svg
```

## Publish on GitHub Pages

This build is configured for the existing production URL:

`https://ersandipkarki.github.io/Introduction/`

1. Use the existing GitHub repository named `Introduction`.
2. Replace the current site files in the repository root with the contents of this folder.
3. Commit and push to the branch used by GitHub Pages.
4. In GitHub: **Settings → Pages**.
5. Under **Build and deployment**, keep **Deploy from a branch**.
6. Select the publishing branch and `/ (root)`, then save.
7. Verify the live site at the production URL above.

The home page intentionally uses relative asset paths so it works correctly beneath the `/Introduction/` project path. The 404 page uses the known project base path so nested missing URLs still load the site styles correctly.

## Before publishing

Review every sentence as public information. Anything placed on GitHub Pages can be indexed, copied, archived and redistributed.

If you add LinkedIn, GitHub, email or other public links, use only accounts/addresses you intentionally want indexed. Avoid publishing organization-internal email addresses unless policy expressly permits it.

## Adding blog posts later

For a small static site, add a `posts/` directory and link articles manually. If the number of posts grows, consider GitHub Pages with Jekyll while keeping the same privacy principles.
