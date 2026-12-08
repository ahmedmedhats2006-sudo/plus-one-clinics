---
name: add-doctor
description: Add, edit or remove a doctor card on the Plus One Clinics landing page (index.html), in Arabic and English. Use when the user mentions a new doctor, a doctor's title or specialty.
---

# Add a doctor

Doctor cards live inside `<div class="doctors">` in `index.html`.

## Steps

1. Get from the user: the name, academic title (أ.د. / د.) and specialty. Ask for anything missing; never invent a doctor's credentials.
2. Write the Arabic and English versions following the `bilingual-content` skill.
3. Add a card at the end of `.doctors` (or where the user says), copying this exact structure:
   ```html
   <div class="doctor">
     <h3 class="ar">د. الاسم بالعربي</h3>
     <h3 class="en">Dr. Name in English</h3>
     <p class="ar">التخصص بالعربي</p>
     <p class="en">Specialty in English</p>
   </div>
   ```
4. Keep the existing 4-space indentation and don't touch the other cards.
5. To edit or remove a doctor, change both the `.ar` and `.en` lines together.

## Done when

- The new card shows in Arabic, and the toggle switches it to English.
- The cards still wrap evenly (each card is 250px wide).
