# Wheel of Doom - Specification

## Overview

A single-page HTML web application that displays a spinning wheel to randomly select the next topic for a team knowledge share session. No build tools, frameworks, or server required -- just one `index.html` file opened in a browser.

---

## Purpose

Teams hold recurring knowledge share sessions and need a fun, visual way to pick the next topic. A user clicks "SPIN", the wheel animates, and a winner is announced.

---

## Architecture

- **Single file**: All HTML, CSS, and JavaScript live in one `index.html` file.
- **No dependencies**: Zero external libraries, frameworks, or CDN imports.
- **Rendering**: The wheel is drawn on an HTML5 `<canvas>` element (2D context).
- **Persistence**: Topic list is stored in `localStorage` under the key `wod-topics` as a JSON array of strings.

---

## Layout

The page has three main areas:

### 1. Header
- Title text: "Wheel of Doom"
- Gradient text effect (red `#e94560` to blue `#0f3460`)

### 2. Wheel Section (left/center)
- A circular canvas (420x420 CSS pixels, 840x840 internal resolution for sharpness)
- A **pointer** triangle positioned at the top center of the wheel, pointing downward into the wheel
- A **SPIN button** below the wheel

### 3. Sidebar (right)
- Heading: "Topics"
- A text input + "Add" button to add new topics
- A scrollable list of current topics, each showing:
  - A color swatch matching the wheel segment
  - The topic name
  - A remove button (x)

### 4. Result Overlay (modal)
- Hidden by default, shown after each spin completes
- Centered card with the text "The next topic is..." and the winning topic name
- A "Got it!" button to dismiss (clicking the backdrop also dismisses)

---

## Color Scheme

**Background**: Dark navy (`#1a1a2e`)
**Sidebar/cards**: Slightly lighter navy (`#16213e`)
**Accent/primary**: Red-pink (`#e94560`)
**Secondary**: Deep blue (`#0f3460`)
**Text**: Light grey (`#eee`)

### Wheel Segment Colors (12-color palette, cycled)

```
#e94560, #0f3460, #533483, #e78ea9,
#1b9aaa, #f4a261, #2a9d8f, #e76f51,
#6a4c93, #1982c4, #8ac926, #ff595e
```

---

## Wheel Drawing

- The wheel is divided into equal-angle segments (360 degrees / number of topics).
- Each segment is filled with a color from the palette (cycling if more topics than colors).
- Segment borders are drawn in the background color (`#1a1a2e`, 2px).
- Topic text is drawn radially -- rotated to the midpoint of each segment, right-aligned toward the outer edge, white, bold, 22px.
- Long labels are truncated with `...` if they exceed available space.
- A small center circle (radius 36px) is drawn over the hub, matching the background color with a red accent border.
- When the topic list is empty, the wheel shows a grey circle with the text "Add some topics!" centered.

---

## Spin Mechanics

### Trigger
- Click the SPIN button. Button is disabled during a spin.
- Spin is blocked if there are zero topics.

### Animation
- Total rotation: 5 to 10 full turns (randomized), i.e. `Math.PI * 2 * (5 + Math.random() * 5)` radians.
- Duration: 4000-5000ms (randomized).
- Easing: Cubic ease-out (`1 - (1 - t)^3`) -- starts fast, decelerates smoothly.
- Rendered via `requestAnimationFrame`, updating the global `angle` variable and redrawing the wheel each frame.

### Winner Determination
- The pointer is at the top of the wheel (angular position `-PI/2` in canvas coordinates).
- After the spin stops, the winning segment is calculated by:
  1. Normalizing the negative angle offset by `-PI/2` into the range `[0, 2*PI)`.
  2. Dividing by the slice angle and flooring to get the index.
- The winning topic name is displayed in the result overlay modal.

---

## Topic Management

### Default Topics
On first load (no localStorage data), the app seeds with:
```
TypeScript, AWS, Docker, Kubernetes, CI/CD, Testing, Security, Observability
```

### Adding a Topic
- Type into the input field and press Enter or click "Add".
- Empty/whitespace-only input is ignored.
- The topic is appended to the array, saved to localStorage, and the wheel + list re-render.

### Removing a Topic
- Click the x button next to any topic in the sidebar list.
- The topic is spliced from the array, saved, and re-rendered.

### Persistence
- Every add/remove saves the full array to `localStorage` key `wod-topics`.
- On page load, the app reads from `localStorage`; if absent, it falls back to defaults.

---

## Interaction Details

| Action | Result |
|---|---|
| Click SPIN | Wheel animates, button disables, result shown at end |
| Click SPIN while spinning | No effect (guarded by `spinning` flag) |
| Click SPIN with 0 topics | No effect |
| Press Enter in input | Same as clicking Add |
| Click x on a topic | Topic removed from list and wheel |
| Click "Got it!" on result | Modal dismissed |
| Click backdrop of result | Modal dismissed |

---

## Responsive Behavior

- The container uses flexbox with `flex-wrap: wrap` and `justify-content: center`, so on narrow viewports the sidebar wraps below the wheel.
- No explicit breakpoints; layout adapts naturally.

---

## Browser Requirements

- Any modern browser supporting Canvas 2D, `localStorage`, `requestAnimationFrame`, and ES6 (arrow functions, `const`/`let`, template literals).
- No IE11 support needed.

---

## File Structure

```
wheel-of-doom/
  index.html    # The entire application
```

That's it -- one file, no build step, no server.
