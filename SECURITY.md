# Security Policy

This application stores business data (orders, buyers' names and addresses, purchase costs) and holds an OAuth token with read access to an eBay seller account, so security reports are taken seriously.

## Supported versions

The project has no versioned releases. Only the latest commit on the `main` branch is supported; fixes are made there and are not backported. If you run a deployment, keep it up to date with `main`.

## Reporting a vulnerability

**Please don't report security vulnerabilities through public GitHub issues, discussions or pull requests.**

Report them privately through GitHub's private vulnerability reporting:

1. Go to the repository's [Security advisories](https://github.com/vinojcardoza/business-mvc-php/security/advisories/new) page.
2. Click **Report a vulnerability** and fill in the form.

If that isn't available, contact the repository owner through their [GitHub profile](https://github.com/vinojcardoza) and ask for a private channel, without including details of the vulnerability in the first message.

Please include:

- the type of issue (e.g. SQL injection, cross-site scripting, authentication bypass, token disclosure),
- the affected file(s), route(s) or commit,
- step-by-step instructions to reproduce it, and any proof-of-concept code,
- the impact: what an attacker could do and what access they would need (anonymous, or a logged-in user).

## What to expect

- We aim to acknowledge your report within **7 days**.
- We'll confirm whether the issue is accepted, keep you informed while a fix is prepared, and let you know when it is released.
- Once the fix is on `main`, we'll publish a GitHub security advisory. You'll be credited unless you'd rather stay anonymous.

This is a small project maintained in spare time, so please allow reasonable time for a fix before disclosing the issue publicly. There is no bug bounty.

## Scope

In scope: the code in this repository, including

- authentication and sessions (`src/Auth`): login, session fixation, the idle timeout, the `?next=` redirect after login,
- access control: any page or action reachable without logging in, other than `/login`,
- injection: SQL (Doctrine queries and DBAL), cross-site scripting in the Plates views, header injection,
- cross-site request forgery against the app's POST forms,
- the eBay integration (`src/Ebay`): OAuth state handling, exposure of the access/refresh token stored in `var/ebay/token.json`, or of the `EBAY_CLIENT_SECRET`,
- the shipped deployment configuration (`docker-compose.yml`, `nginx/`, `.htaccess`) exposing files outside `public/`, such as `.env` or `var/`.

Out of scope:

- vulnerabilities in third-party dependencies that are already publicly known (report those upstream; a pull request that updates the dependency is welcome),
- eBay's own APIs and services (report those to eBay),
- weaknesses that require an attacker who already has a valid login, server shell access or access to the database, unless they lead to more privilege than that,
- phpMyAdmin on port 8182 and the default credentials in `.env.example`, which are for local development only and must not be exposed publicly,
- missing security headers, rate limiting or best-practice findings without a demonstrated impact,
- denial-of-service attacks.

## Security notes for people running the app

- Serve the app over **HTTPS** only, and point the web server's document root at `public/`.
- Change every default password from `.env.example`, and keep `.env` out of the web root's reach (the included `.htaccess` blocks dotfiles on Apache).
- Don't expose phpMyAdmin or the database port to the internet.
- Make sure `var/` is writable by PHP but not served by the web server; the eBay token file is created with mode `0600`.
- The app protects its POST forms from cross-site submission with `SameSite=Lax` session cookies rather than CSRF tokens, so use a current browser.
- Never commit real eBay credentials or tokens. If you think a token or `EBAY_CLIENT_SECRET` has leaked, disconnect on the `/ebay` page, revoke the app's access in your eBay account settings, and rotate the client secret in the eBay developer portal.
