# Ashleigh Profile Website

##  Project Description
A personal profile and mini‑portfolio created with semantic HTML5 and CSS.  
Includes an About Me section, skills, interests, and a contact form with native HTML5 validation.

---

## PROMPT_LOG

### Prompt
*"Write a short About Me section for a first‑year software engineering student who is also a Bible teacher, mentor, and aspiring entrepreneur. Make it clear, friendly, and professional."*

### Raw AI Output
"I am a first‑year software engineering student with a passion for learning and building new skills. Alongside my studies, I serve as a Bible teacher and mentor, helping others grow spiritually and academically. I am also an aspiring entrepreneur, eager to explore creative business ideas and achieve financial independence. My goal is to combine technical knowledge, faith, and innovation to make a positive impact in my community."

### Edited Final Version
"I’m a first‑year software engineering student, actively building skills for personal growth and financial independence. I also serve as a Bible teacher and mentor, guiding others to set and achieve spiritual and academic goals. With a strong interest in entrepreneurship, I’m exploring creative business ideas that combine technology, faith, and innovation to make a meaningful impact."

### Reflection
The AI helped me organize my ideas into a clear, professional paragraph.  
I edited the wording to sound more personal and aligned with my own voice.  
This process showed me how AI can support creativity while still requiring human input to make the final version authentic.

---

## ♿ Accessibility Issue + Fix
- **Issue:** The profile image originally had generic alt text.  
- **Fix:** Updated alt text to be meaningful:  
  ```html
  <img src="Images/ashleigh.jpeg" alt="Portrait of Ashleigh smiling">

## Responsive Notes

- **Breakpoints tested:** Mobile (~375px), Tablet (~768px), Desktop (~1280px).
- **Flexbox:** Used in the navigation bar (`nav`) with `justify-content`, `align-items`, and `flex-wrap` for spacing and alignment.
- **Grid:** Applied to the skills section (`#skills`) using `grid-template-columns` with `auto-fit` for adaptive layouts.
- **Media Queries:** Added in `style.css` to adjust font sizes, layout, and grid columns at tablet and desktop breakpoints.
- **Tailwind Utilities:** 
  - Header styled with gradient background, text sizing, and responsive image classes.
  - Contact form styled with Tailwind classes for inputs, labels, and button.
  - Responsive variant `md:flex-row` applied to the form so fields stack on mobile but align horizontally on tablets and larger screens.

