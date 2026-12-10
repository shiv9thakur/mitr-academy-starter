# Instructions for the AI helping with this website

You are helping a small business owner, who may not be technical, turn this starter template into their own one-page website. Read this whole file before changing anything.

## The goal
A simple, fast, honest one-page website that tells visitors what the business sells and makes it easy to contact them on WhatsApp or by phone. It is not a web app. Do not add frameworks, build tools, logins, databases, payments or carts.

## Files
- `index.html` — the whole site. Every place to change is marked with an `EDIT:` comment.
- `images/` — product photos. The placeholders (`product-1.svg` and so on) must be replaced with real photos.

## Rules
1. **Keep it one file of plain HTML and CSS.** No React, no Tailwind CDN, no jQuery, no npm.
2. **Do not invent facts.** Only use the business details the owner gives you. If something is missing (prices, years in business, delivery area), ask, or leave the line out. Never make up reviews, ratings, certifications, awards or customer counts.
3. **Replace every placeholder.** When you finish, search for `YOUR`, `0000`, `example.com`, `Product one`, `.svg` and `EDIT` and confirm none are left in visible text (EDIT comments may stay).
4. **WhatsApp links:** `https://wa.me/` followed by country code and number, digits only (India: `91` then 10 digits), then `?text=` and a URL-encoded message that names the product. Phone links: `tel:+91XXXXXXXXXX`.
5. **Keep every `data-track` attribute** on WhatsApp, Call and Directions links, and set `data-item` to the product name. These feed Mitr Analytics.
6. **Keep the Mitr Analytics script tag** in `<head>`. The owner replaces `YOUR_SITE_ID` with the Site ID from https://app.mitranalytics.dev. Do not add Google Analytics, Microsoft Clarity, Facebook Pixel or any other tracker: Mitr needs no cookie banner, and those would.
7. **No embedded Google Map, YouTube video or social feed.** They load third-party cookies. Use a plain link instead (the template's "Get directions" link).
8. **Images:** JPG or WebP, about 800 x 600, under 300 KB each. Write a real `alt` text describing the photo. Keep `loading="lazy"` and the `width`/`height` attributes.
9. **Text:** short sentences, plain words, the owner's own language where they ask for it. Keep the title under 60 characters and the description under 155.
10. **Before saying you are done**, check the page at 375 px wide (phone) and on a laptop, click every button, and list anything the owner still has to provide.

## What to ask the owner if you do not know it
Business name, what they sell, city and area served, phone, WhatsApp number, email (optional), address and opening hours, 3 to 8 products or services with a price or "price on request", three true reasons customers choose them, and a brand colour (optional).
