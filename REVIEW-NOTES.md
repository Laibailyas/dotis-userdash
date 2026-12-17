# Dotis dashboard update

Deploy this folder's contents at the root of its own Vercel project. Keep all assets and configuration files together.

## Version 11

- Keep Save for later and Trust history side by side, with smaller icons and compact padding.
- Adjust the header count badges for clearer spacing and legibility.
- Prevent keyboard activation of nested campaign actions from opening the report.

## Latest interface changes

- Added local DM Sans fonts and a condensed heading fallback. Anton remains the preferred heading font.
- Standardized export control typography and icon sizing.
- Improved chart tab padding and spacing.
- User dashboard: aligned the overview cards, moved the timeframe selector into the chart header, compacted submissions, and replaced rotated campaign chart labels with readable horizontal rows.
- User dashboard: added an overview chart fallback when the external chart library is unavailable and restored the Verified proof badge wording.

## Verification

JavaScript syntax was checked. Local rendered layouts were checked with a Qt WebEngine browser at desktop and narrow widths, including overview, campaigns, profile, and admin overview. External font and chart services were unavailable in this local test, so the bundled font and chart fallbacks were exercised. Live Vercel deployments were not changed.

## Earlier implementation notes

# Dotis user dashboard review

The dashboard remains a static demo. Deploy the contents of this folder at the root of the user dashboard Vercel project. Keep `vercel.json` and `assets/` together with `index.html`.

## Feedback addressed

- DM Sans interface labels and controls at 14px, normal tracking. Anton remains for headings.
- Public /c/<slug> routes load the landing page with a header image, campaign information and Contribute / Download Dotis actions. The example built-in campaigns use short links. The download action currently points to dotis.ai.
- Profile notification controls have spacing.
- The month-end allocation is labelled separately from points earned.
- Verified demo donations open individual, clearly marked sample PDFs.
- Profile and submission lists use the same records, dates and statuses.
- Campaign form required labels stay with their stars.
- Identifier recovery modal removes the stray decorative bar.

## Integration still required

Recovery cannot send email in this static prototype. A production account backend and email provider are still required for real delivery and verification. The frontend includes a recovery-code demonstration. The interface now reports this limitation honestly.

New campaigns currently use local browser storage. Sharing custom campaign data can produce a longer link. Short, publicly resolvable links for newly published campaigns require a shared backend or a published campaign registry. The built-in /c/ examples do not need that service. Admin and user localStorage only sync when served from the same origin. Production approval and account data require a shared authenticated backend.

## Verification

JavaScript syntax and local HTTP responses for the route, assets and sample PDFs were checked. Full browser visual testing was unavailable because the local Chromium binary was missing. These files have not been deployed.

## Frontend recovery demo
Use **Forgot your identifier?** on the login screen to preview an email or enter a recovery code. Generate, copy or download a code from **Profile → Account recovery** while signed in. Codes are single-use in the demo and stored as hashes in this browser. No email is sent. Local storage is not a secure account system and codes cannot be verified on another device.

## Proof design and recovery scrollbar
The seven additional demo proof PDFs now reuse the original two-page PDF artwork and layout. Record-specific details are updated; unavailable fields are marked not recorded. The original PDF is unchanged. The recovery dialog now prevents horizontal scrolling and uses a neutral vertical scrollbar when needed.

## Typography correction

Source CSS and generated style rules now use a 14px minimum for text declarations, normal tracking and DM Sans for interface text. Anton remains for headings. Standalone IDs and numeric values in code-style fields can use DM Mono. Browser visual verification remains outstanding.

## Interface hierarchy and spacing

Card headings, modal titles, record names and body text use distinct sizes. Interface labels use sentence case where practical. Close controls share a 20px icon within a 40px target. Recovery dialog copy and spacing were simplified. The user submission rows wrap within the card and stack on narrow cards.

JavaScript syntax and local asset references were checked. A visual browser run could not be completed in this environment.
