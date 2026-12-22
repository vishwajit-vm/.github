<a href="https://strutvane-docs.vercel.app/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img src="assets/hero-light.svg" width="100%" alt="Strutvane: the TypeScript framework for business web apps. Write a migration; get the API, the admin screens and sign-in, as code you own.">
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
  <a href="https://www.npmjs.com/package/create-strutvane"><img alt="create-strutvane on npm" src="https://img.shields.io/npm/v/create-strutvane?label=create-strutvane&labelColor=15130f&color=b8f0d6&style=flat-square"></a>
  <a href="https://github.com/vishwajit-vm/strutvane/blob/main/LICENSE"><img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-bde3ff?labelColor=15130f&style=flat-square"></a>
</p>

## Start in a minute

```bash
npm create strutvane@latest my-app   # asks a few questions, sets everything up
cd my-app && npm run dev             # the API and the admin, on one port

node strut make:migration create_posts_table --seeder
node strut migrate                   # the table, its API, its admin screen and a menu entry
```

Every file it writes is yours to read and change. [Read the guide →](https://strutvane-docs.vercel.app/docs/latest/introduction/)

## The core

| | Package | What it gives you |
|---|---|---|
| 🧱 | [**strutvane-framework**](https://github.com/vishwajit-vm/strutvane-framework) · `@strutvane/framework` | Routing, models and migrations, the generated API, queues, mail, cache and the `node strut` command line |
| 🔐 | [**strutvane-auth**](https://github.com/vishwajit-vm/strutvane-auth) · `@strutvane/auth` | Sign-in, passkeys, two-factor, API tokens, roles and teams |
| 🖥️ | [**strutvane-ui**](https://github.com/vishwajit-vm/strutvane-ui) · `@strutvane/ui` | The admin screens, built from your tables |
| 🎨 | [**design-crisp**](https://github.com/vishwajit-vm/strutvane-design-crisp) · [**design-vivid**](https://github.com/vishwajit-vm/strutvane-design-vivid) | The look of the admin: pick one, change it any time |
| 🚀 | [**create-strutvane**](https://github.com/vishwajit-vm/create-strutvane) · `npm create strutvane` | The installer |
| 📖 | [**strutvane-docs**](https://github.com/vishwajit-vm/strutvane-docs) | The documentation site |

**Add-ons** install with one command, `node strut add <name>`: Redis, health checks, social login, search, charts, import and export, the log viewer, the queue dashboard, the inspector, dashboards and observability. [See the catalogue →](https://strutvane-docs.vercel.app/docs/latest/packages/catalogue/)

## How we build

- **Secure by default.** Access is denied until a policy allows it, and every package is security-reviewed before release.
- **Tested before it ships.** Every release passes its tests on Linux, Windows and macOS.
- **Yours to own.** Generated code is plain TypeScript in your app, not hidden behind the framework.
- **Open.** MIT-licensed, decisions recorded in the open in [the hub](https://github.com/vishwajit-vm/strutvane).

<sub>Strutvane is built by <a href="https://github.com/vishwajitvm">Vishwajit VM</a>. Found a security issue? Please report it privately through the <a href="https://github.com/vishwajit-vm/strutvane/security/policy">security policy</a>, not in a public issue.</sub>
