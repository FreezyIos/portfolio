<h1 align="center">THE LAST WAVE</h1>
<p align="center"><strong>An interactive promo website for a psychological horror game</strong></p>
<p align="center">
  <a href="#the-visitor-experience">Visitor experience</a> ·
  <a href="#content-management">CMS</a> ·
  <a href="#technical-overview">Technical overview</a> ·
  <a href="#interface-gallery">Gallery</a>
</p>

![The Last Wave homepage with the game's title and atmospheric artwork](./images/hero-section.jpg)

> **Role:** Full-stack developer and UI/UX designer  
> **Completed:** April 2026  
> **Scope:** Public-facing website, visual design, and custom CMS

I designed and built the site to give visitors a feel for the game before they play it. The public experience pairs a dark, neon-accented interface with optional moments of discovery. Behind it, an admin panel lets the team update game information, media, and download links without editing code.

## The visitor experience

- **Visual direction.** A dark palette and neon accents carry the game's atmosphere into the browser. Syne sets the display typography; JetBrains Mono appears in smaller interface details.
- **Motion and feedback.** A magnetic cursor with a trailing follower, hover states, parallax, and reveal animations give interactive elements a distinct feel.
- **Responsive layouts.** The interface adapts across desktop, tablet, and mobile.
- **Hidden interactions.** Visitors can discover visual-novel-style dialogue and effects by interacting with details in the environment.

<img src="./images/mobile-view.jpg" alt="The Last Wave's responsive mobile layouts" width="720">

<details>
<summary><strong>Behind the scenes: the hidden sequence</strong> (spoilers)</summary>

Butterfly interactions set off a chain of events that ends in a simulated system error and a fullscreen glitch animation. The sequence uses client-side effects and does not change the visitor’s system.

![The simulated system-error sequence and glitch effect](./images/bsod-effect.jpg)

</details>

## Content management

The admin panel separates everyday publishing from the website code.

| Feature | What it does |
| --- | --- |
| Content editor | Updates copy, game details, tags, character profiles, and gallery images. |
| Download manager | Configures direct downloads, links to external storefronts, and purchase buttons, with version tracking. |
| Analytics dashboard | Shows visitor and online activity. Unique-visitor counts use IP-based statistics. |
| Audit log | Records who changed what and when. |

![The Last Wave admin dashboard](./images/admin-dashboard.jpg)

## Technical overview

| Layer | Tools and implementation |
| --- | --- |
| Frontend | HTML5, CSS custom properties, and vanilla JavaScript |
| Backend | PHP 8.3 and PDO |
| Database | MySQL 8.0 |
| Design | Figma for interface design and prototyping; Photoshop for graphics |
| Administration | Password hashing with bcrypt, safeguards against cross-site scripting, and upload validation |

<details>
<summary><strong>Data model at a glance</strong></summary>

| Tables | Responsibility |
| --- | --- |
| `users`, `admin_logs` | Admin accounts and audit history |
| `settings` | Editable site settings |
| `characters`, `gallery`, `faq`, `game_tags` | Game content and media |
| `download_options` | Download and storefront links |
| `visit_logs` | Visitor statistics |

</details>

## Interface gallery

| Interface modal | Dialogue with Raven |
| :---: | :---: |
| <img src="./images/ui-details1.jpg" alt="Interface modal design" width="420"> | <img src="./images/ui-details2.jpg" alt="Visual-novel-style dialogue with Raven" width="420"> |

| 403 page | 404 page |
| :---: | :---: |
| <img src="./images/error403.jpg" alt="Custom 403 access-denied page" width="420"> | <img src="./images/error404.jpg" alt="Custom 404 page" width="420"> |

---

**Case study by [Freezy](https://t.me/freezy_dev)** · [Back to portfolio](../)

This is a commercial project. The application source code and database are not included in this repository.
