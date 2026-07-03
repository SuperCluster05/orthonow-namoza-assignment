# OrthoNow Namoza Developer Assignment

Submission for the Namoza Developer - Position 1 assignment.

## Files

- `task-1-gtm-schema.md` - GTM event schema, booking funnel tracking plan, dataLayer JSON, and Google Ads conversion recommendation.
- `index.html` - Single-file consultation landing page built with HTML, CSS, and vanilla JavaScript.
- `task-3-integration.md` - 300-400 word HubSpot, Karix WhatsApp, and Google Ads integration architecture.

## How To Run The Landing Page

Open `index.html` directly in a browser. No server, build step, framework, or dependency is required.

To test the dataLayer event:

1. Open the browser console.
2. Fill in Name and Phone.
3. Submit the form.
4. Run:

```js
window.dataLayer
```

The latest event should be `consultation_form_submitted`.

## PageSpeed Notes

The landing page is intentionally lightweight:

- No external JavaScript.
- No web fonts.
- No images.
- Inline CSS and JavaScript.
- Minimal DOM and no render-blocking third-party assets.

For submission, run PageSpeed Insights on the hosted version and add a screenshot to the repository.


