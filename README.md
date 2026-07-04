# Ukraine NGOs & Volunteers

Static Hugo site. Orgs and fundraisers are plain YAML files — no code changes needed for day-to-day updates.

## Structure

```
data/orgs/          one YAML file per org or individual (stable, rarely changes)
data/fundraisers/   one YAML file per fundraiser (churns constantly)
templates/          copy-paste templates for new entries
content/_index.md   intro text
layouts/            Hugo templates
assets/             CSS + hero image
```

## Day-to-day: adding a fundraiser (works from the GitHub mobile app)

1. Open `templates/fundraiser-template.yaml`, copy the contents
2. Create a new file in `data/fundraisers/` named `YYYY-MM-orgid-shortname.yaml`
3. Paste, fill in the fields, commit to `main`
4. The Action rebuilds and deploys automatically (~1 min)

When a fundraiser finishes: set `status: completed` and add the `report:` link.
It moves to the collapsed "Completed & past" section — the org's public track record.

If you forget: anything past its `expires:` date drops out of "Live" automatically
at the next daily rebuild (03:17 UTC cron).

## Adding or editing an org

Create/edit a file in `data/orgs/`. Required: `id`, `name`, `type`, `status`
(`active` or `inactive`), `description`. Everything else is optional.
Update `last_verified` whenever you re-check an entry.

`type` is one of:

| type               | section                        | registration link points to        |
|--------------------|--------------------------------|------------------------------------|
| `ua-ngo`           | Ukrainian registered NGOs      | Opendatabot                        |
| `ua-volunteer`     | Individual Ukrainian volunteers| (usually none)                     |
| `foreign-ngo`      | Foreign-based organisations    | Charity Commission, IRS 501(c)(3), or national equivalent |
| `foreign-volunteer`| Foreign volunteers             | (usually none)                     |

Foreign org/volunteer sections only render once they have at least one entry.

## Setup (once)

1. Create a GitHub repo, push this directory
2. Repo Settings → Pages → Source: **GitHub Actions**
3. Edit `hugo.toml`: set `baseURL` and `contact_x`
4. Custom domain (optional): Settings → Pages → Custom domain, then set DNS
   (CNAME to `<user>.github.io`) and update `baseURL`

## Local preview

```
hugo server
```

Requires [Hugo extended](https://gohugo.io/installation/) ≥ 0.146.

## Public submissions

Issue forms live in `.github/ISSUE_TEMPLATE/`:

- **Submit a fundraiser** — for orgs already on the list
- **Suggest an organisation** — new orgs/volunteers, evidence required
- **Report a correction** — dead links, suspected grifters

Fundraiser flow: submitter fills the form → you review the evidence →
add the `approved` label → a workflow opens a PR with the generated YAML →
you merge → live. Two manual gates, nothing publishes on its own.

Org suggestions and corrections stay manual: read the issue, edit the
YAML yourself if satisfied.

One-time setup: create an `approved` label in the repo, and under
Settings → Actions → General, allow GitHub Actions to create pull requests.

## Creators page

`/creators/` lists Ukrainians selling their work. Entries live in
`data/creators/` (template in `templates/creator-template.yaml`).
House rule: entries need a real storefront OR a personal vouch from
someone who has bought from them. Public submissions (issue form) require
a storefront; vouch-listing is maintainer-only. DM-order entries are
flagged as having no buyer protection.

## Languages

The site is multilingual: EN (default, at /), UA, FR, PL, DE, RU (at /ua/, /fr/, ...).
Switcher is top-right of the hero.

What's translated per language:
- UI strings: `i18n/<lang>.toml`
- Page intros: `content/**/_index.<lang>.md`
- Verification guide: `layouts/partials/verify/<lang>.html`

Entry descriptions in `data/orgs/` stay English (32 entries x 6 languages is
not maintainable by hand). If you want a translated description for a specific
entry, add e.g. `description_ua:` and extend org-card.html to prefer it.

To add a language: add it to `hugo.toml [languages]`, create `i18n/<lang>.toml`,
the content files, and `layouts/partials/verify/<lang>.html`.

## PayPal links

Give an org a `paypal: ["email@example.com"]` list and cards render direct
PayPal payment-page links (legacy webscr _donations flow) instead of showing
raw email addresses. If someone has a PayPal.Me handle, prefer putting it in
`links.donate` — paypal.me is the supported, modern flow; webscr is legacy
and could be retired by PayPal at some point.

## Scammers & who-to-follow pages

- `/scammers/` — entries in `data/scammers/`. HOUSE RULE: public, linkable
  documentation only, and summaries attribute allegations to their source
  ("documented by X"). This materially reduces defamation exposure but does
  not remove it; you are the publisher.
- `/follow/` — entries in `data/follow/`. Journalists, OSINT, fact-checkers.
- Templates for both in `templates/`. A "Report a scammer" issue form exists;
  reports stay manual (never auto-publish accusations).

## Card extras

- `warning:` on any org shows red flagged text (negative feedback received).
- `links.monobank` / `links.privat` render payment links with a hover tooltip
  noting they may not work outside Ukraine (title attribute; invisible on
  touch devices, so the verify guide remains the primary warning channel).
- `links.linktree` gets a tree icon.
- `handles` accepts facebook, telegram, whatsapp, instagram, tiktok, signal
  (bare handle or full URL) on orgs, creators, and follow entries.
