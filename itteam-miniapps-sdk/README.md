[← Selected work](../)

<p><sub>DEVELOPER TOOLING · IT.TEAM</sub></p>

# IT.Team Mini Apps SDK

I expanded the client SDK and host bridge so embedded apps could use IT.Team capabilities without implementing the portal’s messaging protocol themselves.

[Development history](#development-history) · [Implemented functionality](#implemented-functionality) · [Design](#design) · [Technology stack](#technology-stack)

<img src="screenshots/permissions.png" alt="IT.Team developer wiki explaining SDK permission scopes" width="100%">

<sub>Permission reference · what each scope gives an embedded app.</sub>

---

## Development history

The SDK grew out of the first embedded-app integration. I moved more of the host communication into the client library, added React bindings alongside the plain HTML build, and documented how developers could install, initialize, and debug it.

## Implemented functionality

- **Initialization and host state.** Apps can initialize the bridge and read or subscribe to supported platform, theme, and viewport state.
- **Permissions and capabilities.** The SDK gives apps a documented way to request scoped host capabilities.
- **State, storage, and host UI.** The client exposes supported persistence and host UI actions without requiring app authors to implement transport messages.
- **Two integration paths.** The browser bundle targets plain HTML; typed module exports and React bindings support bundled projects.

## Design

One API vocabulary covers plain HTML and React. The documentation follows the path developers take: start an app, request permissions, debug, and prepare a release. The permission reference separates each scope’s name from the capability it unlocks.

<img src="screenshots/getting-started.png" alt="Developer wiki showing onboarding before the SDK reference" width="100%">

<sub>Onboarding guide · structured alongside the SDK reference and publishing docs.</sub>

## Technology stack

| Layer | Technologies | What they do |
| :--- | :--- | :--- |
| SDK and typings | **TypeScript** | Typed API, shared contracts, and declarations. |
| Framework binding | **React, Vite integration** | Hooks and bindings for app teams using a bundler. |
| Distribution | **ESM, CommonJS, browser bundle, CSS** | Separate entry points for bundled and plain HTML apps. |
| Transport | **Iframe messaging** | Connects the embedded app and the IT.Team host. |

[Open the developer wiki (IT.Team sign-in required)](https://itmoscow.educom.ru/itteam/app/mini-apps/developer/docs)

[Companion case: IT.Team Mini Apps platform →](../itteam-miniapps)
