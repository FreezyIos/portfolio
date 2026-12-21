[← Selected work](../)

<p><sub>ARTIST WEBSITE · DESIGN &amp; DEVELOPMENT</sub></p>

# Qqwein Portfolio

A portfolio and contact site for digital artist Qqwein, designed around the artwork rather than a generic services template.

[Development history](#development-history) · [Implemented functionality](#implemented-functionality) · [Design](#design) · [Technology stack](#technology-stack)

<img src="screenshots/home.png" alt="Artist Qqwein homepage with handwritten type, paper color and an illustration frame" width="100%">

<sub>Public homepage · handwritten typography and a sketchbook-inspired layout.</sub>

---

## Development history

I used the artist’s sketchbook as the visual starting point, then built the gallery, work pages, reviews, and contact flow around it. The editorial side lets the artist update work and reviews without changing the site code, and processes images as they’re uploaded.

## Implemented functionality

- **Work gallery.** Visitors can browse artwork and open individual work pages.
- **Reviews and contact.** The site separates social proof from the contact flow so visitors can find the information they need.
- **Appearance and layout.** Light, dark, and system theme options work across desktop and phone layouts.
- **Content editing.** The editor supports artwork, reviews, site settings, image uploads, and optimization.

## Design

Uneven borders and handwritten typography make the site feel closer to an artist’s sketchbook. The public pages put work and contact actions ahead of decorative details. Motion is kept subtle so it does not compete with the illustrations.

<table><tr><td width="69%" valign="top"><a href="screenshots/gallery.png"><img src="screenshots/gallery.png" alt="Qqwein public desktop gallery" width="100%"></a><br><sub>Desktop · artwork gallery</sub></td><td width="31%" valign="top"><a href="screenshots/mobile.png"><img src="screenshots/mobile.png" alt="Qqwein homepage on mobile" width="100%"></a><br><sub>Mobile · public homepage</sub></td></tr></table>

## Technology stack

| Layer | Technologies | What they do |
| :--- | :--- | :--- |
| Public site | **Next.js, React, Tailwind CSS** | The homepage, work pages, reviews, contact, themes, and responsive layouts. |
| Motion | **Framer Motion** | Small transitions and interaction details. |
| Backend and media | **NestJS, Prisma, MySQL, Sharp** | Content management, persistence, uploads, and image processing. |

[Visit Qqwein’s site →](https://qqwein.ru/)

<sub>Artwork belongs to its respective creator.</sub>
