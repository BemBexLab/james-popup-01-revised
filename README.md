# Dance Team Battle: team matchup

This folder contains the second Dance Team Battle page. It is a standalone page, not a collection of routed subpages.

## Files

- `index.html` contains the hero, battle statistics, three team cards, photo-gallery controls, responsive styles, and Alpine.js bindings.
- `index.js` defines the `danceBattle` component, loads the JSON, manages subscriptions, and selects gallery slides.
- `dummy.json` supplies the battle statistics, team-card content, member counts, gallery images, and thumbnail URLs.
- `assets/` contains the hero dancer cutout, statistic icons, and subscription icon. The hero stripe and outlined title are drawn in HTML/SVG. The card and gallery photos come from Unsplash URLs in `dummy.json`.
- `assets/vendor/` contains local Lato font files used in the hero.

## Page sections

The header presents the battle title and dancer artwork. The overview lists the winning-team reward, final-round amount, and battle period. Three team cards show each team's cover, creator, description, subscriber count, member count, and Subscribe button. The gallery below the cards selects which photo is active.

## Gallery and images

Use the Previous and Next controls, gallery thumbnails, or left and right arrow keys to select a slide. Selection wraps around at either end, and the thumbnail strip scrolls to keep the active slide visible.

Card covers, creator portraits, and thumbnails use the image URLs in `dummy.json`. The `x-image` directive in `index.js` preloads and decodes each image before revealing it. A skeleton remains visible while the image loads, failed images stay blank, and stale loads from a previous selection are ignored.

## Subscriptions and data

Each team card has an independent Subscribe toggle. Subscribing triggers a short bounce and gold pulse; the checkmark indicates its state. Reduced-motion preferences disable the animation. Subscription state lives in memory and resets on page reload.

`index.js` fetches `dummy.json` on startup. Keep the `stats`, `teams`, and `slides` arrays and their referenced fields in the same shape when updating the content. If loading fails, the page shows an error with a retry button.

Serve this folder over HTTP for the JSON request to work. Tailwind CSS and Alpine.js are loaded from jsDelivr, and Manrope is loaded from Google Fonts. The page does not persist subscriptions or send data to a backend.

## API integration points

No API routes are defined yet. The current integration hooks are:

| Feature | Current location | Integration point |
| --- | --- | --- |
| Load battle overview and teams | `index.js` → `loadBattle()` (`fetch("dummy.json")`) | Replace the JSON fetch with a battle endpoint whose response matches `stats`, `teams`, and `slides`. |
| Load gallery media | `dummy.json` → slide `image` and `thumbnail` URLs | Return authorized image URLs from the battle/media service. The current `x-image` directive handles browser-side loading and decoding. |
| Subscribe | `index.js` → `toggleSubscription(team, button)` | Send the team ID and desired state to a subscription endpoint, then update `team.subscribed` from the response. Current state resets on reload. |

Add request loading and error handling for API-backed subscription changes.
