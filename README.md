# DevStudio — Static HTML Template

A fictional software development agency template created for HiT Myanmar's Laravel Blade Template Integration short course.

## Getting started

1. Extract the ZIP file.
2. Open `index.html` in your web browser.
3. Navigate between Home, About and Contact.

An internet connection is required to load the Tailwind CSS v4 Play CDN. No npm installation or local build step is required for this static demo.

## Files

```text
DevStudio/
├── index.html          # Home page
├── about.html          # About page
├── contact.html        # Contact page
├── README.md
└── assets/
    ├── images/
    │   ├── hero.png
    │   └── team.png
    └── js/
        └── main.js
```

## Course notes

- The header, navigation, footer and shared document structure are intentionally duplicated across pages. Refactor them into reusable Blade layouts and partials during the course.
- The images and JavaScript are local files; move them to the Laravel public asset directory and update their paths with the `asset()` helper.
- The responsive mobile navigation uses plain JavaScript.
- The contact form is UI only. Its demo handler prevents submission and explains that no message was sent.
- Change the navigation links to named Laravel routes after integration.
- Tailwind Play CDN is intended for learning and development, not production deployment. For production, use an appropriate Tailwind build pipeline such as Laravel's Vite setup.
- DevStudio is fictional. Local photographs are generated illustrations, not photographs of an actual DevStudio team.

Tailwind Play CDN documentation: https://tailwindcss.com/docs/installation/play-cdn
