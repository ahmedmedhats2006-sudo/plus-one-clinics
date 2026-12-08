---
name: add-section
description: Add a new section (services, booking, location, contact, FAQ, etc.) to the Plus One Clinics landing page in the site's existing style. Use when the user wants new content blocks on the page.
---

# Add a page section

## Steps

1. Ask the user for the real content (addresses, phone numbers, hours, services). Use placeholders only if they say so, and mark them clearly.
2. Add a `<section>` between the doctors section and `<footer>`, unless the user names a spot:
   ```html
   <section>
     <h2 class="ar">العنوان</h2>
     <h2 class="en">Title</h2>
     <p class="ar">المحتوى</p>
     <p class="en">Content</p>
   </section>
   ```
3. Write all text following the `bilingual-content` skill.
4. Reuse the existing look: `section` already has the white card, rounded corners and shadow. Main colour is `#0a6ebd`, background `#f5f9ff`, text `#222`. Add new CSS to the `<style>` block only when needed.
5. Keep it plain HTML and CSS in `index.html`; no frameworks or external scripts unless the user asks.

## Section ideas

- **Services:** ENT, rhinoplasty, skull base surgery, speech therapy and voice surgery.
- **Booking:** phone / WhatsApp link (`https://wa.me/<number>`), clinic hours.
- **Location:** address and a Google Maps link or embed.

## Done when

- The section looks the same as the others in both languages.
- It reads well on a phone-width screen (about 375px).
