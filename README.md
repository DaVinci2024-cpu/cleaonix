# Cleaonix Hygiene

Static website for **Cleaonix Hygiene** — a cleaning and fumigation company based in Kampala, Uganda.

## Features

- Mobile-first, fully responsive design (phone → tablet → desktop)
- Fast loading on slow networks: no frameworks, no external fonts or images, inline SVG icons
- Click-to-call phone links and WhatsApp deep links throughout
- Floating (sticky) WhatsApp button
- Contact form that opens a pre-filled WhatsApp message (no backend required)
- Subtle fade-in animations only, with `prefers-reduced-motion` support
- Sections: Hero, Services, Why Choose Us, How It Works, CTA banner, Testimonials, FAQ, Contact, Footer

## Structure

```
index.html      # single-page site
css/style.css   # all styles (mobile-first with two breakpoints)
js/main.js      # mobile nav, fade-ins, WhatsApp form handoff
```

## Running locally

It's a static site — open `index.html` in a browser, or serve it:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Before going live

- Replace the placeholder phone number `+256 700 000 000` (also `256700000000` in WhatsApp links and `js/main.js`) with the real business number.
- Update the email address `info@cleaonixhygiene.com` if different.
- Optionally replace placeholder testimonials with real customer reviews.
