# 02-website

The public site and landing pages: code, copy drafts, and deploy notes.

## What belongs here

- Site source code (when built, likely as a subfolder per site or page)
- Landing page copy drafts before they go live
- Deploy and hosting notes (registrar, DNS, host, how to publish)

## Hard gate before anything ships

Every page must pass the Texas naming rule in [CLAUDE.md](../CLAUDE.md):
"bookkeeping" everywhere, never "accountant," "accounting," or "auditor."
Also confirm no page offers an excluded service (tax prep, payroll, AP/AR)
and that pricing copy reflects ACH autodraft on the 1st, not invoicing.

## Index

- index.html: the live site (reliefprosbooks.com)
- privacy.html: privacy policy (/privacy), linked from every footer. Added 2026-09-05 for the Argus audit.
- styles.css: the only stylesheet. No inline style attributes anywhere (the CSP forbids them); use the utility classes at the bottom of the file instead.
- crm/index.html: private door to Relief Pros HQ at /crm. Noindex, linked from nowhere public. See [07-crm/DEPLOY.md](../07-crm/DEPLOY.md)

## Related

- Positioning and messaging source material: [03-marketing/](../03-marketing/README.md)
- Company facts the site states (name, services, service area): [00-company/](../00-company/README.md)
