# Turbo Issue #1464 Reproduction

Minimal reproduction project for [hotwired/turbo#1464](https://github.com/hotwired/turbo/issues/1464)

## Problem

Turbo incorrectly evaluates `<style>` tags inside `<noscript>` elements during navigation, causing unintended style application.

## Setup

```bash
npm install
npm start
```

Then open http://localhost:3000 in your browser.

## How to Reproduce

1. Open http://localhost:3000 in your browser
2. You should see a green box with text "This content should ALWAYS be visible"
3. Click on "Navigate to Page 2"
4. Click "Go back to Index" or use browser back button
5. **BUG**: The green box disappears because the `<noscript><style>` was incorrectly evaluated

## Expected Behavior

The green box should remain visible after navigation because the `display: none` style is inside a `<noscript>` tag and should never be evaluated when JavaScript is enabled.

## Files

- `index.html` - Main page with `<noscript>` containing problematic styles
- `page2.html` - Navigation target page
- `server.js` - Simple static file server
