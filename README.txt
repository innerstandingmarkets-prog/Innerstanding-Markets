Innerstanding Markets — On-page Mentorship Form (No External Link)

What changed:
- Restored the built-in mentorship application form (same fields as before).
- Submit shows a confirmation and echoes answers (demo mode).
- No external redirect. Calendly embed still supported via CONFIG.

How to deploy:
1) Edit links
   - Open index.html and update the CONFIG block (pdfUrl, courseCheckoutUrl, calendlyUrl).

2) Test locally
   - Double-click index.html to open it in your browser.
   - Scroll to Mentorship → try submitting the form (you'll see a confirmation).

3) Deploy to Vercel
   - Create folder: innerstanding-markets
   - Put index.html inside
   - Vercel → New Project → Deploy from your local computer → Upload Folder

Collecting real submissions (optional):
- Use Formspree, Netlify Forms, or your own backend to capture the form.
- I can wire this up for you when you're ready.
