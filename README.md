# 202363250-JudeNasser-assignment4

**Personal Portfolio — SWE 363 Assignment 4: Personal Web Application**

A personal portfolio website built with HTML, CSS and vanilla JavaScript. It introduces who I am, shows what I am working on, and gives visitors a way to get in touch.

I aspire to the community of the older internet, so I brought that feeling into the design: a page that talks to its visitors, welcomes them back by name, and asks them to have a seat. It also shows two sides of me that are both very important to me, the technical and the artistic.

**Live site:** [YOUR SITE LINK]
**Author:** Jude Nasser · 202363250
**Course:** SWE 363 — Web Engineering & Development, KFUPM

---

## What's New in Assignment 4

| Change | What it does |
|---|---|
| Lamp switch | The night mode button is now a lamp at the top of the page. It clicks when you turn it on or off |
| Fading lights | The page fades between day and night instead of snapping |
| Project images | The Study Assist and Personal Portfolio cards now show screenshots |
| Live site | The site is online, so nobody needs to download it to see it |

---

## Features

- **Lamp switch** — switches the whole site between a light and a dark palette, with a click sound, and remembers the choice
- **Inspirational quote** — loads a random quote from an online service
- **Projects** — four cards that can be filtered by category and sorted by name or date
- **Contact form** — checks the name, email and message, and explains any mistake
- **Personal greeting** — greets visitors by name and welcomes them back on their next visit
- **Visit timer** — shows how long the visitor has been on the page
- **Responsive layout** — works on phone, tablet and desktop widths

---

## How to Use the Site

### Turn the lights on and off

Click the **💡 Lights off** button at the top of the page. You hear a click, the page fades to a dark plum palette, and the button changes to **💡 Lights on**. Click it again to go back. The site remembers your choice the next time you visit.

The sound only plays when you click. If you don't want to hear it, mute the browser tab.

### Load a quote

Click **Load Quote** to get a random quote. Click again for another one. This needs an internet connection. If the quote can't be loaded, the page tells you so and you can try again.

### Browse the projects

- **Category** shows all projects, or only the academic, creative or web ones.
- **Sort by** orders them A–Z, Z–A, newest first or oldest first.
- Each card has a link that opens in a new tab, so you won't lose your place.

### Get a personal greeting

1. Scroll down to **Contact Me!**
2. Fill in your name, email and message, then press **Submit**.
3. **"Welcome, [your name]!"** appears below the form.
4. The next time you open the page, it says **"Welcome back, [your name]!"** and your name is already filled in.

### If the form shows a message

| Message | What to do |
|---|---|
| "Please fill in all fields." | Fill in the empty field. Spaces alone don't count |
| "Please enter a valid email address." | Check the email, for example `jude@` is missing its ending |

> **Note:** the form has no server behind it, so your message is not sent or stored. Only your name and your light or dark choice are saved, and only in your own browser. To remove them, clear this site's data in your browser settings.

---

## Setup — Running It Locally

There is nothing to install and no build step.

**1. Clone the repository**

```bash
git clone https://github.com/S0DA-dot-PDF/202363250-JudeNasser-assignment4.git
```

Or click **Code → Download ZIP** on GitHub and unzip it.

**2. Move into the folder**

```bash
cd 202363250-JudeNasser-assignment4
```

**3. Open the page**

Double-click `index.html`, or from the terminal:

```bash
open index.html          # macOS
start index.html         # Windows
```

**Optional — run it on a local server**, which is closer to how the live site works:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

**Requirements:** a modern browser (Chrome, Firefox, Safari or Edge), and an internet connection for the quotes.

### If something doesn't work

| Problem | Try this |
|---|---|
| No click sound | Check that the tab and your device aren't muted, and that `assets/sounds/switch.mp3` exists |
| The quote doesn't load | Check your internet connection and click the button again |
| A project picture is missing | Check that the file name in `assets/images/` matches `script.js` exactly, including capital letters |

---

## Project Structure

```
202363250-JudeNasser-assignment4/
├── index.html                      # page content and structure
├── css/
│   └── styles.css                  # layout, both palettes, animations
├── js/
│   └── script.js                   # lamp, form, quote, projects, timer
├── assets/
│   ├── images/                     # project card images
│   └── sounds/
│       └── switch.mp3              # lamp click
├── docs/
│   ├── ai-usage-report.md          # how AI was used
│   └── technical-documentation.md  # how the site works and why
├── presentation/
│   ├── slides.pdf
│   └── demo-video.mp4
├── .gitignore
└── README.md
```

---

## Technologies Used

| Technology | Used for |
|---|---|
| HTML5 | Page structure |
| CSS3 | Flexbox layout, colour variables, transitions |
| JavaScript (vanilla) | All interactive features, with no libraries |
| Web Storage (`localStorage`) | Remembering the visitor's name and light or dark choice |
| Fetch API and [DummyJSON](https://dummyjson.com) | Loading quotes |
| Git and GitHub | Version control |

---

## AI Usage

I used Claude (Opus 5.6) for this assignment. It explained the requirements, suggested ideas for the creative feature, reviewed my changes, and wrote small pieces of code such as the lamp's click sound. It also made the two project screenshots, designed the slides from my answers, and drafted this README and the other documents, which I reviewed and edited.

The full log is in [`docs/ai-usage-report.md`](docs/ai-usage-report.md).

---

## Credits

- **Lamp click sound:** [SOUND NAME] by [CREATOR], from Pixabay — [LINK TO THE EXACT SOUND]
- **Quotes:** [DummyJSON](https://dummyjson.com)

---

## Documentation

- [Technical Documentation](docs/technical-documentation.md)
- [AI Usage Report](docs/ai-usage-report.md)