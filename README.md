# FinTree Counseling Landing Page

A responsive, single-screen landing page for FinTree Education's CFA counseling campaign.

## Live site

https://fintree-counseling.media415658.chatgpt.site/

## Project structure

```text
dist/
  index.html       Page markup and Calendly CTA
  styles.css       Responsive layout and brand styling
  assets/          FinTree artwork and F37 font files
.openai/
  hosting.json     Existing ChatGPT Sites deployment configuration
```

## Run locally

No build step or package installation is required. Serve the `dist` directory with any static web server.

For example:

```bash
npx serve dist
```

Then open the local URL printed in the terminal.

## Deploy

This is a static site. Configure the hosting platform's publish/output directory as `dist` and leave the build command empty.

Typical settings:

- Publish directory: `dist`
- Build command: none
- Runtime: static HTML/CSS

The booking button currently links to:

https://calendly.com/inquire-fintreeindia/30min

## Font licensing

The repository includes the F37 Grotesc font files used by the current design. Confirm that the deployment and distribution are covered by FinTree's font licence before publishing from another host.

