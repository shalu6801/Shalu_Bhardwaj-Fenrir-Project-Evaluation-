# The Last Seal: Polebound Official Reveal Website

## Context

The Last Seal: Polebound is unreleased two dimensional action adventure game from Northwake Studio, a independent game studio. The game has not launched. This project is its official reveal website: a multi page web development build whose job is to introduce the game before launch. The site presents the premise and lore, introduces the cast and the world, lays out the route the hero travels, and lets a visitor play one short browser demo that shows the core moment to moment loop.

This is a web development task in the online gaming website space. The site is a static, browser based build. There is no server, no account system, and no payment. Every saved value lives in the visitor's own browser. The scope is one multi page site with one embedded single level browser demo and three interactive features layered on top. The full game is not built here.

## About Northwake Studio

Northwake Studio is a small independent game studio. The Last Seal: Polebound is its debut title. No prior website or brand site exists for this game.

Brand tone: mythic and hand drawn, built on a cold versus warm duality where the North reads as ice and the South reads as fire.

Tagline (verbatim): `Two gods. One seal. One last journey.`

## Main Goal

Build a static, browser based reveal website for The Last Seal: Polebound that presents the game's story, characters, world map, and a single level playable browser demo, with three interactive features (an interactive journey map, an ice and fire theme toggle, and a demo completion unlock) plus a companion picker, where every saved value persists in the visitor's browser through localStorage.

## Requirements

The build assembles the supplied text and the supplied artwork into a multi page website. All copy comes from the Reference Copy section of this file. All artwork comes from the supplied reference images listed in the Reference Materials section. The build places these as given and does not author new copy or new artwork.

### Core Site Structure

1. The site has exactly six pages: Home, Story, Characters, Journey, Gallery, Play the Demo.
2. One optional seventh page or section is a Wishlist form. The Wishlist form is optional and is not required to pass.
3. Every page carries the same header and the same footer.
4. The header contains navigation links to all six pages.
5. The navigation indicates the current page with a visible active state.
6. The header contains the theme toggle control.

### Page: Home

7. The Home page shows the supplied logo reference_img_1.png.
8. The Home page shows the key art reference_img_2.png as a full width hero image.
9. The Home page shows the tagline text `Two gods. One seal. One last journey.` from the Reference Copy section.
10. The Home page shows the hook line `Two gods broke the world. One held the line. The last seal is failing.` from the Reference Copy section.
11. The Home page shows two buttons labelled `Play Demo` and `Wishlist` that link to pages inside the site.

### Page: Story

12. The Story page shows the six lore sections from the Reference Copy section in the order given there.
13. Each lore section is paired with one supplied illustration.

### Page: Characters

14. The Characters page shows seven character cards, one for each entry in the Reference Copy section.
15. Each character card shows the supplied portrait for that character from reference_img_3.png through reference_img_9.png, the character name, and the one line bio for that character.

### Page: Journey (Interactive Map)

16. The Journey page shows the base map image reference_img_10.png.
17. The Journey page places exactly five markers on the map, one for each entry in the Reference Copy section.
18. Selecting a marker opens a side panel that shows that marker's title and that marker's description from the Reference Copy section.
19. Selecting a different marker replaces the panel content with the newly selected marker's title and description.

### Page: Gallery / Codex

20. The Gallery page shows six tiles using reference_img_11.png through reference_img_16.png.
21. Tiles one through five are shown unobscured at all times.
22. Tile six starts in a locked state that hides reference_img_16.png behind a locked cover.
23. Tile six switches to its revealed state showing reference_img_16.png once the demo completion flag is set.
24. Tile six stays revealed after a page reload once the demo completion flag is set.

### Page: Play the Demo (Temple Relic Run)

25. The Play the Demo page embeds the Temple Relic Run browser game.
26. The game board is a grid of ten columns by ten rows.
27. The board uses reference_img_17.png, reference_img_18.png, and reference_img_19.png for floor, wall, and hazard tiles.
28. The player avatar uses reference_img_20.png.
29. The board places exactly three relics using reference_img_22.png.
30. The board places exactly six hazard tiles using reference_img_19.png.
31. The board places exactly one exit tile using reference_img_23.png.
32. The board shows one monster using reference_img_21.png.
33. The player moves with the arrow keys and with the W, A, S, D keys, one tile per key press.
34. Walking the player onto a relic tile collects that relic and increases the collected count by one.
35. The collected count is displayed during play and starts at zero.
36. Walking the player onto a hazard tile removes one life.
37. The player starts with three lives, displayed during play.
38. The exit tile ends the level with a win only after all three relics are collected.
39. A timer counts up in whole seconds during play and is displayed.
40. The lowest completion time is stored in localStorage under the key `polebound_best_time` and displayed.
41. Reaching zero lives ends the level with a game over state.
42. The win state and the game over state each provide a restart control that resets the board to its start state.
43. Reaching the win state sets the localStorage flag `polebound_demo_unlocked` to a true value.

### Interactive Features

44. Interactive journey map: the five markers on the Journey page are fixed in position and each opens its own mission text, as specified in requirements 17 through 19.
45. Theme toggle: one control switches the whole site between an ice theme and a fire theme by swapping CSS custom properties.
46. The ice theme is the default theme on first visit.
47. The selected theme is stored in localStorage under the key `polebound_theme` and is applied on every page after a reload.
48. Demo unlock: the demo completion flag from requirement 43 is the trigger that reveals Gallery tile six, as specified in requirements 23 and 24.
49. Companion picker: one control lets the visitor choose either the monkey or the dog.
50. The chosen companion is stored in localStorage under the key `polebound_companion`.
51. The chosen companion appears beside the hero in the demo using reference_img_24.png for the monkey or reference_img_25.png for the dog.
52. On the Characters page, the card matching the chosen companion shows a visible highlight.

### Baseline Requirements

53. The layout is responsive and holds its structure from a 360 pixel viewport width up to a 1440 pixel viewport width.
54. The site renders without layout breakage on the latest Chrome, Edge, Firefox, and Safari.
55. Every image element carries non-empty alt text.
56. The theme toggle is operable using the keyboard.
57. The demo is operable using the keyboard.
58. Every page sets a favicon using reference_img_26.png.
59. Each page sets its own browser tab title using the values in the Reference Copy section.
60. The site loads with zero errors in the browser console.
61. The site has zero broken internal navigation links.
62. The site has zero missing image references.

## Visual & Technical Specs

### Colors

Ice theme: Background `#0A1826`, Surface `#14283C`, Primary `#1E4D6B`, Accent `#6FB7D8`, Text `#E8F1F8`.

Fire theme: Background `#1A0D0A`, Surface `#2C1712`, Primary `#6B2A1E`, Accent `#E0772E`, Text `#F7ECE6`.

### Typography

| Usage | Font | Notes |
|---|---|---|
| Headings | Cinzel | Loaded from Google Fonts |
| Body | Inter | Loaded from Google Fonts, base size 16 pixels |

### Dimensions

- Demo board: ten columns by ten rows of tiles.
- Responsive range: 360 pixels to 1440 pixels viewport width.

## Technical Requirements

- Languages: HTML5, CSS3, and vanilla JavaScript.
- Platform: static browser based site that runs by opening `index.html` in a browser.
- Storage: browser localStorage only, using the keys `polebound_best_time`, `polebound_demo_unlocked`, `polebound_theme`, and `polebound_companion`.
- Browser support: latest Chrome, Edge, Firefox, and Safari.
- Fonts: Cinzel and Inter loaded from a free Google Fonts link.

### Allowed Tech Stack

1. Plain HTML, CSS, and JavaScript.
2. A free Google Fonts link for Cinzel and Inter.

### Not Allowed

- Backend servers, databases, authentication, or payment.
- JavaScript frameworks or a required build or compile step.
- Paid plugins, paid themes, or paid services.

## Reference Materials

The reference images are supplied as `reference_img_1.png` through `reference_img_26.png` directly in this folder. Use these files as supplied. The table maps each file to its subject.

| File | Subject |
|---|---|
| reference_img_1.png | Logo |
| reference_img_2.png | Key art (hero scene) |
| reference_img_3.png | Character portrait: Ira |
| reference_img_4.png | Character portrait: Hanu |
| reference_img_5.png | Character portrait: Sarru |
| reference_img_6.png | Character portrait: Velmoth |
| reference_img_7.png | Character portrait: Korrin |
| reference_img_8.png | Character portrait: Vahl |
| reference_img_9.png | Character portrait: Maro Vex |
| reference_img_10.png | Journey map base |
| reference_img_11.png | Gallery scene 1 |
| reference_img_12.png | Gallery scene 2 |
| reference_img_13.png | Gallery scene 3 |
| reference_img_14.png | Gallery scene 4 |
| reference_img_15.png | Gallery scene 5 |
| reference_img_16.png | Gallery scene 6 (unlock reveal) |
| reference_img_17.png | Demo tile: floor |
| reference_img_18.png | Demo tile: wall |
| reference_img_19.png | Demo tile: hazard |
| reference_img_20.png | Demo sprite: hero |
| reference_img_21.png | Demo sprite: monster |
| reference_img_22.png | Demo sprite: relic |
| reference_img_23.png | Demo sprite: exit seal |
| reference_img_24.png | Companion sprite: monkey |
| reference_img_25.png | Companion sprite: dog |
| reference_img_26.png | Favicon |

## Reference Copy

Place this text as given. The Story sections appear in the order shown.

### Site copy

- Site name: The Last Seal: Polebound
- Studio: Northwake Studio
- Tagline: Two gods. One seal. One last journey.
- Home hook line: Two gods broke the world. One held the line. The last seal is failing.
- Button labels: Play Demo, Wishlist
- Wishlist confirmation message (shown locally): Now on the list. Word will arrive when the seal breaks.

### Page titles (browser tab)

- Home: The Last Seal: Polebound
- Story: Story | The Last Seal: Polebound
- Characters: Characters | The Last Seal: Polebound
- Journey: Journey | The Last Seal: Polebound
- Gallery: Gallery | The Last Seal: Polebound
- Play the Demo: Play the Demo | The Last Seal: Polebound

### Story lore (six sections, in order)

1. Three gods. In the first age there were three gods. Two of them, Korrin and Vahl, were made of opposite force: one of frost, one of ash.
2. The war. Korrin and Vahl turned on each other. Their war cracked the land and boiled the seas, and the world began to end.
3. The sealing. The third god, Velmoth the Watcher, woke and stopped the fight. Velmoth bound Korrin beneath the North Pole and Vahl beneath the South Pole, and set a seal on each.
4. The re-evolution. With the gods bound, the few survivors rebuilt. Over long ages the world healed and a new people spread across it.
5. The antagonist. Maro Vex studied the old records until he learned how to break the seals and wake the bound gods on purpose.
6. The dreaming hero. Velmoth speaks to one person through dreams. Ira carries the warning, two companions, and one task: reach the failing seals before Maro Vex does.

### Character cards (seven entries)

1. Ira: The Dreamer. Receives Velmoth's warning in sleep and sets out to hold the seals.
2. Hanu: Monkey Companion. Quick and surefooted; reaches what others cannot.
3. Sarru: Dog Companion. Tracks scent and senses danger before it arrives.
4. Velmoth: The Watcher, the third god. Sealed the others and now guides Ira through dreams.
5. Korrin: The Frost-Bound, sealed beneath the North Pole.
6. Vahl: The Ash-Bound, sealed beneath the South Pole.
7. Maro Vex: The antagonist who learned how to break the seals.

### Journey markers (five entries, in route order)

1. The Dreamer's Waking. Ira wakes from Velmoth's vision and leaves the highlands to begin the journey south.
2. The Cartographer's Ruin. Recover the first map fragment from a collapsed observatory.
3. The Drowned Causeway. Cross the flooded land bridge while the tide hazards rise.
4. The Warden Beast. Outlast the warden that guards the southern road.
5. The South Seal. Reach the southern seal before Maro Vex can break it.

## Deliverables

| # | Item | Format | Notes |
|---|---|---|---|
| 1 | Site source | `.zip` | One zip containing the full site source and the supplied reference images |
| 2 | Six HTML pages | `.html` | index, story, characters, journey, gallery, demo |
| 3 | Stylesheet | `.css` | Site styles including both theme palettes |
| 4 | Scripts | `.js` | Demo, theme toggle, journey map, gallery unlock, companion picker |
| 5 | README | `.md` | How to open and run the site |

### File Naming Convention

```
polebound-site_v1.zip
```

Rules:
- Use lowercase kebab-case for all file names inside the zip.
- No spaces in any file name.

### Folder Structure

```
polebound-site/
  index.html
  story.html
  characters.html
  journey.html
  gallery.html
  demo.html
  css/
    styles.css
  js/
    main.js
  img/
  README.md
```

The supplied reference images are placed in the `img/` folder of the delivered site.

## Scope Boundaries

### DO

- Build the six page site, the single level demo, the three interactive features, and the companion picker.
- Place the supplied copy and artwork as given.
- Keep all saved values in browser localStorage.

### DO NOT

- Do not build the full game: no multi level campaign, no combat system, no cut scenes, and no progression beyond the single demo level.
- Do not add any backend, database, authentication, profile, real payment, or checkout.
- Do not author new artwork or new story copy. All text and images are supplied.
- Do not add app store listings, real email capture, newsletter delivery, analytics accounts, social login, or multiplayer.
- Do not add audio production, video trailers, or animation beyond simple CSS transitions.

## Quality Control / Pre-Submission Checklist

1. [ ] All six pages are present and reachable from the header navigation.
2. [ ] The theme toggle switches the whole site between the ice theme and the fire theme.
3. [ ] The selected theme survives a page reload.
4. [ ] The demo collects three relics, tracks three lives, and ends with a win only after all three relics are collected.
5. [ ] Completing the demo reveals Gallery tile six, and tile six stays revealed after reload.
6. [ ] The chosen companion appears in the demo and highlights its card on the Characters page.
7. [ ] Every image carries non-empty alt text.
8. [ ] The browser console shows zero errors.
9. [ ] File names use lowercase kebab-case with no spaces.

## Acceptance Checklist

1. [ ] The delivery is one zip named `polebound-site_v1.zip`.
2. [ ] The site opens by loading `index.html` with no server.
3. [ ] The site has exactly six pages: Home, Story, Characters, Journey, Gallery, Play the Demo.
4. [ ] The Journey page shows the base map with exactly five markers, each opening its own mission title and description.
5. [ ] The demo board is ten columns by ten rows with exactly three relics, exactly six hazard tiles, and exactly one exit tile.
6. [ ] The exit ends the level with a win only after all three relics are collected.
7. [ ] The best completion time is stored under `polebound_best_time` and displayed.
8. [ ] The theme choice is stored under `polebound_theme` and applied on every page after reload.
9. [ ] The companion choice is stored under `polebound_companion`.
10. [ ] The site renders from 360 pixels to 1440 pixels viewport width without layout breakage.

## Evaluation Criteria

- Page count and page set match the six named pages.
- Journey map marker count equals five, with correct per marker text.
- Demo board dimensions, relic count, hazard count, and exit count match the stated values.
- Theme toggle, demo unlock, and companion picker each persist through localStorage as specified.
- Exact color values and the two named fonts are applied.
- File naming and folder structure match the stated pattern.

## Final Goal

The result is a static reveal website for The Last Seal: Polebound that a visitor can open in a browser and use without any server. The visitor reads the story, meets the cast, follows the route on an interactive map, switches between an ice theme and a fire theme that is remembered, picks a companion that shows up in the demo, plays one short level, and on finishing it unlocks the final Gallery tile. Northwake Studio receives one zip that runs as delivered and presents the supplied story and artwork exactly as given.
