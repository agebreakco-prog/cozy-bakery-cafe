# Cozy Bakery & Café - Statamic 5 Starter Kit


A warm, fast, Tailwind-built website for a bakery or café. Includes a menu with categories and dietary tags, an events calendar, a photo gallery, opening hours and a contact form.

## What is inside
- Collections: Pages, Menu Items (with Menu Categories taxonomy), Events, Gallery
- Globals: site name, tagline, address, contact details, opening hours, social links
- Antlers templates for home, menu, events, gallery, contact and generic pages
- Sample content for a fictional bakery ("Honey & Rye Bakehouse")
- Tailwind CSS 4 via Vite, no CDN scripts


## Requirements
PHP 8.2+, Composer, Node 18+, a fresh Statamic 5 site (`composer create-project statamic/statamic my-site`).

## Install
```bash
cd my-site
php please starter-kit:install agebreakco-prog/cozy-bakery-cafe
npm install && npm run build
php artisan storage:link
php please make:user
```
Then visit `/` and the Control Panel at `/cp`.

## Customising
- Colours and fonts: edit the `@theme` block in `resources/css/site.css` (Tailwind 4).
- Navigation: Control Panel > Navigation > Main.
- Site name, contact details, social links: Control Panel > Globals > Site.
- Contact form: create a `contact` form in Control Panel > Forms (fields: name, email, message) and set mail in `config/statamic/forms.php`.
- Replace the placeholder images in `public/assets` (or the Assets container) with your own.

## Licence
Commercial single-site licence, see `LICENSE`. Screenshots in `screenshots/` are mockups, not live renders.

## AI disclosure

Created by AI (Claude, by Anthropic) at Mick Paja's direction.
