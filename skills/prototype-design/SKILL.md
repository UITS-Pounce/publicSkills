---
name: prototype-design
description: The University of Arizona look of templateApp for a single-file HTML prototype. Fonts, colors, the marcomm bar and app header, the side menu, cards, buttons and fields. Read it before writing or changing any UI in a Prototype Studio prototype.
---

# prototype-design

Make a prototype look like an app built from templateApp, the UITS Pounce Vue and Vuetify
starter, so a prototype reads as a real University of Arizona app and its design carries
over when the app is built for real. This skill is for one self-contained HTML file, written
in plain HTML, CSS and JavaScript. Don't recreate Vue or Vuetify; match how they look.

Files in this skill:
- `reference/shell.html`: a working page with every piece below. **For a new app, read it and
  start from it.** Keep its head links, tokens, marcomm bar and app bar as they are. Change the
  title, the views and the content.
- `reference/tokens.css`: the full palette, with the tint ramps and the type scale, for when the
  shell's short token list is not enough.

For a change to an existing app, these rules are enough. Keep what the file already has, and
make new UI follow them.

## Page frame

From the top down:

1. **Marcomm bar.** 53px tall, Arizona Blue (`#0C234B`), with the white UA wordmark on the left
   gutter (266×20px; 200×15px on a phone). Nothing else goes in it.
2. **App bar.** White, 90px tall (70px on a phone), with a 2px rule along its foot
   (`box-shadow: inset 0 -2px 0 rgba(52,58,64,.16)`). In order:
   - the Block A, 50px tall (26px on a phone), linking to the home view;
   - the app's name as the headline, in Source Serif 4 at 600, 32px (22px on a phone), at 85%
     strength;
   - a breadcrumb under it, `Home / Current view`, in 14px muted text.

   Actions such as a bell and a profile avatar go on the right. The app name is the headline
   on every view; the breadcrumb is what changes.
3. **Main menu, only when the app has more than one view.** A 56px white rail of icons down the
   left, with a 2px rule on its right edge. It widens to 280px over the page on hover or keyboard
   focus to show labels. Every item has an icon. The active item has an Azurite tint
   (`#D2DCE7`) with Azurite text. On a phone the rail hides, and a hamburger at the left of the
   app bar opens the menu over the page. A one-view app has no menu and no hamburger.
4. **Page.** The background is `#F5F7F9`, with content padded by the gutter: 16px, or 24px from
   600px wide up.

The logos load from this repository through jsDelivr. Use these exact URLs:
- Wordmark: `https://cdn.jsdelivr.net/gh/UITS-Pounce/publicSkills@main/skills/prototype-design/assets/ua_wordmark_line_logo_white_rgb.min.svg`
- Block A: `https://cdn.jsdelivr.net/gh/UITS-Pounce/publicSkills@main/skills/prototype-design/assets/BlockA_w_line.png`

## Type

- **Proxima Nova** for everything. Load it with
  `<link rel="stylesheet" href="https://use.typekit.net/sgx0zzg.css">` and use the stack
  `proxima-nova, calibri, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`.
- **Source Serif 4** (Google Fonts, weights 500 and 600) only for titles: the app headline, card
  titles and dialog titles. Use weight 600 and color `rgba(52,58,64,.85)`.
- Sizes: headline 32/40, card title 22/28, section label 16/24 at 500, body 14/20, small 12/16.
  Body text is `#343A40` and muted text is the same color at 70%.
- Buttons are bold, in sentence case, with no letter-spacing. Never use all caps on a button.

## Color

Use roles, not brand names, in components:

| Role | Value | Use |
|---|---|---|
| primary | `#0C234B` Arizona Blue | primary buttons, strong fills |
| secondary | `#AB0520` Arizona Red | secondary buttons, the active tab underline |
| accent text | `#1E5288` Azurite | links, icons, focus rings, outlined and text buttons, selected items |
| background | `#F5F7F9` | the page |
| surface | `#FFFFFF` | cards, app bar, menu, dialogs |
| surface lowered | `#EBEDEF` | table headers, wells, tracks |
| text | `#343A40` | body |
| border | `rgba(52,58,64,.16)` | rules and dividers |
| success / info / warning / error | `#1B7627` / `#106AB1` / `#85372B` / `#850000` | status only |

- Charts and tags can use the secondary palette: Arroyo `#106AB1`, Bougainvillea `#C62840`,
  Shade `#3F7A7A`, Saguaro `#7F8B5A`, Brick `#85372B`, Sonoran `#850000`.
- Rain `#81CEEB`, Cloud `#E5EFF7` and Caliche `#F2EFEA` are backgrounds and decoration. Never put
  white text on them.
- Accent colors (Saguaro, Shade, Brick) are fills, never text.
- Use Arizona Red sparingly: one secondary action or an indicator, not large areas.
- Stick to this palette. No gradients, no purple, and no other brand colors.
- Light theme only.

## Shapes and surfaces

- **Corners:** 8px for buttons, fields, chips, alerts and tooltips; 12px for cards and menus;
  20px for a dialog's card. Icon-only buttons are circles. Don't use pill buttons.
- **Cards** are white on the grey page, with no border and a soft shadow:
  `0 2px 8px rgba(33,37,41,.12), 0 4px 16px rgba(33,37,41,.08)`. Pad them 24px. A card title is
  serif.
- **Buttons** are 36px tall with 16px of side padding. Variants:
  - primary: Arizona Blue fill, white text;
  - secondary: Arizona Red fill;
  - outlined: Azurite 1px outline with Azurite text;
  - text: Azurite text only.

  Buttons lift 2px on hover with a small shadow, except those inside a segmented group.
- **Fields** are outlined, with a 1px border at 38% of the text color and 8px corners. The label
  sits above the field in 12px muted text. On focus the border turns Azurite.
- **Tables** have a lowered-grey header row, 1px rules between rows, and no vertical lines.
- **Icons** are Material Design Icons
  (`https://cdn.jsdelivr.net/npm/@mdi/font@7.4.47/css/materialdesignicons.min.css`, used as
  `<span class="mdi mdi-home"></span>`). These are the same icons templateApp uses.
- Use layout grids with gaps equal to the gutter. Cards don't touch.

## In the Prototype Studio sandbox

- Switch views in memory. In the sandbox, a followed `#link` loads the studio's own address
  into the frame. Catch clicks on `href="#..."` links with `preventDefault()`, as the shell
  does. Never read or set `location`.
- Fonts, icons and logos load from the hosts above, which the sandbox allows. Keep the fallback
  fonts in every stack.
