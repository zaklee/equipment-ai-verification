# Security Policy

This repository contains documentation and one offline HTML tool. It has no
dependencies, no build step, and makes no network requests.

## Reporting a problem

If you find a security problem in the tool or an error in the checklists that
could lead to unsafe machine behavior, please open a GitHub issue with the
label `safety` or `security`. Do not include credentials, customer data, or
proprietary machine details in an issue. Describe the problem in generic
terms, the same way the exercises in this repository do.

## Safety note

The checklists and exercises here support engineering judgment. They do not
replace your machine's risk assessment, your company's safety procedures, or
applicable standards. Always verify control logic on the real machine under
your site's safety rules before production use.

## Pre-publish checks (maintainer)

Before each release the maintainer checks:

- No secrets in the working tree or git history (key, token, password
  patterns).
- No personal data (email addresses, phone numbers, addresses) in files or
  commit metadata; commits use the GitHub noreply address.
- No employer, customer, or product names from the maintainer's workplaces.
- The HTML tool stays self-contained: no external URLs, scripts, fonts, or
  network calls.
- Claims about the maintainer stay within verified facts.
