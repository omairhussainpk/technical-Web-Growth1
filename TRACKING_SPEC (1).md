# TRACKING_SPEC.md: GA4 + GTM lead attribution for support.monster

Page: `/ai-customer-support-stack-integration` (`index.html`).

Implementation: inline script at the end of `index.html`. Every event goes through one function, `push(name, extra)`.

- It always pushes to `window.dataLayer`, so GTM can read it.
- If `GTM_ID` is empty (default), it also calls `gtag('event', ...)` so GA4 receives the event directly (measurement ID `G-N3YH35PRDG`).
- If `GTM_ID` is set, GTM is injected and `gtag` is no longer called, so GA4 never receives an event twice. Remove the direct `gtag` snippet from the head when GTM takes over.
- `window.smTrack(name, extra)` exposes the same function for other scripts. `window.smConfirmBooking(source)` records a confirmed booking manually (for example from a `/thank-you` page).

## 1. Event schema

### Shared parameters (sent on every event)

| Parameter | Type | Example | Notes |
|---|---|---|---|
| `page_path` | string | `/ai-customer-support-stack-integration` | `location.pathname` |
| `page_category` | string | `ai_support_stack_integration` | Constant for this page. Other pages use their own value (`home`, `pricing`, `industry`, `integration`, `compare`) |
| `page_title` | string | `AI Customer Support & Stack Integration \| Support.Monster` | |
| `selected_solution` | string | `channels`, `line`, `both_voice_wa`, `embed`, `dispatch`, `not_selected` | Value of the solution select; `not_selected` until chosen |
| `selected_integration` | string | `salesforce`, `zendesk`, `shopify`, `genesys`, `bigquery_aws`, `custom_db`, `zoho`, `hubspot`, `freshdesk`, `dynamics365`, `not_selected` | Value of the CRM / database select |
| `utm_source`, `utm_medium` | string | `google`, `organic` | From the URL; otherwise derived from the referrer (see Attribution). Defaults `(direct)` / `(none)` |
| `utm_campaign`, `utm_term`, `utm_content`, `gclid` | string | | Default `(not set)` |

### Primary lead events (mark as GA4 key events)

| Event | Fires when | Extra parameters |
|---|---|---|
| `request_phone_callback` | The callback form is posted and the server answers HTTP 2xx. A failed POST does not count. | `lead_type: phone_callback`, `form_id: phone_callback`, `country_code` (for example `+92`) |
| `book_deployment_review` | Calendly sends `calendly.event_scheduled` to the page (the booking opens in the Calendly popup on this page), or `smConfirmBooking()` is called | `lead_type: deployment_review`, `lead_source` (`calendly_embed` or the value passed to `smConfirmBooking`) |

`book_deployment_review_click` (below) is the intent signal. Report booked reviews from `book_deployment_review` only.

### Interactive product triggers

| Event | Fires when | Extra parameters |
|---|---|---|
| `start_live_ai_demo` | Click on "Try the live AI agent" or "Talk to the AI first" | `demo_agent: home_demo`, `interaction_stage: cta_click`, `cta_location`, `cta_text`, `link_url` |
| `whatsapp_or_social_chat_click` | Click on the WhatsApp, Messenger or Instagram button | `channel` (`whatsapp`, `messenger`, `instagram`), `cta_location`, `cta_text`, `link_url` |

`start_live_ai_demo` currently fires on the click, not when the demo conversation begins. The demo widget on support.monster should fire a second event with `interaction_stage: demo_started`.

### Microconversions and diagnostics

| Event | Fires when | Extra parameters |
|---|---|---|
| `landing_page_view` | Page load, after attribution is resolved | |
| `book_deployment_review_click` | Click on any Calendly link | `meeting_duration_minutes: 30`, `cta_location`, `cta_text`, `link_url` |
| `cta_click` | Any other tracked CTA (for example "Request a callback" jump link) | `cta_location`, `cta_text`, `link_url` |
| `feature_button_click` | A capability or integration pill is clicked (also preselects the form) | `feature_name`, `cta_location`, `cta_text` |
| `form_start` | First focus inside the callback form | `form_id` |
| `solution_select` | Solution select changed | `selection` |
| `integration_select` | CRM / database select changed | `selection` |
| `form_error` | Phone validation failed | `form_id`, `field_name` |
| `callback_submit_failed` | The POST failed and the WhatsApp fallback was shown | `form_id` |
| `scroll_depth` | Once per page view at 25, 50, 75 and 90% | `percent_scrolled` |
| `comparison_table_view` | Comparison table 40% visible, once per page view | |
| `pricing_view` | Pricing section 40% visible, once per page view | |
| `callback_form_view` | Callback section 40% visible, once per page view | |
| `faq_view` | FAQ section 40% visible, once per page view | |

`cta_location` values: `header`, `hero`, `pricing`, `callback`, `final`.

### Attribution

- UTM parameters and `gclid` in the URL win. They are stored in `sessionStorage` (key `sm_stack_attr_v1`) and sent with every later event in the visit.
- With no UTMs the referrer is classified: Google, Bing, DuckDuckGo, Yahoo, Yandex or Baidu give `utm_medium: organic` and `utm_source` set to the engine; ChatGPT, Perplexity, Gemini, Claude or Copilot give `ai_referral`; any other external host gives `referral`; no referrer gives `(direct)` / `(none)`.
- No phone number, name or other personal data is placed in the data layer. Only the country code is sent.

### GA4 admin setup
1. Custom dimensions (event scope): `page_category`, `selected_solution`, `selected_integration`, `cta_location`, `lead_type`, `lead_source`, `channel`, `form_id`, `country_code`.
2. Key events: `request_phone_callback` and `book_deployment_review`.
3. GTM (when `GTM_ID` is set): one GA4 Configuration tag; one GA4 Event tag using `{{Event}}` as the event name, fired by Custom Event triggers; one Data Layer Variable per parameter above. To import conversions into Google Ads, also send the GA4 recommended `generate_lead` event from the same two triggers.
4. Link Search Console to GA4 (Admin → Product links) so queries can be joined to landing pages.

## 2. Working data-layer code

Simplified from `index.html` (function `push` and the callback form handler):

```js
window.dataLayer = window.dataLayer || [];

function push(name, extra) {
  var s = stack();                       // { selected_solution, selected_integration }
  var p = {
    page_path: location.pathname,
    page_category: 'ai_support_stack_integration',
    page_title: document.title,
    selected_solution: s.selected_solution,
    selected_integration: s.selected_integration,
    utm_source: ATTR.utm_source || '(direct)',
    utm_medium: ATTR.utm_medium || '(none)',
    utm_campaign: ATTR.utm_campaign || '(not set)',
    utm_term: ATTR.utm_term || '(not set)',
    utm_content: ATTR.utm_content || '(not set)',
    gclid: ATTR.gclid || '(not set)'
  };
  if (extra) Object.keys(extra).forEach(function (k) { p[k] = extra[k]; });

  var o = { event: name };
  Object.keys(p).forEach(function (k) { o[k] = p[k]; });
  window.dataLayer.push(o);                                   // read by GTM
  if (!GTM_ID && typeof window.gtag === 'function')           // direct GA4, never both
    window.gtag('event', name, p);
}

// Primary conversion: fires only after the lead is delivered
fetch(CALLBACK_ENDPOINT, { method: 'POST', headers: { 'Content-Type': 'application/x-www-form-urlencoded' }, body: body })
  .then(function (r) {
    if (!r.ok) throw new Error('http ' + r.status);
    push('request_phone_callback', {
      lead_type: 'phone_callback',
      form_id: 'phone_callback',
      country_code: f.cc.value            // no phone number in analytics
    });
  })
  .catch(function () { push('callback_submit_failed', { form_id: 'phone_callback' }); });

// Booking confirmation from the Calendly popup
window.addEventListener('message', function (e) {
  if (e.origin !== 'https://calendly.com' || !e.data || e.data.event !== 'calendly.event_scheduled') return;
  push('book_deployment_review', { lead_type: 'deployment_review', lead_source: 'calendly_embed' });
});
```

The Calendly popup script is loaded on the first hover, touch or focus on a booking link, so it does not affect Lighthouse. If it fails to load, the link opens Calendly in a new tab and only `book_deployment_review_click` is recorded for that visit.

**QA:** open the page with `?utm_source=test&utm_medium=cpc`, run `dataLayer` in the console, click each CTA, and confirm one event per click with the shared parameters. Submit the form and confirm `request_phone_callback` appears only after a successful response. Make a test booking in the popup and confirm `book_deployment_review`. GTM Preview and GA4 DebugView should match.

## 3. Diagnostics: 2,500+ impressions in Month 2, zero booked reviews

**Check 1: Is the traffic the right traffic? (Google Search Console)**
Filter Performance by the commercial pages and split by query, country and device. Look for: impressions dominated by brand or Bykea consumer queries, countries outside the target market, average position below 8, and CTR under 2% (snippet mismatch). Open Pages → Indexing and URL Inspection for the landing pages: indexed, Google-selected canonical equals the declared canonical, not "Crawled, currently not indexed". *Decision:* if the queries are informational or off-target, fix targeting; if CTR is low at good positions, rewrite titles and descriptions.

**Check 2: Does the click arrive and get measured? (GA4)**
In Explore, take sessions with `utm_medium = organic` on those pages and build the funnel: `landing_page_view` → `pricing_view` → `callback_form_view` → `form_start` → `request_phone_callback`, and beside it `book_deployment_review_click` → `book_deployment_review`. Compare organic sessions with GSC clicks (a gap over about 30% points to consent, tag or redirect loss). Confirm in DebugView that events fire once and that Calendly confirmations arrive. *Decision:* if many visitors click to book but `book_deployment_review` stays at zero, check the Calendly step (and that the confirmation message reaches the page); no `callback_form_view` means visitors never reach the form (content or speed); `form_error` and `callback_submit_failed` spikes mean form or endpoint problems.

**Check 3: On-page CRO and conversion path**
Review session recordings and heatmaps (Clarity or Hotjar) on mobile; confirm the primary CTA is visible without scrolling and tappable; test the booking popup and the callback form end to end on a real phone; compare CTA copy with search intent (someone searching a price needs the price and a "book" or "callback" CTA together); open the Calendly page itself (slot availability across the visitor's time zones, number of fields). Run Lighthouse and CrUX for mobile LCP and INP. *Decision:* change one thing a week (CTA copy, a shorter form, "Request a callback" before the 30-minute booking) and judge it on `book_deployment_review` plus `request_phone_callback` per 100 organic sessions.

## 4. Known limits

- The callback form posts to `/`, which works on Netlify Forms. On any other host set `CALLBACK_ENDPOINT` to a real handler, otherwise visitors see the WhatsApp fallback and no lead is recorded.
- GA4 loads on page load. If the company needs a consent banner (visitors from the UK or EU), load GA4 through GTM with Consent Mode.
- `start_live_ai_demo` records the click. The real start of a demo needs an event from the demo widget.
