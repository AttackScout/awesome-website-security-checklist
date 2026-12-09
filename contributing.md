# Contribution Guidelines

Thank you for helping keep this list useful. Please follow these rules.

## What belongs here

- Tools and guides that check what anyone on the Internet can see of a website: headers, TLS, email authentication, DNS, subdomains, `security.txt`, `robots.txt` and exposed files.
- Free to use, at least for one domain, without a sales call. Open source tools must be maintained (a commit or release in the last two years) and not archived.
- Public information only: nothing that needs credentials on the target or exploits a vulnerability.

## What does not belong here

- Paid products with no free tier, trials that need a card, and lead forms.
- Duplicates: one entry per tool.
- Self-promotion beyond one entry per project, at its natural place.

## How to add an entry

- One pull request per entry, with a title such as `Add tool-name`.
- Put it in the right section. Order inside a section is by relevance, then by name.
- Format: `- [Name](https://link) - Description.` The description starts with a capital letter, ends with a period, stays under 120 characters and is neutral (no "best", no "awesome").
- Check that the link works and points to the canonical page.
- The CI runs [awesome-lint](https://github.com/sindresorhus/awesome-lint) and a link check on every pull request: keep it green.

## Removal

Open an issue or a pull request if an entry is broken, no longer free, or archived.

## Code of conduct

Be kind and assume good faith.
