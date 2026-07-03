# Task 01 - GTM Event Schema

## Event Schema

| Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
| --- | --- | --- | --- |
| `booking_step_viewed` | Custom Event from front-end dataLayer push when a booking step is displayed | `step_number`, `step_name`, `booking_flow_id`, `page_location` | Funnel Exploration: booking start to confirmation |
| `booking_step_complete` | Custom Event from front-end dataLayer push after valid step submission | `step_number`, `step_name`, `clinic_location`, `specialty`, `booking_flow_id` | Funnel Exploration and remarketing audience for users who progressed |
| `booking_form_submitted` | Custom Event from front-end dataLayer push after final confirmation | `clinic_location`, `specialty`, `preferred_date`, `booking_flow_id`, `lead_type` | Key event report, Google Ads conversion import, booked consultation audience |
| `call_now_click` | GTM Click - Just Links / All Elements filtered by tel links and CTA classes | `click_location`, `page_type`, `clinic_location`, `phone_number` | Lead engagement report and high-intent caller audience |
| `whatsapp_chat_click` | GTM Click - Just Links filtered by `wa.me` or WhatsApp widget selector | `click_location`, `page_type`, `clinic_location`, `destination_url` | Assisted lead audience and campaign engagement report |
| `patient_guide_form_submit` | Custom Event from front-end dataLayer push after gated guide form passes validation | `guide_name`, `lead_name_present`, `phone_present`, `page_location` | Lead magnet report and guide downloader audience |
| `patient_guide_download` | GTM Link Click filtered by PDF URL, or Custom Event after download starts | `guide_name`, `file_name`, `file_url`, `clinic_location` | File downloads report and nurture audience |
| `clinic_location_view` | Page View trigger filtered by the 9 clinic URL paths, or custom page metadata event | `clinic_location`, `city`, `page_path`, `specialty_focus` | Location performance report and city/clinic audiences |
| `blog_scroll_depth` | GTM Scroll Depth trigger at 25%, 50%, 75%, 90% on blog paths | `article_title`, `article_category`, `scroll_percent`, `author` | Content engagement report and engaged readers audience |
| `blog_read_complete` | GTM Scroll Depth trigger at 90% plus minimum time condition if available | `article_title`, `article_category`, `scroll_percent`, `read_quality` | Blog reader audience for retargeting |
| `landing_page_cta_click` | GTM Click trigger on primary CTA button | `cta_text`, `page_type`, `campaign_name`, `section_name` | Landing page engagement report |
| `form_validation_error` | Custom Event from front-end dataLayer push when invalid form submission occurs | `form_name`, `field_name`, `error_type`, `page_location` | UX diagnostics and form friction report |

## Booking Funnel Drop-Off Tracking

GTM cannot reliably infer a multi-step form's internal state from pageviews alone, especially when the form is built as a single-page component. The front-end developer should push a dataLayer event when each step is viewed and when each step is completed. GTM listens for those custom events and sends GA4 events with the same parameters.

### Step 1 - Location And Specialty Selected

GTM trigger: Custom Event where event name equals `booking_step_complete` and `step_number` equals `1`.

```json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Indiranagar",
  "city": "Bengaluru",
  "specialty": "Knee Pain",
  "booking_flow_id": "bk_20260703_104501",
  "page_location": "https://orthonow.example.com/book-consultation"
}
```

### Step 2 - Patient Details Entered

GTM trigger: Custom Event where event name equals `booking_step_complete` and `step_number` equals `2`.

```json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "patient_details_entered",
  "clinic_location": "Indiranagar",
  "city": "Bengaluru",
  "specialty": "Knee Pain",
  "preferred_date": "2026-07-06",
  "phone_present": true,
  "booking_flow_id": "bk_20260703_104501"
}
```

### Step 3 - Booking Confirmed

GTM trigger: Custom Event where event name equals `booking_form_submitted`, or `booking_step_complete` with `step_number` equals `3`.

```json
{
  "event": "booking_form_submitted",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "clinic_location": "Indiranagar",
  "city": "Bengaluru",
  "specialty": "Knee Pain",
  "preferred_date": "2026-07-06",
  "lead_type": "appointment_booking",
  "booking_flow_id": "bk_20260703_104501"
}
```

## GA4 Funnel Exploration Setup

Create a GA4 Funnel Exploration with these steps:

1. `booking_step_complete` where `step_number = 1`
2. `booking_step_complete` where `step_number = 2`
3. `booking_form_submitted`

Use `booking_flow_id` as the common flow identifier for debugging. Break down the funnel by `clinic_location`, `city`, and `specialty` to see whether drop-off is caused by a clinic choice, specialty demand, or patient-detail friction. A large drop between step 1 and step 2 indicates the patient detail step is too heavy. A large drop between step 2 and step 3 indicates confirmation friction, unavailable dates, or trust issues.

## Google Ads Conversion Import

Import `booking_form_submitted` / `consultation_form_submitted` as the primary Google Ads conversion. It is the closest event to real business value because the user has provided contact details and confirmed appointment intent. Call clicks and WhatsApp clicks are useful micro-conversions, but they do not guarantee that a qualified lead was captured or routed into the CRM.
