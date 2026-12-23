# Technical Documentation

**Project:** Personal Portfolio — SWE 363 Assignment 4: Personal Web Application
**Author:** Jude Nasser · 202363250
**Live site:** [YOUR SITE LINK]

---

## 1. Overview

This is a single-page portfolio website built with HTML, CSS and vanilla JavaScript. There is no back end, no framework and no build step. The browser opens `index.html` and everything runs on the visitor's side. The one outside service is DummyJSON, which provides the quotes.

The site grew over four assignments:

| Assignment | What was added |
|---|---|
| 1 | Page structure, colour system, theme toggle |
| 2 | Contact form checks, personal greeting, card hover animation |
| 3 | Quote API, project filter and sort, remembered theme, visit timer |
| 4 | Lamp switch with sound, fading lights, project images, live site |

---

## 2. Architecture

| File | Job |
|---|---|
| `index.html` | What is on the page |
| `css/styles.css` | How it looks |
| `js/script.js` | What happens when the visitor does something |

JavaScript changes text, attributes and elements. It never sets a colour or any other style. The script is loaded with `defer`, so it runs after the browser has read the whole page and every element it looks for already exists.

`script.js` is split into sections: theme, contact form, quote API, projects and visit timer. The last four lines start the page:

```javascript
applyTheme();
updateProjects();
updateVisitTimer();
setInterval(updateVisitTimer, 1000);
```

### Where data is kept

| Data | Where | Lasts |
|---|---|---|
| Light or dark choice | `theme` variable and `localStorage` | Until the visitor clears site data |
| Visitor's name | `localStorage` | Until the visitor clears site data |
| Project list | `projects` array in `script.js` | Part of the code |
| Filter and sort choice | The two dropdowns | Until the page is reloaded |
| Visit start time | `visitStart` variable | Until the page is reloaded |

---

## 3. The Lamp Switch (Assignment 4)

This is the creative feature. The night mode button became a lamp: it sits at the top of the page, its text says what clicking it will do, and it clicks like a real switch.

### 3.1 What happens on a click

```javascript
const clickSound = new Audio("assets/sounds/switch.mp3");

toggle.addEventListener("click", () => {
    theme = theme === "Dark" ? "Light" : "Dark";

    localStorage.setItem("theme", theme);

    applyTheme();

    clickSound.currentTime = 0;
    clickSound.play();
});
```

1. The `theme` variable flips.
2. The new value is saved in the browser.
3. `applyTheme()` makes the page match it.
4. The sound goes back to the start and plays. Without `currentTime = 0`, clicking again while the sound was still playing would not restart it.

### 3.2 Making the page match the theme

```javascript
function applyTheme() {
    if (theme === "Dark") {
        root.setAttribute("data-theme", "dark");
    } else {
        root.removeAttribute("data-theme");
    }

    toggle.textContent = theme === "Dark" ? "💡 Lights on" : "💡 Lights off";
    toggle.setAttribute("aria-pressed", String(theme === "Dark"));
}
```

`applyTheme()` runs in two situations: after every click, and once when the page opens, to restore the saved choice.

**Why the sound is in the click handler and not in `applyTheme()`.** If it were in `applyTheme()`, the page would also try to play it on opening, when nobody has touched the lamp. Browsers usually block sound before the visitor has interacted with the page, so this would also cause an error in the console.

**Why the lamp text is set in JavaScript.** `applyTheme()` replaces the button's text as soon as the page loads, so a change made only in the HTML would disappear straight away.

### 3.3 The fade

`body` and `header` both have `transition: background-color 0.3s ease`. The header needs its own rule because it has its own background colour. With the rule on `body` only, the header would change instantly while the rest of the page faded. The timing matches the project cards.

---

## 4. The Colour System

All colours are CSS variables defined on `:root`. Dark mode redefines the same names:

| Variable | Light | Dark | Used for |
|---|---|---|---|
| `--ink` | `#242220` | `#f2e7ec` | Headings and main text |
| `--paper` | `#faf7f2` | `#271d23` | Card background |
| `--shell` | `#f0ece6` | `#1b1418` | Page background |
| `--accent` | `#7a5c3e` | `#d99ab0` | Borders, links, labels |
| `--muted` | `#8a8279` | `#a8949c` | Paragraph text |
| `--invpaper` | `#271d23` | `#faf7f2` | Card background on hover |
| `--invink` | `#f2e7ec` | `#242220` | Card text on hover |
| `--rule` | `#ddd6cc` | `#3a2c33` | Divider colour, not used at the moment |

Setting `data-theme="dark"` on `<html>` is enough to repaint the whole page, because the rules use the variable names and not the colours themselves.

I learned in Assignment 1 why this only works if every colour uses a variable. My first version had four colours written directly in the rules, and they covered most of the visible page, so dark mode seemed to do almost nothing.

---

## 5. Inspirational Quote

`loadQuote()` runs when **Load Quote** is clicked:

1. It shows "Loading…".
2. It asks `https://dummyjson.com/quotes/random` for a quote with `fetch`.
3. If the reply isn't successful, it throws an error. `fetch` does this by itself only when the network fails, so a server error has to be checked with `response.ok`.
4. It shows the quote and its author.
5. If anything failed, `catch` shows "Sorry, we couldn't load a quote. Please try again."

The quote is loaded only when the visitor asks for it, so the page opens without waiting for another website.

---

## 6. Projects

Each project is an object in the `projects` array, with a name, description, link, image, category and date. `renderProjects()` builds one card for each. To add a project, add an object to the array. The HTML doesn't need to change.

`updateProjects()` runs when the page opens and whenever a dropdown changes:

1. **Filter** — keep the projects in the chosen category, or all of them.
2. **Sort** — order what is left with `compareProjects()`.
3. **Render** — clear the old cards and build the new ones. If nothing is left, a message is shown instead.

Each project has two dates. `date` is written as `YYYY-MM`, so sorting it as text also sorts it by time. `dateLabel` is the version visitors read, such as "Expected May 2028".

---

## 7. Contact Form and Greeting

The form uses `novalidate` to switch off the browser's own pop-ups, so the page can show its own messages. When it is submitted, the script:

1. Stops the page from reloading with `event.preventDefault()`.
2. Clears the old messages.
3. Trims the three fields, so spaces alone count as empty.
4. Shows "Please fill in all fields." if one is empty.
5. Shows "Please enter a valid email address." if the browser's own email rule (`validity.valid`) rejects it.
6. Saves the name and shows "Welcome, [name]!".

When the page opens and a name is already saved, it shows "Welcome back, [name]!" and fills in the name field.

- **Saving on submit, not while typing.** My first version saved the name on every keystroke, which stored half-typed names. Moving it to the submit handler fixed that.
- **`textContent`, not `innerHTML`.** The visitor's name is shown as plain text, so HTML typed into the name field is displayed and not run.

---

## 8. Visit Timer

The page saves the time it was opened. Every second, `updateVisitTimer()` works out the difference and shows it as "12s" or "2m 10s". Working from the start time, and not adding one each second, keeps it correct even if the browser slows the timer down in a background tab.

---

## 9. Layout and Responsive Design

The layout uses Flexbox. Each card has `flex: 1 1 300px` and a maximum width of 420px, inside a container with `flex-wrap: wrap`. Cards sit side by side when there is room and stack when there isn't, without a media query. The contact form wraps in the same way.

`align-items: flex-start` stops a short card from stretching to match a taller one. Card images use `object-fit: contain`, so logos are not cropped.

---

## 10. Accessibility

- `lang="en"` on `<html>`
- A label for every form field and dropdown
- Alternative text on every project image, using the project's name
- The lamp is a real `<button>`, so it works with Tab, Enter and Space
- Greeting and error messages use `aria-live="polite"`, so screen readers announce them
- The lamp's sound is never the only sign that something happened, because the colours and the text change too

**Contrast.** Paragraph text (`--muted`) has a contrast of about 3.2:1 on the light background, below the 4.5:1 that WCAG AA asks for. In dark mode it is about 6.4:1, which passes. Changing the light value to `#6b635a` would raise it to about 5:1.

---

## 11. Design Decisions

**Plain JavaScript, not React.** I tried rewriting the site in React during Assignment 3. It broke, because browsers can't run React's JSX without a build step. Everything the site needs works in plain JavaScript, so I went back.

**A lamp, not another button.** The site already had a theme toggle at the bottom of the page, where it was easy to miss. Turning it into a lamp made it part of the page's personality and gave it a reason to be at the top.

**A full colour flip on card hover.** A lighter effect was considered. I kept the full flip, which shows each card in the opposite palette.

**[ADD ONE DECISION OF YOUR OWN: what you chose and why]**

---

## 12. Challenges

| Challenge | Status |
|---|---|
| React broke the site | Solved: went back to plain JavaScript |
| Night mode was forgotten after a refresh | Solved: saved in `localStorage` and read when the page opens |
| Showing my art on the page itself | Not done yet: it is still a link to Notion |

---

## 13. Known Limitations and Future Work

- **Art gallery.** The next feature I want to add is a gallery of my drawings on the page.
- **The contact form doesn't send messages.** That would need a server.
- **The lamp sound has no separate off switch.** Visitors can mute the tab.
- **Blocked storage isn't handled.** If a browser blocks `localStorage`, the script stops. Wrapping those calls in `try…catch` would fix it.
- **The hover effect can stick on touch screens.** `@media (hover: hover)` would limit it to devices with a mouse.
- **The visitor's system theme is ignored.** `prefers-color-scheme` could choose the first theme.

---

## 14. Deployment

The site is hosted on Render as a static site, connected to the `main` branch of this repository. It has no build command, and the publish directory is `.`, the folder that contains `index.html`. Each push to `main` updates the live site.

---

## 15. Testing

### Automated check

Claude tested the site in Google Chrome on 23 December 2026 with a script. The quote service was simulated for this test, so the real one still needs to be checked by hand.

| Test | Result |
|---|---|
| Lamp switches the colours and the text on every click | Pass |
| Sound is silent on load and plays on each click | Pass |
| Theme is remembered after a refresh | Pass |
| Lamp works with the keyboard | Pass |
| Quote is shown, and the error message appears for a server error and for no connection | Pass |
| All four filters and all four sort orders | Pass |
| Empty form, spaces only, wrong email and correct form | Pass |
| "Welcome back" and the saved name after a refresh | Pass |
| No sideways scrolling at 375px, 768px and 1280px | Pass |

### My own testing

| Test | Browser or device | Result |
|---|---|---|
| Live site opens in a private window | [FILL IN] | [FILL IN] |
| Lamp click can be heard | [FILL IN] | [FILL IN] |
| Load Quote shows a real quote | [FILL IN] | [FILL IN] |
| Whole site on a phone | [FILL IN] | [FILL IN] |
| Whole site in a second browser | [FILL IN] | [FILL IN] |