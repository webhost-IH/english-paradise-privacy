# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **static HTML repository** hosting privacy policy pages for "英文樂園" (English Paradise), an iOS educational app for English language learning aimed at children. There is no build process, no package manager, no test framework, and no external dependencies.

## Repository Contents

- **`privacy.html`** — Main privacy policy page covering data collection, local storage, advertising, and child privacy compliance.
- **`privacy-choices.html`** — User privacy choices page explaining how to manage ad settings, opt out of personalized ads, and request data deletion.

## Editing Conventions

Both HTML files are self-contained (inline CSS, no external stylesheets or scripts). When editing, maintain the following consistent style:

- **Font stack**: `-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`
- **Primary color**: `#1A237E` (dark blue, used for `h1`)
- **Accent color**: `#1565C0` (medium blue, used for `h2`, links)
- **Content width**: `max-width: 680px`, centered with `margin: 0 auto`
- **Language**: Pages are written in Traditional Chinese (zh-TW)
- **"Last updated" date**: Update the `<p class="last-updated">` line in both files whenever content changes

## Third-Party Services Referenced

- **Google AdMob** — advertising SDK used in the app
- **RevenueCat** — in-app purchase management
- **Contact email**: `webhost@inheart.tw`

## Deployment

Files are deployed as static HTML pages. No compilation or build step is needed — changes to the HTML files are ready to serve directly.
