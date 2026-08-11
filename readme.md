# Laundry Landing Page

A responsive landing page for a laundry service, built with plain HTML and CSS. No frameworks, no JS libraries — just flexbox and media queries.

## Files

- `index.html` — markup
- `style.css` — all the styling, including responsive breakpoints

## What it looks like

Navbar up top with a logo, nav links (Home / Services / About Us / Contact Us), and a username badge. Below that, a hero section — heading, description, a "Book a service today!" button, and a washing machine image next to it.

## Responsive behavior

This was the main thing I worked on, so worth explaining in some detail:

**Desktop (>1024px)** — everything as designed, text and image side by side.

**Tablet (≤1024px)** — same side-by-side layout, just smaller text and a smaller image. Nav links stay visible here.

**Mobile (≤767px)** — this is where it changes shape:
- Nav links get hidden, replaced by a hamburger icon (☰) next to the username.
- Hero section stacks into a column (text on top, image below) instead of side by side.
- Tapping/clicking the hamburger slides in a full-height black menu panel from the right with the nav links in white text.

## The hamburger menu — no JavaScript

This was the fun part. The menu open/close is done purely with CSS using the `:focus` pseudo-class:

```css
.menu-toggle:focus + .mobile-menu {
    display: flex;
}
```

The hamburger icon is wrapped in a `<button>`. When you click it, it gets focus, and the `+` (adjacent sibling) selector reveals the menu right after it in the DOM. Click anywhere else and the button loses focus, so the menu closes on its own. No click listeners, no state tracking, no JS at all.

Downside: it closes as soon as focus moves away, so if you wanted it to stay open while doing other things on the page, you'd need actual JS with a click-outside handler instead. For this project, the CSS-only version was the point.

## No-scroll layout

Body is a flex column (navbar + hero stacked), and the hero uses `flex: 1` instead of a fixed height, so it always fills exactly the leftover space instead of overflowing past the screen and creating a scrollbar. Also had to add the viewport meta tag to `index.html` — without it, media queries don't respond properly when testing in dev tools' device mode.

## How to run it

Just open `index.html` in a browser. Keep `style.css` in the same folder.


## Update — CTA button hover effect

Added a little interaction to the "Book a service today!" button: on hover it scales up slightly and tilts a couple degrees, with a smooth transition instead of snapping instantly.

```css
button {
    transition: transform 0.3s ease;
}

button:hover {
    transform: scale(1.1) rotate(-3deg);
}
```

Nothing fancy, just `transform` + `transition`. Applied to the plain `button` tag so no HTML changes needed. If it ever feels like too much movement, just lower the `1.1` or the rotate degrees.

## Update — image orbit animation

Added a continuous animation to the hero image so it's not just sitting there static. It drifts in a loose circular path and subtly squeezes/stretches as it moves — supposed to feel a bit playful without being distracting.

```css
.right img {
    animation: orbit 6s ease-in-out infinite;
}

@keyframes orbit {
    0%   { transform: translate(0, 0) scale(1, 1); }
    20%  { transform: translate(14px, -12px) scale(1.08, 0.92); }
    40%  { transform: translate(10px, 14px) scale(0.94, 1.06); }
    60%  { transform: translate(-14px, 10px) scale(1.06, 0.94); }
    80%  { transform: translate(-10px, -14px) scale(0.92, 1.08); }
    100% { transform: translate(0, 0) scale(1, 1); }
}
```

Basically each keyframe nudges the image toward a different corner and back to center, and the `scale(x, y)` values aren't equal so it stretches/squishes a bit at each point instead of just moving in a straight line. 6 second loop, runs forever.

If it feels like too much motion, just shrink the `px` values in the translate() calls, or bump the duration up to slow it down.