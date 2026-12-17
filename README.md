<!-- ak-author -->
<p align="center">
  <a href="https://eng-amer-karim.vercel.app"><img src="author.png" width="88" height="88" alt="Eng. Amer Karim"></a><br>
  <a href="https://eng-amer-karim.vercel.app"><b>Eng. Amer Karim</b> — Senior 2027 · One Day or Day One</a>
</p>

---

# Minimal Agency (Leon style) - Amer Karim

A minimal agency one-page template rebuilt with plain HTML, CSS and JavaScript.
No framework and no build step.

Live: https://amerkarim114-hab.github.io/Leon-Template/

## Sections

Header with a dropdown menu, landing hero, three features, services (four items plus a
photo column), portfolio cards, about block with decorative shapes, contact block and footer.

## Files

```
index.html   markup and content
style.css    tokens, layout, components, responsive rules
main.js      menu, active links, scroll reveal, back to top
images/      landing, services, portfolio and about photos
```

## Behaviour

- Menu opens on click (and on hover for pointer users), closes on Escape or an outside click.
- Active link follows the section in view.
- Cards and service blocks fade up once when they enter the viewport.
- Back-to-top button appears after the first screen.

## Accessibility and performance

- Skip link, one `h1`, labelled icon links, visible focus rings, `aria-expanded` on the menu.
- `prefers-reduced-motion` removes the reveal and smooth scrolling.
- Photos are lazy-loaded and sized to avoid layout shift.

Built by Amer Karim, Cairo.
