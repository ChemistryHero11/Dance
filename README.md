# Dance Arts — Modern, Contemporary & Ballet Portfolio

A visually-rich, single-page portfolio and booking site for a modern/contemporary/ballet dancer. Built with semantic HTML, elegant CSS animations, and a touch of vanilla JS for smooth interactions.

## Features
- Hero with parallax, refined overlay contrast, and call-to-action buttons
- About section with animated stats
- Services/Classes with hover reveals
- Filterable Portfolio grid
- Auto-rotating Testimonials
- Responsive layout and smooth scroll navigation
- Contact form UI (ready to wire to an email/service)

## Tech Stack
- HTML5
- CSS3 (custom properties, animations, responsive grid)
- JavaScript (vanilla, IntersectionObserver, small utilities)

## Local Development
No build step required.

1. Open `index.html` directly in your browser, or
2. Serve locally (optional) using any static server. Example with Python:
   ```bash
   # Python 3
   python -m http.server 8080
   ```
   Then open http://localhost:8080

## Deploying to Vercel
1. Push this repo to GitHub/GitLab/Bitbucket.
2. In Vercel, click "New Project" → "Import Git Repository" and select this repo.
3. Framework Preset: "Other" (Static Site)
4. Build Command: none (leave blank)
5. Output Directory: `.` (project root)
6. Deploy

That’s it — Vercel will serve the static files from the root.

### Optional: Contact Form Handling
The current form shows a client-side success message and logs data to the console.
To make it send emails, integrate any of the following:
- Vercel Serverless Function (`/api/contact.js`) with an email provider (e.g., Resend, SendGrid)
- Form services like Formspree or Basin

## Customization
- Hero image: `index.html` → `#home .hero .hero-bg`
- Colors and typography: `styles.css` → `:root` variables
- Animations: keyframes in `styles.css`
- Portfolio items: `index.html` → `#portfolio .portfolio-grid`

## Image Credits
Stock imagery from Unsplash (royalty-free under Unsplash License). Replace with the dancer’s own photos/videos when available.

## License
Proprietary (personal project). Update as needed.
