<p align="center"><a href="../">← Back to selected work</a></p>

<h1 align="center">Freezy Force</h1>
<p align="center"><strong>Website for an independent game studio</strong><br>
Art direction, responsive web design, and a multilingual publishing system</p>

<p align="center">
  <a href="#design">Design</a> ·
  <a href="#editorial-workflow">Editorial workflow</a> ·
  <a href="#technology">Technology</a> ·
  <a href="#screenshots">Screenshots</a>
</p>

<p align="center"><img src="./images/studio-home.jpg" alt="Freezy Force desktop homepage: monochrome forest artwork, oversized headline, and a clear link to the studio’s projects" width="1200"></p>

<p align="center"><em>Desktop homepage, captured from the English version of the local development build.</em></p>

## Brief

Freezy Force needed a place for players to discover its games and a place for the studio to share its story, publish news, and recruit collaborators. The site gives **Yomi: The Boundary** a dedicated showcase while keeping the studio’s identity and navigation consistent across projects.

| | |
| --- | --- |
| **Project** | Studio website and content management system |
| **Scope** | Studio homepage, project showcases, studio history, news, careers, and contact |
| **Status** | In development; the screenshots document the local build |
| **Studio** | [freezyforce.ru](https://freezyforce.ru/) |

## Design

- **A studio identity that leaves room for each game.** The homepage pairs a monochrome landscape with oversized Unbounded headlines. The compact navigation stays familiar when a visitor moves from the studio homepage into a game showcase, where the title and artwork take over the page.
- **A deliberate mobile crop.** On a narrow screen, the subject stays visible above the headline and the project button moves with the copy. A compact header keeps the language selector within reach.
- **Different layouts for different stories.** The studio page combines an editorial introduction, a timeline, and a gallery. The game page makes room for artwork, a synopsis, trailers, and screenshots without forcing those into the studio homepage.

## Editorial workflow

Payload manages studio pages, project pages, news, job listings, and media in the same admin interface. Reusable blocks such as split layouts, galleries, quotes, and specs let an editor assemble a page without changing its template.

| Editorial need | Implementation |
| --- | --- |
| Review changes before publishing | Drafts, version history, and live preview |
| Publish in multiple languages | Locale-prefixed routes, localized slugs, and per-language publishing states |
| Choose how a game is presented | Project artwork, featured placement, and optional calls to action |
| Maintain page metadata | Editable SEO fields, canonical URLs, and language alternates |

## Technology

| Layer | Stack |
| --- | --- |
| Web application | Next.js App Router, React, TypeScript |
| Content and storage | Payload CMS, SQLite |
| Interface | CSS, Embla Carousel, self-hosted fonts via Fontsource |
| Verification | Playwright browser tests |

Next.js renders both the studio site and the Payload interface in an npm workspace. The public routes use the locale and slug to resolve published content; drafts are reviewed through the editorial preview.

## Screenshots

All views were captured from the English locale of the local build.

<table>
  <tr>
    <td valign="top" width="72%">
      <img src="./images/studio-about.jpg" width="840" alt="Freezy Force About page with a large white headline over a monochrome village scene"><br>
      <strong>Studio profile</strong><br>
      The editorial full-width introduction to the studio.<br><br>
      <img src="./images/yomi-project.jpg" width="840" alt="Yomi: The Boundary project page on the Freezy Force website"><br>
      <strong>Game showcase</strong><br>
      A dedicated page for Yomi: The Boundary.
    </td>
    <td valign="top" width="28%">
      <img src="./images/mobile-home.jpg" width="300" alt="Freezy Force homepage on mobile with a portrait crop, language selector, and compact menu"><br>
      <strong>Mobile homepage</strong><br>
      The same art direction in a portrait layout.
    </td>
  </tr>
</table>

---

This case study documents the website; the application source is not included in the portfolio.
