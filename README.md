# website-launch-checklist

A Claude Code skill that audits a website against a 38-point pre-launch checklist and returns a report with evidence for every point.

The skill instructions (`SKILL.md`) are written in French, and Claude writes the report in French. The checklist itself applies to any website, whatever the framework.

## Contents

- [Why this exists](#why-this-exists)
- [The 38 checks](#the-38-checks)
- [Installation](#installation)
- [Usage](#usage)
- [How the audit runs](#how-the-audit-runs)
- [The report](#the-report)
- [What blocks a launch](#what-blocks-a-launch)
- [Limits](#limits)
- [Customizing](#customizing)

## Why this exists

A site can run without errors locally and still ship with an API key in the browser bundle, an empty social preview, or the framework's default 404 page. It can also let a visitor open `/admin`, read another customer's order, or change a price before paying. These problems are cheap to fix before launch and embarrassing or costly after it.

The checklist is short enough to run every time, and the skill makes Claude run all of it, in order, with proof, instead of relying on memory.

## The 38 checks

### Legal and trust

| # | Check | What is verified |
|---|-------|------------------|
| 1 | Privacy policy | The page exists, is linked from the footer of every page, and its text matches what the code does (forms, analytics, cookies, third parties). A policy that says "no cookies" while a third-party script sets one is a failure. |
| 2 | Terms and legal notices | The page exists and is linked. For a French site: legal notices (publisher, host, contact), terms of sale if something is sold, terms of use if a service is offered. |
| 3 | Cookie consent banner | Cookies and third-party scripts that load are listed from the network tab and browser storage. Non-essential trackers must be blocked until consent, and refusing must be as easy as accepting. With no non-essential tracker, the check is marked not applicable. |

### Security

| # | Check | What is verified |
|---|-------|------------------|
| 4 | No frontend secrets | Source code and the built browser bundle are searched for API keys, tokens, passwords, database URLs and private keys. Publicly exposed environment variables (`NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`) are reviewed. `.env*` files must be ignored by git and absent from its history. Keys that are public by design are accepted and noted as such, and should be restricted to the project's domain or app when the service allows it. |
| 5 | HTTPS enforced | HTTP redirects to HTTPS, the `Strict-Transport-Security` header is set, and no resource loads over `http://`. What can only be tested on the real domain is marked for confirmation in production. |

### SEO and sharing

| # | Check | What is verified |
|---|-------|------------------|
| 6 | Meta titles and descriptions | Every page has a unique, meaningful `<title>` (about 50 to 60 characters) and meta description (about 120 to 160 characters). Duplicates and framework defaults are listed. |
| 7 | Social preview image | `og:image` at 1200×630, `og:title`, `og:description` and `twitter:card` are present. The image URL is absolute and returns 200. |
| 8 | Favicon | Present, served with a 200, with an `apple-touch-icon`, and not the framework's default icon. |
| 9 | Sitemap and robots.txt | `/sitemap.xml` lists every public page with the production URL (not `localhost`, not zero entries). `/robots.txt` allows the intended indexing and points to the sitemap. No leftover development `noindex`. |

### Images and performance

| # | Check | What is verified |
|---|-------|------------------|
| 10 | Image alt text | Meaningful images have a descriptive `alt`. Decorative images have `alt=""`. Every `<img>` without an `alt` attribute is listed. |
| 11 | Image compression | Modern formats (WebP or AVIF), dimensions matched to display size, no oversized files. The heaviest images are listed with their weight. |
| 12 | Page load speed | Measured on the production build, with Lighthouse when available. The report gives LCP, CLS, total page weight and JavaScript size, and names what blocks rendering. |

### Accessibility and display

| # | Check | What is verified |
|---|-------|------------------|
| 13 | Color contrast | WCAG AA: at least 4.5:1 for normal text, 3:1 for large text and interface elements, in light and dark themes when both exist. Ratios are computed from the real colors. |
| 14 | Mobile responsiveness | Tested at 375 px, 768 px and desktop width: no horizontal scroll, readable text, tap targets around 44 px, a usable menu, and a `viewport` meta tag. |

### Robustness

| # | Check | What is verified |
|---|-------|------------------|
| 15 | Custom 404 page | An unknown URL returns a real 404 status (not 200) and a page in the site's design with a link back. |
| 16 | Broken links | All internal links and anchors are crawled, and external links are tested. Each broken link is listed with the page it sits on, along with `href="#"` placeholders. |
| 17 | Form validation | Client side (required fields, formats, clear error messages tied to their field) and server side. Empty, invalid and valid submissions are all tested. |
| 18 | Spam protection | Every public form, including signup, has at least one defense: honeypot field, rate limiting, minimum delay or captcha. With no form, the check is marked not applicable. |

### Measurement and conversion

| # | Check | What is verified |
|---|-------|------------------|
| 19 | Analytics | A measurement tool is installed, loads in production, and is consistent with checks 1 and 3 (declared in the privacy policy, gated by consent when required). Choosing not to measure is recorded as a decision, not a failure. |
| 20 | Single clear CTA | On each key page, the main action is identified. It must be visible without scrolling, worded with a verb, and not compete with other buttons of the same visual weight. The exact button text is quoted. |

### Abuse resistance

Anything sent by the browser can be forged, so these checks look at what the server enforces. Each one combines reading the server code with trying the abuse in a test environment.

| # | Check | What is verified |
|---|-------|------------------|
| 21 | Admin access | `/admin` and its API routes are refused to visitors and ordinary accounts, with the role checked on the server. |
| 22 | Other users' data | Changing an ID in a URL or API call never reads, edits or deletes someone else's data. With Supabase, RLS is active and correct on every exposed table. |
| 23 | Role set at signup | A `role` or `isAdmin` field added to the signup or profile request is ignored. |
| 24 | Login brute force | Passwords, one-time codes and resets have a server-side attempt limit. Codes are single use and expire quickly. |
| 25 | Exposed files | `/.env`, `/.git`, backups and database dumps are not served. The response content is checked, not only the status. |
| 26 | Price tampering | The server recomputes the total from its own prices and never trusts the amount sent by the client. |
| 27 | Invalid quantities | Negative, zero, decimal, huge and non-numeric quantities are rejected by the server. |
| 28 | Fake payment confirmation | Orders are validated by a signed webhook or a check with the payment provider, never by the success page. Repeated events are processed once. |
| 29 | Coupon reuse | Usage limits hold in the database, including under simultaneous requests. |
| 30 | Script injection (XSS) | A script saved in a username or any text field is displayed as text everywhere, including the admin area and emails. |
| 31 | File uploads | The server checks the real file content, limits its size, renames it and stores it where it cannot execute. |
| 32 | SQL injection | All queries are parameterized, including raw queries made through an ORM. |
| 33 | AI prompt injection | The prompt holds no secret, the AI's tools have no more rights than the signed-in user, its output is escaped, and usage is capped. |

API keys visible in the browser are covered by check 4.

### Service settings

These settings often live in a dashboard rather than in the code. Claude reads them when it has access. Otherwise the check is marked "to confirm", with the exact setting to look at.

| # | Check | What is verified |
|---|-------|------------------|
| 34 | Account settings | Email confirmation, minimum password length, rejection of leaked passwords when the service offers it, and sessions that expire. |
| 35 | Redirects | Redirect parameters, especially after login, never send visitors to another domain. The auth provider only allows the project's own URLs. |
| 36 | File storage | Private files are refused to visitors and to other signed-in users. Buckets cannot be listed or written to without permission. Public site images may stay public. |
| 37 | Code repository | Secret scanning, main branch protection and vulnerable dependency alerts are on. The package manager's audit is run. |
| 38 | Domain and payments | The domain has a transfer lock and automatic renewal. If the site takes payments, the provider's fraud checks are on. |

## Installation

Requirements: [Claude Code](https://claude.com/claude-code) and git.

Clone the repository into your personal skills folder.

macOS and Linux:

```bash
git clone https://github.com/ludwigmrs/website-launch-checklist.git ~/.claude/skills/website-launch-checklist
```

Windows (PowerShell):

```powershell
git clone https://github.com/ludwigmrs/website-launch-checklist.git "$env:USERPROFILE\.claude\skills\website-launch-checklist"
```

The skill is available in every project from the next session. To install it for a single project only, clone it into that project's `.claude/skills/` folder instead.

To update:

```bash
git -C ~/.claude/skills/website-launch-checklist pull
```

## Usage

From the folder of a website project, type:

```
/website-launch-checklist
```

Claude also loads the skill on its own in these situations:

- A site or public page is about to be deployed, published, put in beta or pushed to a host.
- You ask for an audit or a pre-launch check, or questions such as "is the site ready?" or "can we go live?".
- A piece of work that created or changed public pages has just finished.

Automatic loading depends on Claude matching your request to the skill description, so it is likely but not guaranteed. For a guarantee, add a line to your `CLAUDE.md`, for example: "Before any deployment of a website, run the `website-launch-checklist` skill."

## How the audit runs

The skill sets six working rules.

1. **Verify, never assume.** Every check ends with evidence: a file and line, a command and its output, or a measurement in the browser.
2. **Run all 38 checks, in order.** A check that does not apply is marked "not applicable" with the reason. Nothing is skipped silently.
3. **Audit first, fix second.** The full report is delivered before any code changes, so you see the real state of the site. Fixes come after, for what you asked for or what clearly belongs to the task in progress.
4. **Check the built site.** Claude runs the production build and serves it locally, or uses a staging URL. Meta tags, sitemap, 404 status and headers can only be judged on what is served.
5. **Invent nothing legal.** When a legal page is missing, the skill reports it and proposes a structure. Company details, host and data-processing purposes come from you.
6. **Test abuse without damage.** Abuse tests run only on your own site, locally or in staging, with test accounts and the payment provider's test mode. In production, Claude stays with simple read requests unless you explicitly agree to more.

After fixes, each corrected check is verified again with the same evidence as in the audit, and the table is reissued. A check only becomes "OK" after that second pass.

## The report

The report opens with a one-line verdict, then the table of 38 checks, then the fixes sorted into three lists.

```
# Checklist de lancement : example.com (2026-12-08)

**Verdict : Pas prêt** : 21 OK, 2 à corriger, 4 à confirmer, 11 sans objet.

| # | Point | Statut | Preuve |
|---|-------|--------|--------|
| 1 | Politique de confidentialité | ✅ OK | `app/confidentialite/page.tsx`, liée dans le pied de page |
| 4 | Secrets côté client | ❌ À corriger | Clé `sk_live_…` dans `lib/paiement.ts:12` |
| 5 | HTTPS imposé | ⏳ À confirmer en prod | HSTS configuré, redirection non testable en local |
| 18 | Anti-spam | ➖ Sans objet | Aucun formulaire public |
| 22 | Données d'un autre utilisateur | ❌ À corriger | `GET /api/commandes/42` renvoie la commande d'un autre compte, `app/api/commandes/[id]/route.ts:8` |

## À corriger avant la mise en ligne (bloquant)
## À améliorer (non bloquant)
## À confirmer (en production ou dans les réglages)
```

The four statuses:

| Status | Meaning |
|--------|---------|
| ✅ OK | Verified, with evidence |
| ❌ À corriger | A problem was found; the report gives the location and a proposed fix |
| ⏳ À confirmer | Only testable on the real domain, or a setting Claude cannot access |
| ➖ Sans objet | Does not apply to this site; the reason is stated |

A secret that is found is never printed in full. The report shows its first characters and its location.

## What blocks a launch

Six findings prevent a "ready" verdict:

1. A secret exposed in frontend code (check 4)
2. A mandatory legal page missing (checks 1 and 2)
3. Trackers set without consent (check 3)
4. A form with no server-side validation (check 17)
5. An abuse from checks 21 to 33 that succeeds, or that the code clearly allows
6. A confirmed open redirect or an accessible private file (checks 35 and 36)

Everything else is ranked by its real impact on visitors and listed as an improvement.

## Limits

- The skill is a set of instructions for Claude, not a program. The quality of the audit depends on the tools available in the session: a browser tool for measurements, a shell for the build, Lighthouse for performance figures.
- HTTPS redirection, HSTS on the real domain and analytics in production cannot be fully tested locally. They are reported as "to confirm in production".
- The legal checks confirm that pages exist and match the site's behavior. They are not legal advice, and the legal references assume a French site.
- Dashboard settings (checks 34 to 38) can only be verified when Claude has access to the service. Otherwise you confirm them yourself.
- The abuse checks cover common attacks. They do not replace a professional penetration test.
- External link checks can report false failures when a site blocks automated requests.

## Customizing

Everything lives in `SKILL.md`. Common changes:

- **Add or remove a check:** edit the numbered list in the "Les 38 points" section, and update the count in the description and the report template.
- **Change what blocks a launch:** edit the sentence listing blocking findings under "Format du rapport".
- **Change the report language or layout:** edit the template in "Format du rapport".
- **Change when the skill loads:** edit the `description` field in the frontmatter. This field is what Claude reads to decide whether to load the skill.
