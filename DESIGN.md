---
name: Hope Ave Fuel
description: A calm street map with gas prices as brand-bordered price tags, readable at a glance.
colors:
  fresh-green: "#0f9b54"
  fresh-green-deep: "#0b7a41"
  fresh-green-wash: "#e9f9f0"
  aging-amber: "#b9760a"
  aging-ink: "#8a5806"
  stale-red: "#d23b3b"
  stale-ink: "#b02a2a"
  nodata-gray: "#9aa0a8"
  location-blue: "#2563eb"
  brand-shell: "#e0b000"
  brand-exxon-mobil: "#e30000"
  brand-bp: "#007a4d"
  brand-chevron: "#0054a5"
  brand-phillips66: "#c41230"
  ink: "#1a1c20"
  slate-muted: "#5f646c"
  slate-faint: "#6c7179"
  warm-paper: "#f4f3ef"
  map-sand: "#eceae3"
  recessed-stone: "#efece5"
  card-cream: "#f6f5f1"
  panel-white: "#ffffff"
  hairline: "#e6e3dc"
  hairline-strong: "#d4cfc5"
typography:
  title:
    fontFamily: "Poppins, sans-serif"
    fontSize: "18px"
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: "-0.02em"
  body:
    fontFamily: "Poppins, sans-serif"
    fontSize: "16px"
    fontWeight: 600
    lineHeight: 1
    fontFeature: "tnum"
  label:
    fontFamily: "Poppins, sans-serif"
    fontSize: "14px"
    fontWeight: 600
    lineHeight: 1
  caption:
    fontFamily: "Poppins, sans-serif"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "0.06em"
rounded:
  xs: "6px"
  sm: "8px"
  md: "10px"
  lg: "15px"
  xl: "16px"
  pill: "20px"
  round: "50%"
spacing:
  xs: "6px"
  sm: "8px"
  md: "12px"
  edge: "14px"
  lg: "16px"
components:
  price-tag:
    backgroundColor: "{colors.panel-white}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "9px"
    padding: "8px 9px 5px"
  price-tag-cheapest:
    backgroundColor: "{colors.fresh-green-wash}"
    textColor: "{colors.fresh-green-deep}"
    typography: "{typography.body}"
    rounded: "9px"
    padding: "7px 11px"
  price-tag-nodata:
    backgroundColor: "#faf9f6"
    textColor: "{colors.nodata-gray}"
    rounded: "9px"
  button-primary:
    backgroundColor: "{colors.fresh-green-deep}"
    textColor: "{colors.panel-white}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: "9px"
  button-secondary:
    backgroundColor: "{colors.panel-white}"
    textColor: "{colors.slate-muted}"
    rounded: "{rounded.md}"
    height: "38px"
    padding: "0 16px"
  fab-primary:
    backgroundColor: "{colors.fresh-green}"
    textColor: "{colors.panel-white}"
    rounded: "{rounded.round}"
    size: "52px"
  fab-secondary:
    backgroundColor: "{colors.panel-white}"
    textColor: "{colors.fresh-green}"
    rounded: "{rounded.round}"
    size: "52px"
  segmented-control:
    backgroundColor: "{colors.recessed-stone}"
    textColor: "{colors.slate-muted}"
    typography: "{typography.label}"
    rounded: "9px"
    height: "32px"
    padding: "3px"
  segmented-control-on:
    backgroundColor: "{colors.panel-white}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xs}"
  brand-chip:
    backgroundColor: "{colors.recessed-stone}"
    textColor: "{colors.slate-muted}"
    typography: "{typography.label}"
    rounded: "{rounded.sm}"
    padding: "5px 8px"
  brand-chip-on:
    backgroundColor: "{colors.panel-white}"
    textColor: "{colors.ink}"
  input-field:
    backgroundColor: "{colors.panel-white}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    height: "40px"
    padding: "0 12px"
  floating-pill:
    backgroundColor: "rgba(255,255,255,.92)"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "11px"
    height: "34px"
    padding: "0 13px"
  floating-card:
    backgroundColor: "rgba(255,255,255,.88)"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: "11px 13px"
  toast:
    backgroundColor: "rgba(255,255,255,.96)"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "12px"
    padding: "10px 8px 10px 13px"
  station-card:
    backgroundColor: "{colors.panel-white}"
    textColor: "{colors.ink}"
    rounded: "13px"
    padding: "14px 15px"
---

# Design System: Hope Ave Fuel

## Overview

**Creative North Star: "Quiet Map, Loud Price Tags, Read at a Glance"**

Three ideas make one system:
- **A quiet map.** The basemap is a soft, warm-sand street map (CARTO Voyager) that never competes. Every color decision assumes it sits behind everything.
- **Loud price tags.** The prices live on that map as white price tags with a stem, each outlined in its brand's color: tactile, physical, stuck to the street where the station is.
- **The glance.** Everything is tuned like a car dashboard. One bold number per tag, one "go" color, and the answer (which one is cheapest) is visible within a second of the pins landing.

The controls float above the map as soft, lifted, friendly objects:
- **Surfaces:** frosted white cards and pills with generous rounding and layered shadows.
- **Interaction:** warm, recessed stone wells for unselected options, and crisp white for selected.
- **Density:** compact but not cramped. A 300px toolbar on desktop and a full-width slim bar on phones.
- **Type:** one family (Poppins) carries everything, with weight and uppercase tracking doing the hierarchy work instead of a second typeface.

**Key Characteristics:**
- Calm, warm-neutral map; color is reserved for prices, brands and decisions.
- Price tags are the hero object, with brand-colored borders and a stem-and-dot anchor.
- A single accent, Fresh Green, means "cheapest / fresh / go".
- Frosted, lifted floating controls with layered shadows.
- One typeface, tabular numerals, a four-step size ladder (18/16/14/12).
- Identical components on desktop and phone; the phone layout only rearranges them.

## Colors

The palette is warm paper neutrals plus one decisive green, with brand colors used only as identifiers.

### Primary
- **Fresh Green** (fresh-green): the decision color, used where it carries no text. It marks:
  - the cheapest station (tag border, glow ring, cheapest edge-chip border);
  - the round chat button, focus borders on inputs, the slider track and default-radius tick, and selected-grade cells;
  - a fresh price (dots).

  It also tints icons on neutral floating buttons (locate, home).
- **Deep Fresh Green** (fresh-green-deep): the same green made text-safe (5.4:1 with white). Every filled green surface that carries text uses it: Navigate, Save, Send, Unlock, the ◆ CHEAPEST crown and the user's chat bubbles. So does all green text: the cheapest tag's price, the cheapest edge chip, the "2.5 mi" radius value and the fresh badge. It is also the keyboard focus ring.
- **Fresh Wash** (fresh-green-wash): the pale green fill of the cheapest tag and active grade cell.

### Secondary
- **Freshness ladder.** These three colors tell how old a price is. They are always paired with a dot and a pale badge fill, and are never used as decoration:
  - **Fresh Green**: recent;
  - **Aging Amber** (aging-amber): getting old;
  - **Stale Red** (stale-red): stale.

  Badge text uses the darker inks: Deep Fresh Green, **Aging Ink** (aging-ink) and **Stale Ink** (stale-ink), all 4.8:1 or better on their pale fills. The brighter colors stay for dots. Stale Ink also colors the error icon in toasts.
- **No-Data Gray** (nodata-gray): stations without a price; also the "Other" brand bucket.
- **Location Blue** (location-blue): only the searched-place / current-location teardrop pin.

### Tertiary
- **Brand accents** (brand-shell, brand-exxon-mobil, brand-bp, brand-chevron, brand-phillips66): used as price-tag borders, stems, base dots, edge-chip borders and the small dots in brand chips. They identify; they never fill large areas.

### Neutral
- **Ink** (ink): primary text and prices.
- **Slate Muted** (slate-muted): secondary text, unselected grade and brand labels (5:1 on Recessed Stone), meta lines, brand counts.
- **Slate Faint** (slate-faint): placeholders, small uppercase captions, brand names on tags, "N/A". It is the lightest gray allowed for text (4.5:1 or better on white and on the cheapest tag's wash). Hierarchy below Slate Muted comes from size, weight and uppercase, not from going paler.
- **Warm Paper** (warm-paper) and **Map Sand** (map-sand): page and map backgrounds behind tiles.
- **Recessed Stone** (recessed-stone): the well behind segmented controls and unselected brand chips.
- **Card Cream** (card-cream): the grade-price cells inside the station card.
- **Panel White** (panel-white): every floating surface, tag and card.
- **Hairline** (hairline) and **Hairline Strong** (hairline-strong): dividers, input borders and selected-state inset rings.

### Named Rules
**The Text-Safe Green Rule.** Text never sits on Fresh Green, and green text is never Fresh Green: both use Deep Fresh Green. Fresh Green is for borders, rings, dots, tracks and icons.

**The One Green Rule.** Fresh Green is the only accent with meaning beyond identity. If something is green, it means cheapest, fresh, selected-default or "go". Never use green as decoration.

**The Brand Identifies, Never Fills Rule.** Brand colors appear as borders, stems, dots and logos only. A brand color never becomes a background.

## Typography

**Display Font:** none (no display tier)
**Body Font:** Poppins (with sans-serif)

**Character:** A friendly, geometric sans used at four sizes. Hierarchy comes from weight (500–700) and uppercase letter-spacing, not from a second family. Prices use tabular numerals so columns of prices align.

### Hierarchy
- **Title** (700, 18px, 1.12, -0.02em): the location name in the toolbar and the station name in its card. Clamped to 2 lines on desktop and 1 on phones.
- **Body** (600, 16px): prices in the station card, the cheapest tag's price, and all text inputs. 16px also prevents iOS focus-zoom.
- **Label** (600–700, 14px): grade buttons, brand chips, the home pill, regular tag prices, the Navigate button and chat messages.
- **Caption** (500–600, 12px, 0.03–0.12em, often UPPERCASE): brand names on tags, the CHEAPEST crown, grade labels in the card, freshness badges, counts, "RADIUS".

### Named Rules
**The Size Ladder Rule.** Reading UI uses only the four steps (18/16/14/12) through `--fs-lg/base/sm/xs`. To change a size on phones, override the token in the media query, never per element. Sub-12px text exists only as cartographic labels on the map itself.

**The Small Caps Rule.** At 12px, legibility comes from UPPERCASE plus letter-spacing, not from shrinking further.

## Layout

The map is full-bleed, and every control floats over it on a 14px edge inset.

**Desktop:**
- The **toolbar** sits at the top-left: a 300px column with the **search bar** (`.searchrow`) on top and the **filter card** (`.topcard`) below. The filter card holds, in order: the header (place name and "Updated" stamp, then a hairline), the grade control, the brand chips and the radius slider. Use these three names when referring to them.
- The home pill and gear sit beside the toolbar.
- The round chat button (bottom 80px) and locate button (bottom 16px) stack at the bottom-right, 16px in.
- The chat opens as a 360px column in their place.

**Phones (≤640px):**
- The same components are rearranged, not redesigned. The toolbar snaps full-width to the top (8px inset) as a grid: title, then grade, then a single swipeable brand row, then radius.
- The home group drops below it as a compact 28px pill.
- The chat becomes a bottom sheet (8px inset, 46vh) that shrinks to a "peek" of the latest reply when the map moves.

**Rhythm:** a 4px-based system.
- **Content inset:** filter-card content sits 14px in from every card edge on desktop (13px padding plus the 1px border) and 12px on phones (11px plus 1px).
- **Groups:** 12px between control groups in the filter card (header, grade, brands, radius). The header's title sits 10px above its hairline.
- **Inside a group:** 6px, e.g. between brand chips.
- **Siblings:** 8px between floating siblings (search bar to filter card).
- **Search bar:** the magnifier sits on the filter card's content edge (14px in, 12px on phones), so both share one left line. The icon-to-text gap is 8px.
- **Radius row:** the "RADIUS" label and the value are centered on the slider track, not on the track plus its tick labels.

**The Shared Edge Rule.** Everything in the toolbar starts on the same left content line. A new row or control must not invent its own inset.

**Map framing:** the map treats the toolbar and an open chat as covered regions. Fitting results and centering cards account for them, and stations hidden behind the toolbar or off-screen surface as edge chips.

## Elevation & Depth

Elevation is how the system tells controls apart from the map: everything interactive is lifted, the map is flat.
- **Floating controls** (toolbar card, pills, buttons, chat panel) share one three-layer shadow with a crisp dark hairline, and most add a 16px backdrop blur over a semi-transparent white.
- **Price tags** use a single, tighter drop shadow so they read as objects stuck to the map rather than floating UI.
- **The station card** gets a deeper, softer shadow.
- **The set-home modal** gets the heaviest shadow over a dimmed backdrop.

### Shadow Vocabulary
- **Float** (`box-shadow: 0 1px 2px rgba(40,42,48,.10), 0 6px 16px rgba(40,42,48,.12), 0 22px 48px rgba(40,42,48,.18)`): every floating control.
- **Tag** (`box-shadow: 0 5px 14px rgba(40,42,48,.22)`): price tags and edge chips; it deepens to `0 9px 24px rgba(40,42,48,.32)` on hover.
- **Cheapest glow** (`box-shadow: 0 0 0 3px rgba(15,155,84,.16), 0 10px 22px rgba(40,80,60,.22)`): the cheapest tag only.
- **Card** (`box-shadow: 0 14px 40px rgba(40,42,48,.22)`): the station card popup.
- **Modal** (`box-shadow: 0 24px 70px rgba(20,22,26,.4)`): the set-home dialog.
- **Selected inset** (`box-shadow: 0 1px 3px rgba(40,42,48,.12), inset 0 0 0 1px #d4cfc5`): the selected segment or brand chip lifting out of its stone well.

### Named Rules
**The Lifted Controls Rule.** If you can press it and it floats over the map, it carries the Float shadow and a crisp hairline. Map-bound objects (tags, chips) carry the lighter Tag shadow instead.

## Shapes

Soft, friendly rounding throughout, and nothing is sharp-cornered:
- **Inner controls:** 6–10px (segments, chips, inputs, buttons).
- **Floating cards and panels:** 13–16px.
- **Badges and crowns:** fully pill-shaped (20px).
- **Action buttons:** perfect circles (locate, chat).

Brand-colored borders are 1.5px and neutral hairlines are 1px. The "no data" tag switches to a dashed border.

The price tag's silhouette is a rounded rectangle, a 2px stem and a 7px dot, which together read as a pin. The home and location markers are a rotated rounded square forming a teardrop. Chat bubbles flatten the corner nearest the speaker to 4px.

## Components

### Price Tag (signature)
The hero object: a white rounded rectangle with the brand name as an UPPERCASE faint caption above a bold price. It is outlined in the brand color, and the matching stem and dot anchor it to the station.
- **Cheapest:** Fresh Wash fill, Fresh Green border, Deep Fresh Green 16px price, a green glow ring, and a ◆ CHEAPEST pill crown above. It sits above all other tags.
- **No data:** dashed hairline border, faint cream fill, "N/A" in No-Data Gray.
- **States:** hover deepens the shadow only. Tags never move or scale on hover, because that causes flicker. They enter with a short fade-and-rise (0.13s).

### Edge Chip
A pill-shaped price chip with an arrow, pinned to the screen edge for stations that are off-screen or hidden under the toolbar. It uses the same brand border and Tag shadow as the tag, with a green variant for the cheapest station.

### Station Card
A white 13px-rounded popup that grows out of the pin (0.16s ease-out).
- **Header:** brand logo and 18px name, then a meta line with distance, Open/Closed and a pill freshness badge.
- **Prices:** a 3-column grid of Card Cream grade cells; the active grade is outlined in Fresh Green on Fresh Wash.
- **Action:** a full-width Fresh Green NAVIGATE button.

### Buttons
- **Shape:** gently rounded (8–10px), or circular for floating actions.
- **Primary:** Deep Fresh Green fill and white 14px semibold text (Navigate, Save, Send, Unlock). Navigate adds a soft green shadow.
- **Secondary:** white with a hairline border and Slate Muted text (Cancel); hover darkens the text and the border.
- **Floating action:** a 52px circle. The chat button is green with a white icon; the locate button is white with a green icon. Both use the Float shadow and press to 0.94 scale.
- **Hover:** a slight brightening (`brightness(1.03–1.06)`) or a green border, with transitions around 0.14–0.15s.

### Segmented Control (grade)
A Recessed Stone well (32px, 9px radius, 3px inset) holding Reg / Mid / Prem. The selected segment lifts out as white with ink text and the Selected inset shadow; the others are Slate Muted.

### Chips (brand filter)
These are checkbox chips: a stone background when off and lifted white when on, with a brand dot and a muted count. "All" acts as a master toggle, separated from the rest by a hairline. Chips wrap on desktop and form one swipeable row on phones.

### Inputs / Fields
- **Style:** white, 1px hairline border, 10px radius, 40px tall, 16px text, faint placeholder. The search field is a frosted 34px pill with a leading magnifier.
- **Focus:** the border shifts to Fresh Green, with no glow. The search pill does the same when its field is focused.
- **Disabled / busy:** the search pill dims to 0.7 opacity with a progress cursor.

### Keyboard Focus
Every focusable control shows the same ring on keyboard focus only (`:focus-visible`): 2px Deep Fresh Green, offset 2px. Mouse and touch use is unchanged.
- **Brand chips:** the whole chip gets the ring, not the tiny checkbox.
- **Radius slider:** the thumb gets a soft green halo.
- **Map pins:** the visible price tag gets the ring, not Leaflet's invisible marker box.
- **Text fields:** keep their border shift instead of a ring.

### Toast
The one way the app reports errors and empty results (no place found, no stations, a failed search, live prices unavailable, map tiles unavailable).
- **Look:** a frosted white 12px-rounded card with the Float shadow and hairline. A 18px tone icon leads (Stale Ink for errors, Slate Muted for info), followed by 14px ink text and a 28px ✕ dismiss button.
- **Placement:** desktop sits bottom-center, 24px up, kept 84px from each side so it clears the round buttons. When the chat panel is open it centers in the space left of the panel. Phones get a full-width strip (8px insets) about 12px above the round chat button, or 10px above the chat sheet when that's open. It repositions when the chat opens or closes.
- **Behavior:** one at a time, a newer message replaces the old. It auto-dismisses after 6s and the timer pauses while hovered or focused. The map-tiles notice persists until tiles load.
- **Motion:** enters with a 10px rise and fade (0.22s ease-out) and exits faster (0.14s). Reduced motion gets an opacity fade only.
- **Accessibility:** it lives in an always-present `aria-live="polite"` region, so screen readers announce it.
- **Copy:** says what happened and what to try next, in plain language. It never shows raw error codes; those go to the console.

### Search This Area Pill
A transient action that floats over the map after the user moves away from the searched place.
- **Look:** fully round (18px radius, 36px tall; 40px on phones) so it reads as temporary, not as part of the toolbar. Frosted white with the Float shadow and hairline, a Fresh Green refresh icon, and 14px semibold ink text: "Search this area".
- **Motion:** enters with a 6px drop and fade (0.2s ease-out). While searching, the icon spins and the label reads "Searching…". Reduced motion: fade only, no spin.
- **Placement:** desktop sits on the top row, 14px down, never overlapping the home pill. Phones center it 10px below the toolbar.

### Search Radius Ring
The search area, drawn on the map. It is a quiet boundary, never a feature.
- **Stroke:** 1.5px, Deep Fresh Green at 50% opacity, dashed 5/6. The dashes make it read as a notional line rather than a road or border. The green ties it to the radius slider.
- **Fill:** a barely there 3.5% green.
- **Layering:** it sits under all pins and is not interactive.
- **Behavior:** it resizes live with the slider.
- **Don't** make it solid, thicker, or a stronger wash. It must not compete with the price tags.

### Floating Pills (home, gear)
Frosted white, 11px radius, Float shadow, 34px tall (28px on phones). The icon is tinted Fresh Green. Hovering turns the border green. Disabled pills go stone-colored with faint text.

### Radius Slider
A 4px track filled Fresh Green up to the thumb, and a white thumb with a green ring that grows 1.25× while dragged. Mile ticks sit underneath, and the default (2.5 mi) tick is taller and green.

### Chat Panel
- **Panel:** a frosted 16px-rounded column with a header, a scrolling log and an input row.
- **Bubbles:** user messages are Deep Fresh Green with white text; assistant messages are a warm stone bubble with ink text. Notices use a pale amber band.
- **Hints:** sample-question buttons are white with a hairline border that turns green on hover.

## Do's and Don'ts

### Do:
- **Do** keep the map calm and let price tags carry the color; new map overlays should be neutral.
- **Do** use Fresh Green (#0f9b54) only for cheapest, fresh, selected or "go" meanings.
- **Do** outline tags and chips in the brand color at 1.5px, with a matching stem and dot.
- **Do** give every floating control the Float shadow, a crisp hairline and frosted white.
- **Do** use the four-step size ladder (18/16/14/12) through the tokens, with tabular numerals for prices.
- **Do** keep phone layouts as rearrangements of the same components.
- **Do** keep all text at 4.5:1 contrast or better against its own background; reach for the ink tokens (fresh-green-deep, aging-ink, stale-ink, slate-muted) before inventing a color.
- **Do** report errors and empty results through the toast, never as tiny inline badges.

### Don't:
- **Don't** fill large areas with a brand color; brands identify, they don't decorate.
- **Don't** add a second accent color or use green decoratively.
- **Don't** move or scale a price tag on hover (it breaks hover tracking and flickers); deepen the shadow instead.
- **Don't** set reading text below 12px or introduce a second typeface.
- **Don't** put text on Fresh Green or remove a focus outline without replacing it.
- **Don't** let a control cover the price tags without accounting for it in map framing (edge chips, safe insets).
