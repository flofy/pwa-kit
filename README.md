# @flofy/pwa-kit

Shared, framework-agnostic TypeScript utilities for the browser-facing parts of a Progressive Web App (PWA).

The kit provides small controllers for installation, service-worker update state/checks, and native sharing. It deliberately leaves service-worker registration, caching strategy, update activation/reload, and application UI to each app.

## What is included today

| Capability | API | Responsibility |
| --- | --- | --- |
| Install prompt and display mode | `createInstallController()` | Captures Chromium's install prompt, reports install/display-mode state, and exposes an explicit prompt action |
| Update UI state | `createUpdateController()` | Tracks `idle`, `available`, `applying`, and `error` states; the app supplies the apply callback |
| Check for worker updates | `checkForServiceWorkerUpdate(registration)` | Checks a registration and reports `available`, `none`, `unsupported`, `timeout`, or `error` without applying/reloading |
| Share app details | `shareApp(options)` | Uses Web Share when available and falls back to copying the URL |

The package is framework-agnostic: its controllers expose snapshots and subscriptions, so React, Svelte, Vue, or vanilla applications can connect them to their own reactive state.

> **Not included yet:** ready-made visual React/Svelte components, framework adapters/hooks, a service-worker registration plugin, a manifest generator, or a cache/offline strategy. Those remain app-owned today. See the roadmap below.

## Installation

The package is currently consumed directly from GitHub at a pinned commit (there is no published npm release yet):

```sh
pnpm add github:flofy/pwa-kit#d4b19ce9686b4af65fdaed13a2deb31f74067b59
```

Pin the dependency to a commit or release tag rather than `main`, so builds remain reproducible.

## Quick start

### Installation prompt

Create the controller in the application entry module, before mounting the UI. This ensures the `beforeinstallprompt` event is not missed.

```ts
// src/pwa.ts
import { createInstallController } from '@flofy/pwa-kit';

export const installController = createInstallController();
```

The UI can subscribe to its snapshot and request installation from a user gesture:

```ts
const unsubscribe = installController.subscribe((snapshot) => {
  // snapshot.canPromptInstall
  // snapshot.isInstalled
  // snapshot.displayMode
});

const choice = await installController.promptInstall();
// choice: { outcome: 'accepted' | 'dismissed', platform: string } | null

// When the app is permanently torn down:
unsubscribe();
installController.destroy();
```

A missing prompt is normal on browsers that do not expose `beforeinstallprompt`. iOS Safari uses a manual **Share → Add to Home Screen** flow; the app should provide platform-appropriate instructions rather than treating the missing prompt as an error.

### Service-worker update lifecycle

The kit does not register a worker or decide when it is safe to reload. Keep using the app's chosen registration mechanism (for example `vite-plugin-pwa`, Workbox, or a custom worker):

```ts
import {
  checkForServiceWorkerUpdate,
  createUpdateController,
} from '@flofy/pwa-kit';

export const updateController = createUpdateController();

const registration = await navigator.serviceWorker.getRegistration();
const result = await checkForServiceWorkerUpdate(registration);

if (result.status === 'available') {
  updateController.notifyUpdateAvailable();
}

// Call this only after the user chooses to update.
// updateSW(true) is supplied by the app's worker integration.
await updateController.applyUpdate(() => updateSW(true));
// The app decides whether/when to reload.
```

The update check defaults to a 10-second timeout and accepts `{ timeoutMs }` as an optional second argument. It does not activate a waiting worker or reload the document.

### Sharing

```ts
import { shareApp } from '@flofy/pwa-kit';

const result = await shareApp({
  title: 'My app',
  text: 'Take a look!',
  url: window.location.href,
});
// 'shared' | 'copied' | 'cancelled' | 'unavailable'
```

## Existing integrations

The kit is already used by several Flofy applications:

| App | Current usage |
| --- | --- |
| [Astra Duel](https://github.com/flofy/astra-duel) | Install controller, update state/check helpers, and native sharing |
| [Duality Olaf](https://github.com/flofy/duality-olaf) | Service-worker update checks alongside its existing Vite PWA registration |
| [Sixth Senses](https://github.com/flofy/sixth-sences) | Install controller, update state/check helpers, and native sharing |

Other apps may still have local implementations. See [the integration guide](docs/integration-guide.md) for the adoption inventory and migration constraints. Integrate incrementally: preserve existing UX, Capacitor/native guards, worker scope, cache ownership, and user-confirmed update behavior.

## Design boundaries

- **Create controllers early.** In particular, instantiate the install controller at module/bootstrap time.
- **The app owns the worker.** Registration, scope, caching, offline fallback, update activation, and reload policy are app-specific.
- **The app owns the UI.** The kit returns state and actions; it does not impose a menu, banner, dialog, styling system, or framework.
- **Keep cache names scoped.** Cache Storage is shared by apps on the same origin. A worker must only remove caches that belong to its own app.
- **Treat platform differences as normal.** `beforeinstallprompt` is Chromium-specific; iOS manual installation remains an app-level UX concern.
- **Keep updates user-controlled.** Checking for an update and applying it are separate operations.

## Roadmap

Potential next step: add a separate, optional UI layer on top of this core. Keep `@flofy/pwa-kit` small and framework-neutral, and explore a companion component package with accessible, composable install/update/share controls.

A Storybook would be useful for documenting and testing those visual states across browsers and responsive layouts. It should be introduced with the first real UI components, not as a dependency of the framework-agnostic core. The first UI package should focus on headless primitives or thin React/Svelte adapters and allow apps to retain their own menu structure, copy, and design system.

## Development

Requirements: Node.js 24+ and pnpm.

```sh
pnpm install
pnpm test
pnpm typecheck
pnpm build
```

See:
- [Architecture and design constraints](docs/architecture.md)
- [Integration guide and app inventory](docs/integration-guide.md)
- [Reusable application workflows](docs/reusable-application-workflows.md)
- [Reusable Android workflow](docs/reusable-android-workflow.md)
