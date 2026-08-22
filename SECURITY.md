# Public Website Security Notes

This repository is a static public website. It should contain only information that is appropriate for indefinite public disclosure.

## Do not commit

- Passwords, API tokens, private keys, SSH keys or `.env` files.
- Personal phone numbers or private email addresses unless intentionally public.
- Exact duty locations, shift details, internal directories or internal organizational structure that is not already approved for public release.
- Case details, evidence, screenshots, identifiers, internal hostnames, network ranges or tool configuration used in investigations.
- Metadata-rich original images that may reveal location, device or capture information.
- Private documents, certificates, ID scans or resumés containing unnecessary personal data.

## Repository hygiene

- Enable GitHub secret scanning where available.
- Require MFA on the GitHub account.
- Use a dedicated public-facing email/profile if contact information is later added.
- Review Git history before making a previously private repository public; deleting a file in a later commit does not remove it from earlier history.
- Keep third-party dependencies at zero unless they are genuinely needed and reviewed.

## GitHub Pages limitation

GitHub Pages does not provide arbitrary response-header configuration for a simple static repository. This project therefore uses a document-delivered Content Security Policy for supported directives, but security headers that require HTTP response headers must be configured through a fronting service/CDN if you later require them.
