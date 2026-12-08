<div align="center">

# Nammura Trails

**Stay local. Travel deeper. — A community-run travel & homestay platform across all 31 districts of Karnataka.**

[Live Demo](#screenshots--demo) · [Report Bug](https://github.com/sampreeth6360-commits/Nammura-trails/issues/new?labels=bug) · [Request Feature](https://github.com/sampreeth6360-commits/Nammura-trails/issues/new?labels=enhancement)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Zero Build](https://img.shields.io/badge/Build-Zero%20Dependencies-244032?style=for-the-badge)](#tech-stack)
[![GitHub last commit](https://img.shields.io/github/last-commit/sampreeth6360-commits/Nammura-trails?style=for-the-badge&color=9B3D1A)](https://github.com/sampreeth6360-commits/Nammura-trails/commits/main)
[![GitHub repo size](https://img.shields.io/github/repo-size/sampreeth6360-commits/Nammura-trails?style=for-the-badge&color=4F4A42)](https://github.com/sampreeth6360-commits/Nammura-trails)

</div>

---

## Table of Contents

- [Overview & Key Features](#overview--key-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Running Locally](#running-locally)
- [Screenshots / Demo](#screenshots--demo)
- [Contributing](#contributing)
- [License](#license)

---

## Overview & Key Features

**Nammura Trails** (*Nammuru Trails*) is a zero-build, single-page web application designed to connect travelers directly with verified family homestays, local guides, artisan collectives, and cultural experiences across **all 31 districts of Karnataka**, ensuring **82% of booking revenue** goes directly to local hosts.

### Key Features

| Area | Capabilities |
| --- | --- |
| **Explore & Discovery** | 40 curated listings spanning homestays, hotels, guides, culture & craft workshops, and experiences across all 31 Karnataka districts. |
| **Search & Filtering** | Autocomplete search bar (`Where`, `Check in`, `Check out`, guest stepper, `Category`), 11 theme tabs (Heritage, Nature, Waterfalls, Beaches, Spiritual, Adventure, Cultural, Village stays, Food, Hidden gems), district/place dropdowns, and toggleable infinite scroll with skeleton loaders. |
| **Interactive Media** | Full-width showcase hero video (`hero.mp4`) with lock, play/pause, and mute controls; destination marquee; photo gallery modal with attribution; 3D card tilt hover effects; and SVG scenic fallbacks. |
| **Role-Based Dashboards** | Built-in sign-in gate (Google email form, Guest browsing, and quick-access **Demo Tourist**, **Demo Owner**, and **Demo Admin** accounts). |
| **Tourist Tools** | Browse nearby listings, save favorites to a wishlist, book stays/experiences, mark trips completed, and submit star ratings & reviews. |
| **Business Owner Tools** | Edit business profile, publish new listings with client-side canvas image resizing (up to 4 photos) or scenic SVG templates, adjust pricing/availability, and confirm or complete incoming bookings. |
| **Admin Moderation** | View platform KPIs, verify/suspend/delete users, approve/hide/feature/remove listings, override booking statuses, toggle a site-wide maintenance banner, and reset the demo database. |
| **UX & Accessibility** | Light/Dark theme persistence (`nt_theme`), keyboard navigation (`Escape`, arrow keys), pull-to-refresh gesture, toast notifications, and Terms & Cookies modals. |

---

## Tech Stack

| Layer | Technology | Purpose |
| --- | --- | --- |
| **Frontend** | HTML5, CSS3, Vanilla JavaScript (ES6+) | Single-file application architecture (`index.html`) with custom CSS variables, responsive grids, and zero runtime/bundler dependencies. |
| **Typography** | Google Fonts (`Fraunces`, `Inter`) | Editorial serif headings paired with clean sans-serif UI body text. |
| **Storage & State** | Browser `localStorage` | Persists theme (`nt_theme`), cookie consent (`nt_cookie`), active session, listings, bookings, wishlists, and reviews client-side. |
| **Media & Assets** | Local JPEG/MP4 + Inline SVG | 45 Karnataka destination photos (`images/karnataka/`), 2 showcase videos (`videos/`), and procedural SVG landscape fallbacks. |
| **Deployment** | Any Static Host (GitHub Pages, Netlify, Vercel) | No build step required; serves `index.html` and static asset directories directly. |

---

## Project Structure

```text
Nammura-trails/
├── .gitignore                  # Ignores .env, node_modules/, dist/, OS/log files
├── README.md                   # Project documentation
├── index.html                  # Complete SPA (HTML, CSS, data seed, and JS logic)
├── images/
│   └── karnataka/
│       ├── manifest.json       # Image metadata & attribution manifest
│       └── *.jpg               # 45 curated destination photos across Karnataka
└── videos/
    ├── hero.mp4                # Hero banner showcase video
    └── login_bgd.mp4           # Sign-in modal background video
```

---

## Getting Started

### Prerequisites

- **Git** (to clone the repository)
- A **modern web browser** (Chrome, Edge, Firefox, or Safari)
- Any lightweight **static file server** (optional, e.g., **Python 3** or **Node.js** with `npx`)

> [!NOTE]
> This project has no `package.json`, no build step, and no backend dependencies.

### Installation

Clone the repository to your local machine:

```bash
git clone https://github.com/sampreeth6360-commits/Nammura-trails.git
cd Nammura-trails
```

### Environment Variables

No environment variables or `.env` files are required. All application data, demo accounts, and user preferences are stored locally in the browser via `localStorage`.

### Running Locally

Serve the directory with any static HTTP server:

**Using Python 3:**

```bash
python -m http.server 8000
```

**Using Node.js (`serve`):**

```bash
npx serve .
```

Then open `http://localhost:8000` (or the port shown in your terminal) in your browser.

---

## Screenshots / Demo

> Add your screenshots or screen recordings below once captured.

| View | Preview |
| --- | --- |
| **Hero & Explore Grid** | `![Hero & Explore](path/to/hero-screenshot.png)` |
| **Listing Detail & Booking Modal** | `![Booking Modal](path/to/booking-screenshot.png)` |
| **Tourist / Owner / Admin Dashboard** | `![Dashboard](path/to/dashboard-screenshot.png)` |

---

## Contributing

Contributions are welcome! To propose improvements or add new Karnataka trails:

1. **Fork** the repository.
2. **Create a feature branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Commit your changes:**
   ```bash
   git commit -m "Add: brief description of your change"
   ```
4. **Push to your branch:**
   ```bash
   git push origin feature/your-feature-name
   ```
5. Open a **Pull Request** on GitHub.

---

## License

This project currently does not include a `LICENSE` file. Contact the repository owner (`sampreeth6360-commits`) or add an open-source license (such as MIT) if you plan to distribute it publicly.
