<div align="center">

<img src="assets/icon-192.png" width="88" alt="India Care Journeys logo">

# India Care Journeys

### Medical tourism in India for US patients: IVF, dental, orthopaedic and cardiology care for a fraction of the US price. 🇮🇳 Made in India.

[![Live site](https://img.shields.io/badge/Live%20site-india--care--journeys-0c5c6c?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chandrachaan.github.io/india-care-journeys/)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-%2B91%2070935%2099788-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/917093599788)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-222?logo=github)
![Made in India](https://img.shields.io/badge/Made%20in-India-FF9933)
[![License: MIT](https://img.shields.io/badge/License-MIT-0c5c6c.svg)](LICENSE)

**[Visit the website →](https://chandrachaan.github.io/india-care-journeys/)**

</div>

<p align="center">
  <img src="assets/screenshot-desktop.png" width="68%" alt="India Care Journeys website on desktop: world-class treatment in India for a fraction of the US price">
  &nbsp;
  <img src="assets/screenshot-mobile.png" width="24%" alt="India Care Journeys website on a phone">
</p>

## About

**India Care Journeys** helps patients from the **United States** get affordable, high-quality treatment at **premium partner hospitals across India**. We handle the whole trip: a video consult with the doctor before you fly, one fixed package price, hotel and transfers, a personal coordinator every day, and live updates for your family back home.

We also help **NRIs (Non-Resident Indians) in the US** arrange treatment for their **parents living in India**, booked and paid from the US.

## Treatments

| Speciality | Common procedures | Typical stay in India |
|---|---|---|
| **IVF & fertility** | Fertility assessment, IVF / ICSI cycles, embryo transfer | 3–4 weeks per cycle |
| **Dental** | Dental implants, crowns and bridges, root canals, full-mouth work | 5–10 days |
| **Orthopaedic** | Knee replacement, hip replacement, spine and joint surgery | 2–3 weeks |
| **Cardiology** | Heart bypass (CABG), angioplasty and stents, valve repair | 3–4 weeks |

## Treatment cost in India vs the USA

Indicative ranges in US dollars, for the procedure only. Prices vary by hospital and by case.

| Procedure | USA | India |
|---|---|---|
| Heart bypass surgery | about $70,000+ | about $5,000–8,000 |
| Knee replacement | about $35,000–50,000 | about $5,000–7,000 |
| IVF, one cycle | about $15,000–25,000 | about $2,500–4,000 |
| Dental implant, one tooth | about $3,000–5,000 | about $600–1,000 |

## How it works

1. **Discover:** tell us what you need and upload your reports. Free case review in 48 hours.
2. **Prepare:** video consult with your doctor, a fixed package price, and help with your medical visa.
3. **Arrive & treat:** airport pickup, hotel, tests and treatment, with your coordinator there.
4. **Recover & return:** recovery stay and physio, fit-to-fly clearance, English medical records.
5. **Aftercare:** video follow-ups with the same doctor after you're home.

## Contact

- **WhatsApp / Phone:** [+91 70935 99788](https://wa.me/917093599788)
- **Email:** [dchandrachaan@gmail.com](mailto:dchandrachaan@gmail.com)
- **Based in:** Bengaluru, Karnataka, India · partner hospitals across India

---

## For developers

A fast, single-page static website: plain **HTML, CSS and vanilla JavaScript**, with no build step and no dependencies. It's hosted free on **GitHub Pages**.

**Features**
- Responsive design for phones, tablets and desktops
- SEO ready: meta tags, Open Graph and Twitter cards, `schema.org` JSON-LD (Organization, WebSite, FAQPage), `sitemap.xml`, `robots.txt`, canonical URL
- All content is plain HTML, so every search engine can read it
- WhatsApp enquiry form that works without a server: the patient's details are typed into a WhatsApp message automatically
- Accessible: semantic HTML, alt text, keyboard focus styles, reduced-motion support

**Project structure**
```
index.html          # the website
404.html            # friendly not-found page
sitemap.xml         # for search engines
robots.txt
site.webmanifest    # app icons for phones
assets/             # share image, icons, screenshots
```

**Run locally:** open `index.html` in any browser.

**Change contact details:** edit the `SITE` block near the top of the `<script>` in `index.html`:

```js
const SITE = {
  brand:    "India Care Journeys",
  whatsapp: "917093599788",          // digits only, with country code
  phone:    "+91 70935 99788",
  usPhone:  "",                      // optional US number
  email:    "dchandrachaan@gmail.com",
  office:   "Based in Bengaluru · hospitals across India",
  hours:    "Every day · we reply within 48 hours (India and US time zones)"
};
```

Also update the phone and email in the JSON-LD block in `<head>` so search engines show the same details.

**Deploy:** push to `main`. GitHub Pages publishes it automatically.

## Disclaimer

India Care Journeys is a medical travel facilitator, not a hospital. All medical advice and treatment come from the treating doctors at our partner hospitals. Prices shown are indicative; a fixed package price is confirmed after the case review.

## License

The website **code** is released under the [MIT License](LICENSE). The India Care Journeys name, logo and content are not licensed for reuse.

<div align="center"><sub>Made with ❤️ in India</sub></div>
