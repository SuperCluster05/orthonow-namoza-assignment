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

## Loom Walkthrough Outline

1. GTM schema decisions - 2 minutes
   - Explain why each interaction has its own event.
   - Explain that multi-step booking form tracking requires custom front-end dataLayer pushes.
   - Show how GA4 Funnel Exploration uses step-level events.

2. Landing page demo - 3 minutes
   - Open `index.html`.
   - Submit the form.
   - Show the thank-you state.
   - Show `window.dataLayer` in the console and confirm the event fires only on submit.

3. Integration design - 3 minutes
   - Explain the landing page backend endpoint, HubSpot phone lookup/update, Karix WhatsApp send, and Google Ads conversion flow.
   - Call out phone-number deduplication as the biggest data risk.
   - Explain monitoring for the 2-minute WhatsApp SLA.

## PageSpeed Notes

The landing page is intentionally lightweight:

- No external JavaScript.
- No web fonts.
- No images.
- Inline CSS and JavaScript.
- Minimal DOM and no render-blocking third-party assets.

For submission, run PageSpeed Insights on the hosted version and add a screenshot to the repository.
