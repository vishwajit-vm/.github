<a href="https://strutvane-docs.vercel.app/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img src="assets/hero-light.svg" width="100%" alt="Strutvane: the TypeScript framework for business apps. Open source, MIT.">
  </picture>
</a>

<p align="center">
  <a href="https://strutvane-docs.vercel.app/"><b>Documentation</b></a> &nbsp;·&nbsp;
  <a href="https://strutvane-docs.vercel.app/docs/latest/installation/"><b>Get started</b></a> &nbsp;·&nbsp;
  <a href="https://strutvane-docs.vercel.app/docs/latest/releases/"><b>Releases</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/vishwajit-vm/strutvane/blob/main/CONTRIBUTING.md"><b>Contributing</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/vishwajit-vm/strutvane/security/policy"><b>Security</b></a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@strutvane/framework"><img alt="framework on npm" src="https://img.shields.io/npm/v/@strutvane/framework?label=framework&labelColor=15130f&color=ffe07a&style=flat-square"></a>
  <a href="https://www.npmjs.com/package/create-strutvane"><img alt="create-strutvane on npm" src="https://img.shields.io/npm/v/create-strutvane?label=create-strutvane&labelColor=15130f&color=a6ebcf&style=flat-square"></a>
  <a href="https://github.com/vishwajit-vm/strutvane/blob/main/LICENSE"><img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-c9b8ff?labelColor=15130f&style=flat-square"></a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/section-start-dark.svg">
  <img src="assets/section-start-light.svg" width="100%" alt="Start in a minute">
</picture>

**1 · Create your app** &nbsp;<sub>a few questions, then everything is set up</sub>

```bash
npm create strutvane@latest my-app
```

**2 · Run it** &nbsp;<sub>the API and the admin, on one port</sub>

```bash
cd my-app && npm run dev
```

**3 · Add a table** &nbsp;<sub>with sample data to try it</sub>

```bash
node strut make:migration create_posts_table --seeder
```

**4 · Build it** &nbsp;<sub>the table, its API, its admin screen and a menu entry</sub>

```bash
node strut migrate
```

<sub>Every file it writes is yours to read and change. <a href="https://strutvane-docs.vercel.app/docs/latest/introduction/">Read the guide →</a></sub>

<br>

<p align="center">
  <a href="https://github.com/vishwajit-vm/strutvane-framework"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-framework-dark.svg"><img src="assets/card-framework-light.svg" width="49%" alt="Framework: routing, models and migrations, the generated API, queues, mail, cache and the node strut command line."></picture></a>
  <a href="https://github.com/vishwajit-vm/strutvane-auth"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-auth-dark.svg"><img src="assets/card-auth-light.svg" width="49%" alt="Auth: sign-in, passkeys, two-factor, API tokens, roles and teams."></picture></a>
  <a href="https://github.com/vishwajit-vm/strutvane-ui"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-ui-dark.svg"><img src="assets/card-ui-light.svg" width="49%" alt="UI: the admin screens, built from your tables."></picture></a>
  <a href="https://github.com/vishwajit-vm/strutvane-design-crisp"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-designs-dark.svg"><img src="assets/card-designs-light.svg" width="49%" alt="Designs: the look of the admin, Crisp or Vivid."></picture></a>
  <a href="https://github.com/vishwajit-vm/create-strutvane"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-installer-dark.svg"><img src="assets/card-installer-light.svg" width="49%" alt="Installer: npm create strutvane sets up a ready app."></picture></a>
  <a href="https://strutvane-docs.vercel.app/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-docs-dark.svg"><img src="assets/card-docs-light.svg" width="49%" alt="Docs: friendly guides for every version."></picture></a>
</p>

<p align="center">
  <b>Add-ons</b>, one command each (<code>node strut add &lt;name&gt;</code>): activity log · backups · comments · dashboards · feature flags · health checks · inspector · mail templates · media library · notifications · OAuth server · PDFs · privacy · search · settings · social login · tags · webhooks · and more<br>
  <a href="https://strutvane-docs.vercel.app/docs/latest/packages/catalogue/"><b>See the catalogue →</b></a>
</p>

<details>
<summary><b>All packages on npm</b> (34)</summary>

**Core**

| Package | What it is | Repository |
|---|---|---|
| [`@strutvane/framework`](https://www.npmjs.com/package/@strutvane/framework) | The backend & database core of Strutvane | [strutvane-framework](https://github.com/vishwajit-vm/strutvane-framework) |
| [`@strutvane/auth`](https://www.npmjs.com/package/@strutvane/auth) | Enterprise authentication and authorization for TypeScript apps | [strutvane-auth](https://github.com/vishwajit-vm/strutvane-auth) |
| [`@strutvane/ui`](https://www.npmjs.com/package/@strutvane/ui) | Metadata-driven frontend for Strutvane and any OpenAPI backend | [strutvane-ui](https://github.com/vishwajit-vm/strutvane-ui) |
| [`create-strutvane`](https://www.npmjs.com/package/create-strutvane) | Start a new Strutvane project in one command | [create-strutvane](https://github.com/vishwajit-vm/create-strutvane) |
| [`strutvane`](https://www.npmjs.com/package/strutvane) | npx strutvane: runs node strut inside a project, points you to npm create strutvane outside one | [strutvane-npx](https://github.com/vishwajit-vm/strutvane-npx) |
| [`@strutvane/design-strata`](https://www.npmjs.com/package/@strutvane/design-strata) | Strata: the official Strutvane design (bold, clear, layered paper and ink) | [strutvane-design-strata](https://github.com/vishwajit-vm/strutvane-design-strata) |
| [`@strutvane/design-crisp`](https://www.npmjs.com/package/@strutvane/design-crisp) | Crisp: the default Strutvane admin design (clean, minimal, business-first) | [strutvane-design-crisp](https://github.com/vishwajit-vm/strutvane-design-crisp) |
| [`@strutvane/design-vivid`](https://www.npmjs.com/package/@strutvane/design-vivid) | Vivid: colourful, modern Strutvane admin design | [strutvane-design-vivid](https://github.com/vishwajit-vm/strutvane-design-vivid) |

**Add-ons** (`node strut add <name>`)

| Package | What it is | Repository |
|---|---|---|
| [`@strutvane/activity-log`](https://www.npmjs.com/package/@strutvane/activity-log) | Per-record change history and an activity feed for Strutvane apps, like spatie/laravel-activitylog | [strutvane-activity-log](https://github.com/vishwajit-vm/strutvane-activity-log) |
| [`@strutvane/agent-tools`](https://www.npmjs.com/package/@strutvane/agent-tools) | Help AI coding assistants work on a Strutvane app | [strutvane-agent-tools](https://github.com/vishwajit-vm/strutvane-agent-tools) |
| [`@strutvane/api-explorer`](https://www.npmjs.com/package/@strutvane/api-explorer) | An interactive API explorer for Strutvane apps | [strutvane-api-explorer](https://github.com/vishwajit-vm/strutvane-api-explorer) |
| [`@strutvane/backup`](https://www.npmjs.com/package/@strutvane/backup) | Encrypted database and storage backups for a Strutvane app, with retention, verification and restore drills (in the spirit of spatie/laravel-backup) | [strutvane-backup](https://github.com/vishwajit-vm/strutvane-backup) |
| [`@strutvane/charts`](https://www.npmjs.com/package/@strutvane/charts) | Chart and KPI widgets suggested from your models | [strutvane-charts](https://github.com/vishwajit-vm/strutvane-charts) |
| [`@strutvane/comments`](https://www.npmjs.com/package/@strutvane/comments) | Threaded comments, @mentions and reactions on any record of a Strutvane app | [strutvane-comments](https://github.com/vishwajit-vm/strutvane-comments) |
| [`@strutvane/dashboards`](https://www.npmjs.com/package/@strutvane/dashboards) | Admin dashboards for Strutvane apps | [strutvane-dashboards](https://github.com/vishwajit-vm/strutvane-dashboards) |
| [`@strutvane/feature-flags`](https://www.npmjs.com/package/@strutvane/feature-flags) | Typed feature flags for Strutvane apps, like Laravel Pennant | [strutvane-feature-flags](https://github.com/vishwajit-vm/strutvane-feature-flags) |
| [`@strutvane/health`](https://www.npmjs.com/package/@strutvane/health) | Scheduled health checks, history and alerts | [strutvane-health](https://github.com/vishwajit-vm/strutvane-health) |
| [`@strutvane/import-export`](https://www.npmjs.com/package/@strutvane/import-export) | CSV and Excel import/export for any model | [strutvane-import-export](https://github.com/vishwajit-vm/strutvane-import-export) |
| [`@strutvane/inspector`](https://www.npmjs.com/package/@strutvane/inspector) | A request inspector for Strutvane apps, like Laravel Telescope | [strutvane-inspector](https://github.com/vishwajit-vm/strutvane-inspector) |
| [`@strutvane/log-viewer`](https://www.npmjs.com/package/@strutvane/log-viewer) | A log viewer for Strutvane apps | [strutvane-log-viewer](https://github.com/vishwajit-vm/strutvane-log-viewer) |
| [`@strutvane/mail-templates`](https://www.npmjs.com/package/@strutvane/mail-templates) | Editable, per-tenant transactional mail templates for Strutvane apps, like spatie/laravel-database-mail-templates | [strutvane-mail-templates](https://github.com/vishwajit-vm/strutvane-mail-templates) |
| [`@strutvane/media-library`](https://www.npmjs.com/package/@strutvane/media-library) | Media attached to any record for Strutvane apps, like spatie/laravel-medialibrary | [strutvane-media-library](https://github.com/vishwajit-vm/strutvane-media-library) |
| [`@strutvane/notification-channels`](https://www.npmjs.com/package/@strutvane/notification-channels) | Slack, Microsoft Teams, SMS and web push channels for Strutvane notifications, with a per-user preference centre (opt-in/out per type and channel, quiet hours), SSRF-guarded delivery and per-channel rate limits | [strutvane-notification-channels](https://github.com/vishwajit-vm/strutvane-notification-channels) |
| [`@strutvane/oauth-server`](https://www.npmjs.com/package/@strutvane/oauth-server) | An OAuth 2.1 authorization server for Strutvane apps (the Laravel Passport equivalent) | [strutvane-oauth-server](https://github.com/vishwajit-vm/strutvane-oauth-server) |
| [`@strutvane/observability`](https://www.npmjs.com/package/@strutvane/observability) | OpenTelemetry for Strutvane apps | [strutvane-observability](https://github.com/vishwajit-vm/strutvane-observability) |
| [`@strutvane/pdf`](https://www.npmjs.com/package/@strutvane/pdf) | PDFs (invoices, reports) from React templates for Strutvane apps | [strutvane-pdf](https://github.com/vishwajit-vm/strutvane-pdf) |
| [`@strutvane/privacy`](https://www.npmjs.com/package/@strutvane/privacy) | GDPR tools for a Strutvane app | [strutvane-privacy](https://github.com/vishwajit-vm/strutvane-privacy) |
| [`@strutvane/queue-dashboard`](https://www.npmjs.com/package/@strutvane/queue-dashboard) | Watch jobs, retries, failures and schedules | [strutvane-queue-dashboard](https://github.com/vishwajit-vm/strutvane-queue-dashboard) |
| [`@strutvane/redis`](https://www.npmjs.com/package/@strutvane/redis) | Redis/Valkey for cache, queue, locks and sessions | [strutvane-redis](https://github.com/vishwajit-vm/strutvane-redis) |
| [`@strutvane/search`](https://www.npmjs.com/package/@strutvane/search) | Meilisearch or Typesense search across your models | [strutvane-search](https://github.com/vishwajit-vm/strutvane-search) |
| [`@strutvane/settings`](https://www.npmjs.com/package/@strutvane/settings) | Typed, database-backed settings for Strutvane apps, like spatie/laravel-settings | [strutvane-settings](https://github.com/vishwajit-vm/strutvane-settings) |
| [`@strutvane/social-login`](https://www.npmjs.com/package/@strutvane/social-login) | Sign in with Google, Microsoft, GitHub and Apple | [strutvane-social-login](https://github.com/vishwajit-vm/strutvane-social-login) |
| [`@strutvane/tags`](https://www.npmjs.com/package/@strutvane/tags) | Tenant-scoped, typed tags on any model for Strutvane apps, like spatie/laravel-tags | [strutvane-tags](https://github.com/vishwajit-vm/strutvane-tags) |
| [`@strutvane/webhooks`](https://www.npmjs.com/package/@strutvane/webhooks) | Signed outgoing webhooks for Strutvane apps (Standard Webhooks) | [strutvane-webhooks](https://github.com/vishwajit-vm/strutvane-webhooks) |

</details>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/principles-dark.svg">
  <img src="assets/principles-light.svg" width="100%" alt="How we build: secure by default; tested on Linux, Windows and macOS; generated code is yours to own; open source under the MIT licence.">
</picture>

<p align="center"><sub>Built by <a href="https://github.com/vishwajitvm">Vishwajit VM</a> · Found a security issue? Report it privately through the <a href="https://github.com/vishwajit-vm/strutvane/security/policy">security policy</a>.</sub></p>
