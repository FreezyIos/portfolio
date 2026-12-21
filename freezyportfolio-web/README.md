[← Selected work](../)

<p><sub>PERSONAL WEBSITE · DESIGN &amp; DEVELOPMENT</sub></p>

# Freezy Portfolio

A multilingual site that brings together my software, games, and interface work, and connects those projects to my career and résumé.

[Development history](#development-history) · [Implemented functionality](#implemented-functionality) · [Design](#design) · [Technology stack](#technology-stack)

<img src="screenshots/home.png" alt="Freezy portfolio home with monochrome artwork and a compact navigation bar" width="100%">

<sub>Homepage · the introduction links directly to the work and career sections.</sub>

---

## Development history

I started with a public portfolio and a way to connect my projects to my career and résumé. I then built an editor to manage project content, media, and translations without redeploying for every edit. Before release, I checked localized URLs, desktop and mobile layouts, and the static fallback for WebGL scenes.

## Implemented functionality

- **Project catalog.** Filters and individual case pages make it possible to review the work by topic or open a single project directly.
- **Résumé and timeline.** Career information is presented separately; the résumé can draw project experience from published work.
- **Localization.** Nine language editions use distinct URLs and localized copy and metadata.
- **Content editing.** The editor manages project assets and language-specific publication without changing application code.

## Design

The monochrome interface leaves the strongest contrast for headings, work, and navigation. The main viewport introduces the person rather than showing a dense project grid. The catalog handles discovery. WebGL scenes have a static fallback and respect reduced-motion preferences.

<table><tr><td width="69%" valign="top"><a href="screenshots/projects.png"><img src="screenshots/projects.png" alt="Portfolio desktop project catalog" width="100%"></a><br><sub>Desktop · project catalog and filters</sub></td><td width="31%" valign="top"><a href="screenshots/mobile.png"><img src="screenshots/mobile.png" alt="Personal portfolio on mobile" width="100%"></a><br><sub>Mobile · introduction and navigation</sub></td></tr></table>

## Technology stack

| Layer | Technologies | What they do |
| :--- | :--- | :--- |
| Frontend | **TypeScript, React, Next.js App Router** | Page routes, localized layouts, case studies, and editor interface. |
| Content | **Node.js, SQLite** | Stores editable project content and publication state. |
| Visuals and media | **WebGL, Sharp** | Interactive scenes and optimized project images. |

[Visit the live portfolio →](https://freezy.freezyforce.ru/ru)
