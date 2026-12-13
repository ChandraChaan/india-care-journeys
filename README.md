# India Care Journeys

Website for a medical tourism service that brings patients from the USA to top hospitals across India for **IVF, dental, orthopaedic and cardiology** treatment. **Made in India.**

**Live site:** https://chandrachaan.github.io/india-care-journeys/

## What the site covers
- The 4 treatments, with typical length of stay in India
- US vs India price comparison (indicative ranges)
- How it works: Discover → Prepare → Arrive & treat → Recover & return → Aftercare
- Live family updates (milestone timeline)
- Care for parents in India, booked from the US
- Standard / Comfort / Premium packages
- Trust questions and FAQ (visa, stay, payment, IVF rules, privacy)
- Contact section and a free case review form

## Add your contact details
Open `index.html`, find the `SITE` block near the top of the `<script>`, and fill in:

```js
const SITE = {
  brand:    "India Care Journeys",
  whatsapp: "91XXXXXXXXXX",        // digits only, with country code
  phone:    "+91 XXXXX XXXXX",
  usPhone:  "",                    // optional
  email:    "care@yourdomain.com",
  office:   "Based in Bengaluru · hospitals across India",
  hours:    "Every day · we reply within 48 hours"
};
```

When `whatsapp` is set, the enquiry form opens WhatsApp with the patient's details already typed, and a floating WhatsApp button appears. If only `email` is set, the form opens an email instead. No server is needed.

## Tech
A single static `index.html` (HTML, CSS and vanilla JS), hosted on GitHub Pages. Push to `main` to update the live site.

## Before going live with real patients
- Replace the indicative prices with partner hospitals' real package prices
- Add partner hospital and doctor details (accreditation, qualifications)
- Have a lawyer review the patient agreement and the facilitator disclaimer
