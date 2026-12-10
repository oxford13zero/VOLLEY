# VOLLEY · Spike Up Kids

A one-page website for **Spike Up Kids**: free after-school volleyball lessons for primary
students, led by an 11th-grade volleyball player. Built with plain HTML and CSS, with no JavaScript.

## How to view it
Open `index.html` in any web browser.

## Files
```
index.html       the whole page (English + Spanish)
css/style.css    colors, layout and the scrolling (parallax) effect
images/          put real photos here
```

## Features
- **Parallax scrolling:** background shapes, giant words and floating volleyballs move at
  different speeds than the content (CSS scroll-driven animations). Turned off automatically
  for visitors who prefer reduced motion; older browsers show the page without movement.
- **EN / ES switch:** the round button in the top-right corner changes the language.
- **Responsive:** works on phones, tablets and computers.

## Things to update later
All of these are marked with `<!-- ... -->` comments in `index.html`.

1. **The coach's details:** the story, quote and quick facts in the "About" section are
   placeholder text.
2. **Photos:** copy photos into `images/`, then replace each
   `<div class="photo-slot">…</div>` with
   `<img src="images/photo1.jpg" alt="Short description">`.
3. **Contact email:** replace `your-email@example.com` (two places in the "Join" section).

Text in English is inside `class="en"` elements; the Spanish version is right next to it in
`class="es"`. Edit both when changing text.

## Photo credits
- `images/bg-play.jpg`: "A volley ball match between male and female Volleyball players" by Mayor Daniel,
  Wikimedia Commons, CC0 (public domain dedication).
