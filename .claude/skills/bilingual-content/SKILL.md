---
name: bilingual-content
description: Rules for any text change on the Plus One Clinics site. Use whenever adding or editing visible text in index.html, so every piece of content exists in both Arabic and English.
---

# Bilingual content rules

The site is Arabic first (`<html lang="ar" dir="rtl">`), with an English toggle.
The toggle adds the `english` class to `<body>`, which hides `.ar` elements and shows `.en` ones.

## Rules

1. **Every visible text gets two elements**, Arabic first, then English, using the same tag:
   ```html
   <h2 class="ar">الدكاترة</h2>
   <h2 class="en">Our Doctors</h2>
   ```
2. **Never write text without a `.ar` or `.en` class**, except the brand name "Plus One Clinics".
3. **Write Arabic as natural Egyptian clinic wording**, not a word-for-word translation of the English.
4. **Use the site's terms consistently:**
   | Arabic | English |
   |---|---|
   | أنف وأذن وحنجرة | ENT (Ear, Nose and Throat) |
   | استشاري | Consultant |
   | أ.د. | Prof. Dr. |
   | د. | Dr. |
   | طب التخاطب | Speech Therapy |
   | جراحات تجميل الأنف | Rhinoplasty Surgery |
5. **Don't hard-code direction.** RTL/LTR is handled by `body.english { direction: ltr; }`. Avoid `left`/`right` in new CSS; prefer `margin-inline-start`, `text-align: start`, etc.
6. **Only `display: block` is restored for `.en`.** If a new `.en` element must be inline or flex, add a matching CSS rule, e.g. `body.english span.en { display: inline; }`.

## Check before finishing

- Toggle the language button: every element should switch, nothing left blank or duplicated.
- No medical claims, prices or phone numbers unless the user gave them.
