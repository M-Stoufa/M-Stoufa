<div align="center">

# Mustafa Boussen

**Full-stack developer & student · Tunisia**

I build small, real products: public websites that are fast, accessible and honest
about what they are, and the private tools their owners use to keep them current.
Lately I have also been writing native Windows software, for when the browser is the
wrong tool.

[![Based in Tunisia](https://img.shields.io/badge/based%20in-Tunisia-b34a2c?style=flat-square)](#)
[![Open to internships & junior roles](https://img.shields.io/badge/open%20to-internships%20%26%20junior%20roles-2f6f4e?style=flat-square)](mailto:boussenmostafa@gmail.com?subject=Internship%20%2F%20junior%20role)

[![Email](https://img.shields.io/badge/email-boussenmostafa%40gmail.com-211914?style=flat-square&logo=gmail&logoColor=white)](mailto:boussenmostafa@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mustafa--boussen-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/mustafa-boussen-0135b541a)

</div>

---

> **Now** — finishing **LinkSentry AI**, a phishing-URL classifier built for university;
> building **StoufaWall**, a native Windows video-wallpaper controller; and prototyping
> **Islet**, a notch-style overlay for Windows in C#/.NET.

**[Selected work](#selected-work) · [Platform & native](#platform--native-apps) · [Toolbox](#toolbox) · [How I work](#how-i-work) · [Contact](#contact)**

## Selected work

### 01 · Café Foundou — QR menu & owner dashboard

<p align="center">
  <a href="https://cafefoundou.tn/"><img src="./assets/foundou-menu.webp" width="320" alt="Café Foundou mobile menu with categories and cake photographs"></a>
  <a href="https://cafefoundou.tn/#/service"><img src="./assets/foundou-admin.webp" width="320" alt="Café Foundou owner sign-in screen"></a>
</p>

`React 19` `TypeScript` `Vite` `Supabase` `Vitest` `Playwright` — **live** at [cafefoundou.tn](https://cafefoundou.tn/)

A mobile-first QR menu for a café in Le Kef. Customers scan the code on the table;
the owner signs in to a private editor and changes go live on their own.

- **Public menu** — 8 categories and 28 published items. Prices are stored as integer
  millimes and rendered as Tunisian dinars, with three supplied cake photographs and a
  graceful fallback to the bundled menu if Supabase is unreachable.
- **Owner space** — Supabase Auth with an `owners` allow-list, RLS on every table, and
  security-definer RPCs for drafts and publishing. One shared draft, debounced autosave,
  and automatic publishing — no separate “publish” button.
- **Verification** — Vitest and Testing Library, axe-core with 0 violations across 16
  route/width combinations, Playwright audits for contrast, tap targets and dialogs,
  plus print-ready QR cards generated with Python.

<sub>Client project · source private · live at cafefoundou.tn</sub>

---

### 02 · LinkSentry AI — phishing URL detector

<p align="center">
  <a href="https://github.com/M-Stoufa/linksentry-ai"><img src="./assets/linksentry-home.webp" width="47%" alt="LinkSentry AI analyze-URL workspace"></a>
  <a href="https://github.com/M-Stoufa/linksentry-ai"><img src="./assets/linksentry-result.webp" width="47%" alt="LinkSentry AI result showing a phishing prediction, model score and AI explanation"></a>
</p>

`Python 3.13` `FastAPI` `scikit-learn` `SQLite` `Gemini` — **public** · [M-Stoufa/linksentry-ai](https://github.com/M-Stoufa/linksentry-ai)

A decision-support tool that estimates whether a URL resembles a known phishing page —
without ever opening it. A trained classifier makes the call; a language model only
explains it.

- **Lexical analysis only** — 17 URL features, no network fetch. The model's score is
  mapped to three cautious bands, with the threshold visible on every result.
- **Bounded AI** — the LLM receives structured features, verdict, band and at most the
  registrable domain — never the full URL, path or query. The classifier always outranks
  the explanation.
- **Operational finish** — scan history, dashboard, model-performance and methodology
  pages; a pytest suite, hash-pinned dependencies, and a systemd + Nginx deployment.

<sub>University project · educational decision support, not a security guarantee</sub>

---

### 03 · LÜMA — restaurant website

<a href="https://m-stoufa.github.io/LumaRestaurant/"><img src="./assets/luma-site.webp" alt="LÜMA restaurant interior and atmosphere section" width="100%"></a>

`HTML5` `CSS3` `Vanilla JavaScript` — **demo** · [Live site](https://m-stoufa.github.io/LumaRestaurant/) · [Repository](https://github.com/M-Stoufa/LumaRestaurant)

A five-page site for LÜMA — Italian Kitchen & More in Le Kef, built only from the
restaurant's own photos, menu screenshots and confirmed business details.

- 217 menu entries across 23 categories, rendered as real HTML with instant search and
  category filters — not a PDF or an image.
- A 13-photo, keyboard-accessible lightbox, responsive WebP assets and a shared design
  system. No dependencies and no build step.
- A verified-content policy: no invented history, hours or ratings, and `noindex` while
  the site remains an unapproved demonstration.

<sub>Demo only · not the restaurant's official site</sub>

---

### 04 · Salon de Thé Caramel — tea salon website

<img src="./assets/caramel-site.webp" alt="Salon de Thé Caramel photo gallery section" width="100%">

`HTML5` `CSS3` `Vanilla JavaScript` `Python tooling` — **source** · [Repository](https://github.com/M-Stoufa/salon-de-the-caramel)

A five-page French site for a tea salon in Le Kef: home, story, menu, photo gallery and
anniversary reservations.

- 214 menu items across 8 categories, with live search, a sticky category rail and a
  result counter.
- A 52-photo gallery arranged in 21 staggered scenes, with thumbnails generated by a
  small Python tool and a keyboard- and touch-accessible lightbox.
- Schema.org `CafeOrCoffeeShop` data, Open Graph metadata, a PWA manifest, and a
  reservation form that posts to a configurable endpoint or falls back to a pre-filled
  WhatsApp message.

<sub>Client project · brand assets belong to the salon · not deployed</sub>

## Platform & native apps

### 05 · WeMayCare Network — community platform

`Node.js` `Express` `MySQL` `Discord API` `Cloudflare` `Docker` — **private**

One Node.js service runs the public site, the staff area and the Discord bot from a
single origin, backed by MySQL. Discord and Google OAuth, staff applications with
drafts, sessions and security events, plus a Cloudflare Worker + Tunnel front door.
The retired PHP implementation is kept only as a data-contract reference.

### 06 · StoufaWall — video wallpaper controller

`C++17` `Win32` `Direct3D 11` `Media Foundation` `MinGW-w64` — **personal build, December 2026**

A native tray app that plays video or still-image wallpapers behind the desktop icons.
Each monitor gets its own wallpaper and fit mode, and profiles save the whole layout;
monitors sharing a video share one decoder; fullscreen apps and the lock screen pause
playback. A hard 150 MiB private-commit and 5% CPU guard keeps it lean, and it builds
with MinGW-w64 without a runtime framework.

### 07 · Islet — notch-style overlay for Windows

`C#` `.NET 10` `Win32` `Direct2D` `DirectComposition` — **active prototype**

A frameless, top-center overlay that expands on hover like a notch. Built directly on
Win32 and DirectComposition: click-through outside the panel bounds, a critically damped
spring at ~116 Hz, fullscreen auto-hide, a global hotkey, tray controls and per-monitor
DPI. No WPF, WinUI, WebView or Electron.

## Toolbox

| | |
| --- | --- |
| **Languages** | TypeScript, JavaScript, Python, C++, C#, SQL, HTML/CSS |
| **Web** | React 19, Vite, Supabase, semantic HTML, responsive CSS, WebP |
| **Backend & data** | Node.js, Express 5, FastAPI, MySQL, SQLite, REST |
| **Native** | Win32, Direct3D 11, Direct2D, DirectComposition, Media Foundation, .NET 10, MinGW-w64 |
| **Integrations** | Discord OAuth & bots, Google OAuth, Gemini API, Cloudflare Workers & Tunnels |
| **Quality & delivery** | Vitest, Testing Library, Playwright, axe-core, pytest, node:test, ESLint, Stylelint, GitHub Actions, Docker, systemd |

## How I work

- **Accessibility is part of “done.”** Semantic HTML, keyboard paths, visible focus,
  44 px tap targets, reduced motion and measured contrast — not an afterthought.
- **Content gets verified.** Menu prices, item counts and business details are checked
  against the source material; provenance is documented instead of filling gaps.
- **Authorization lives on the server.** Supabase RLS or the API decides, never a hidden
  route or a disabled button.
- **Simple by default.** A static site when it can be static; a dependency only when it
  earns its place; native code when the browser is the wrong tool.
- **Documentation matches reality.** Setup steps, deployment notes, known limitations and
  private-demo warnings ship with the work.

## Currently

- Studying while taking on client work in parallel.
- Going deeper into TypeScript, automated testing and clean backend architecture.
- Learning Windows systems programming through StoufaWall and Islet.
- Open to internships and junior full-stack roles — on-site in Tunisia or remote.

## Contact

| | |
| --- | --- |
| **Email** | [boussenmostafa@gmail.com](mailto:boussenmostafa@gmail.com) |
| **LinkedIn** | [mustafa-boussen](https://linkedin.com/in/mustafa-boussen-0135b541a) |
| **GitHub** | [@M-Stoufa](https://github.com/M-Stoufa) |
| **Discord** | `st0ufa_` |
| **Location** | Tunisia |

---

<sub>Most client repositories are private; public repositories and live demos are linked
where available. Last updated December 2026.</sub>
