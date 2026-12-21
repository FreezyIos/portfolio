[← Selected work](../)

<p><sub>EVENT PLATFORM · IT.MOSCOW</sub></p>

# GameCraft: Synapse

A participant and organizer platform for an IT.Moscow game-development marathon, structured around the competition’s stages instead of a single registration form.

[Development history](#development-history) · [Implemented functionality](#implemented-functionality) · [Design](#design) · [Technology stack](#technology-stack)

<img src="screenshots/home.png" alt="GameCraft Synapse landing page with orange event branding and participation actions" width="100%">

<sub>Event homepage · demo run with fictional participant records.</sub>

---

## Development history

I first built the participant and team flows, then added the tools needed as the marathon progressed: progress reports, game submissions, jury review, and voting. The final stage brought results, certificates, and exports together for organizers. I refined the phone layouts after those workflows were in place.

## Implemented functionality

- **Participant hub.** Profiles, team pages, invites, and a mentor workflow get teams ready to enter the marathon.
- **Stage-based submissions.** Teams can submit progress reports and game builds, then hand in a final version.
- **Judging and audience voting.** Jury scoring and audience voting are separate views with different roles.
- **Organizer tools.** Moderation, published results, printable certificates, and CSV export support the end of the event.

## Design

The public experience uses a strong orange-and-black event identity, large type, and prominent calls to participate. Team pages favor an overview with deeper subpages for details. Organizer actions live in grouped admin navigation rather than in the participant flow.

<table><tr><td width="69%" valign="top"><a href="screenshots/teams.png"><img src="screenshots/teams.png" alt="GameCraft desktop team directory" width="100%"></a><br><sub>Desktop · team directory</sub></td><td width="31%" valign="top"><a href="screenshots/mobile.png"><img src="screenshots/mobile.png" alt="GameCraft on mobile" width="100%"></a><br><sub>Mobile · event entry point</sub></td></tr></table>

<img src="screenshots/team.png" alt="GameCraft local demo team page" width="100%">

<sub>Team page · shared project and participant information.</sub>

## Technology stack

| Layer | Technologies | What they do |
| :--- | :--- | :--- |
| Frontend | **TypeScript, React, Next.js App Router, Tailwind CSS** | Public event site, participant workspace, and role-specific screens. |
| Admin and data | **Payload CMS, PostgreSQL** | Content and permissions, participation, submissions, and judging records. |
| File storage | **S3-compatible storage** | Uploaded builds and media. |
| QA tooling | **Vitest, Playwright** | Automated checks for application and browser flows. |

<sub>Screenshots are from a local run with synthetic records; they do not represent actual event participation counts.</sub>
