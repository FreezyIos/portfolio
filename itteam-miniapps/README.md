[← Selected work](../)

<p><sub>PLATFORM ENGINEERING · IT.TEAM</sub></p>

# IT.Team Mini Apps

I helped build the Mini Apps platform inside IT.Team: a catalog for students, a console for developers, and a workspace for moderation and publication.

[Development history](#development-history) · [Implemented functionality](#implemented-functionality) · [Design](#design) · [Technology stack](#technology-stack)

<img src="screenshots/catalog.png" alt="IT.Team Mini Apps catalog with student-app cards and search filters" width="100%">

<sub>Catalog · local demo with synthetic app and account data.</sub>

---

## Development history

I started with the data model and the basic app flow: browsing the catalog, reviewing permissions, and launching an app inside IT.Team. Once that worked, I built out the developer console and the tools moderators needed to review and publish apps. The final pass brought the SDK and developer documentation together and moved disruptive browser prompts into the portal itself.

## Implemented functionality

- **Catalog and launch.** Users can search and filter the catalog, inspect an app, review requested permissions, and open it inside IT.Team.
- **Developer console.** Authors can see their apps, versions, review states, launch statistics, and feedback.
- **Moderation and publication.** Moderators get a review queue, separate publication and visibility controls, complaints, and author analytics.
- **Developer documentation.** A categorized wiki covers setup, permissions, the runtime, and publication.

## Design

The catalog uses a card grid and keeps search and filters above the apps. The developer console and the admin workspace use similar navigation, but separate author tools from platform-wide moderation. In-app sheets keep prompts inside the portal instead of interrupting the flow with browser dialogs.

<img src="screenshots/developer-console.png" alt="Developer dashboard showing app versions, launches, and feedback" width="100%">

<sub>Developer console · versions, analytics, ratings, and feedback.</sub>

<p><a href="screenshots/admin-overview.png"><img src="screenshots/admin-overview.png" alt="Mini Apps administration overview" width="49%"></a> <a href="screenshots/moderation.png"><img src="screenshots/moderation.png" alt="Review queue with a synthetic app awaiting publication" width="49%"></a></p>

<sub>Admin workspace and moderation queue · select a frame to enlarge.</sub>

<img src="screenshots/docs-overview.png" alt="Developer wiki showing onboarding and topic navigation" width="100%">

<sub>Developer wiki · setup, runtime, permissions, and publication.</sub>

## Technology stack

| Layer | Technologies | What they do |
| :--- | :--- | :--- |
| Web UI | **TypeScript, React, Next.js** | Catalog, developer console, admin screens, and documentation. |
| Backend | **NestJS, Prisma, PostgreSQL** | Runtime APIs, app versions, moderation and feedback records. |
| Infrastructure | **Redis, S3-compatible storage** | Caching and app bundle or media storage. |
| Runtime | **Sandboxed iframe** | Runs an embedded app within the host portal. |

[Open IT.Team Mini Apps (IT.Team sign-in required)](https://itmoscow.educom.ru/itteam/app/mini-apps)

[Companion case: IT.Team Mini Apps SDK →](../itteam-miniapps-sdk)

<sub>Team project. The history describes my contribution; screenshots use local demo data.</sub>
