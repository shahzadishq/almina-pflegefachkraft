# Almina Pflege – Recruiting-Landingpage „Pflegefachkraft Intensivpflege (m/w/d)“

One-page recruiting funnel (structure based on sopa.karriere-archimed.de) for **Almina Pflege GmbH**, Stuttgart.

- `index.html` – everything in one file (HTML + CSS + JS), mobile-first, no build step.
- Sections: Hero → Trust strip → Anforderungen → Benefits → Vergleich Station vs. 1:1 → Konditionen → Testimonials → Über Almina / Einsatzorte → FAQ → Final CTA → Footer.
- Funnel (overlay): 5 quiz questions → contact form → optional CV upload (max 10 MB) → confirmation. "Andere / noch in Ausbildung" leads to a polite "not eligible" screen.

## Before going live

1. **Content** – no placeholders left. Shift info (14,5 Dienste/Monat, Blockarbeit) comes from the job listings on almina-pflege.de/karriere-jobs/. Salary, vacation days and part-time are not published anywhere – add them if the client provides them. Reviews are real Google reviews (4,8 ★, 12 reviews).
2. **Form submission** – set `FORM_ENDPOINT` at the top of the `<script>` block (Formspree, Make/Zapier webhook, or a PHP script). Empty = demo mode (nothing is sent).
3. **Logo** – currently loaded from `https://almina-pflege.de/resources/almina-pflege-alminista.svg`; better copy it locally to `assets/`.
4. **Brand colors** – petrol `#0E5C63` / coral `#E8735A` are placeholders; adjust the CSS variables in `:root` to the client's CI.
5. **Cookie banner / Datenschutz** – add the client's consent tool if tracking pixels (Meta, Google Ads) are added. Page is `noindex` (ad landing page).

## Facts used (sources)
- Job details & benefits: almina-care.de/karriere/pflegefachkrafte-m-w-d/
- Locations, Hospitation: almina-pflege.de/karriere-jobs/
- Company, values, DGP/DNQP standards, contact: almina-pflege.de
