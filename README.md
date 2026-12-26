# Hi, I'm pvtarget-glitch

I build **self-hosted** web platforms, Discord bots, network utilities, and a visual CMS.
My **security-first** approach starts with who can access a secret and where a request can go.
For me, **zero bloat** means running a tool in the browser whenever it can do the job locally.

## Project Showcase

### Discord & Gaming

| Project | Description | Tech Stack |
| --- | --- | --- |
| [mmo-raid-tracker](https://github.com/pvtarget-glitch/mmo-raid-tracker) | Run MMORPG raids from Discord and a self-hosted web dashboard. A six-step wizard connects the bot. Schedule raids, customize boss profiles, and track live timers, attendance, and DKP. | TypeScript, NestJS, Vue 3, PostgreSQL, Redis, Docker |
| [Discord-Bot-Builder](https://github.com/pvtarget-glitch/Discord-Bot-Builder) | Build self-hosted Discord bots with no-code and low-code flows. Test button and menu branches in a sandbox. AES-256-GCM protects credentials, and outbound request checks guard against SSRF. | TypeScript, NestJS, Vue 3, Vue Flow, PostgreSQL, Redis, Docker |

<!-- | [repo-name](https://github.com/pvtarget-glitch/repo-name) | Description | Stack | -->

### Web Platforms & Publishing

| Project | Description | Tech Stack |
| --- | --- | --- |
| [PulseFlow](https://github.com/pvtarget-glitch/PulseFlow) | Route webhooks and process media through a distributed gateway with Keycloak SSO. Follow jobs over REST or WebSocket. | TypeScript, NestJS, Keycloak, Docker |
| [Bazaltix-CMS](https://github.com/pvtarget-glitch/Bazaltix-CMS) | Build service sites, company pages, and product catalogs with visual blocks, themes, and drafts. SQLite keeps the entire database in one file. | PHP 8.2+, SQLite |

<!-- | [repo-name](https://github.com/pvtarget-glitch/repo-name) | Description | Stack | -->

### Browser & Developer Tools

| Project | Description | Tech Stack |
| --- | --- | --- |
| [AdsFreeTools](https://github.com/pvtarget-glitch/AdsFreeTools) | Format data, convert files, and generate QR codes with 87 browser tools. Install the PWA for offline use or self-host with Docker. No ads or trackers. | Vue 3, Vite, PWA, Docker |
| [AdsFreeToolsPlus](https://github.com/pvtarget-glitch/AdsFreeToolsPlus) | Extend the same toolbox to 91 tools with server-side media downloads, FFmpeg conversion, network and TLS checks, and web-to-Markdown conversion. | Vue 3, Python, FastAPI, FFmpeg, Docker |

<!-- | [repo-name](https://github.com/pvtarget-glitch/repo-name) | Description | Stack | -->

### Networking & Privacy

| Project | Description | Tech Stack |
| --- | --- | --- |
| [tg-ws-proxy-android](https://github.com/pvtarget-glitch/tg-ws-proxy-android) | Run a local MTProto proxy on Android. Connect Telegram over WebSockets directly or through Cloudflare, with an optional personal Worker. | Rust, Kotlin, Android |
| [tg-ws-proxy](https://github.com/pvtarget-glitch/tg-ws-proxy) | Bridge Telegram Desktop traffic to WebSockets through a local MTProto proxy on restricted networks. Fork of Flowseal/tg-ws-proxy. | Python, Docker |
| [csqtt-clients](https://github.com/pvtarget-glitch/csqtt-clients) | CSQTT clients for Linux, macOS, Windows, and Keenetic routers. Fork of amurcanov/csqtt. VK Calls connectivity remains unverified. | Rust, Tauri, Vue 3 |

<!-- | [repo-name](https://github.com/pvtarget-glitch/repo-name) | Description | Stack | -->

## Tech Stack & Infrastructure

**Languages & Backend**

![TypeScript](https://img.shields.io/badge/TypeScript-252D38?style=flat-square&logo=typescript&logoColor=CBD5E1)
![Node.js](https://img.shields.io/badge/Node.js-252D38?style=flat-square&logo=nodedotjs&logoColor=CBD5E1)
![NestJS](https://img.shields.io/badge/NestJS-252D38?style=flat-square&logo=nestjs&logoColor=CBD5E1)
![Python](https://img.shields.io/badge/Python-252D38?style=flat-square&logo=python&logoColor=CBD5E1)
![Rust](https://img.shields.io/badge/Rust-252D38?style=flat-square&logo=rust&logoColor=CBD5E1)
![PHP](https://img.shields.io/badge/PHP-252D38?style=flat-square&logo=php&logoColor=CBD5E1)

**Frontend**

![Vue 3](https://img.shields.io/badge/Vue%203-252D38?style=flat-square&logo=vuedotjs&logoColor=CBD5E1)
![Vite](https://img.shields.io/badge/Vite-252D38?style=flat-square&logo=vite&logoColor=CBD5E1)
![PWA](https://img.shields.io/badge/PWA-252D38?style=flat-square&logo=pwa&logoColor=CBD5E1)

**Databases & DevOps**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-252D38?style=flat-square&logo=postgresql&logoColor=CBD5E1)
![Redis](https://img.shields.io/badge/Redis-252D38?style=flat-square&logo=redis&logoColor=CBD5E1)
![SQLite](https://img.shields.io/badge/SQLite-252D38?style=flat-square&logo=sqlite&logoColor=CBD5E1)
![Docker](https://img.shields.io/badge/Docker-252D38?style=flat-square&logo=docker&logoColor=CBD5E1)
![Linux](https://img.shields.io/badge/Linux-252D38?style=flat-square&logo=linux&logoColor=CBD5E1)
![Nginx](https://img.shields.io/badge/Nginx-252D38?style=flat-square&logo=nginx&logoColor=CBD5E1)
![Caddy](https://img.shields.io/badge/Caddy-252D38?style=flat-square)

## Engineering Principles

- Encrypt stored credentials and keep master keys on the host, separate from application data.
- Run application containers as non-root users and grant only the permissions they need.
- Leave out tracking scripts and process user files locally whenever possible.
- Keep core workflows independent of optional SaaS integrations.

## GitHub Stats

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats-fast.vercel.app/api?username=pvtarget-glitch&amp;bg_color=00000000&amp;hide_border=true&amp;title_color=946000&amp;text_color=334155&amp;icon_color=946000&amp;show_icons=true">
  <img height="155" alt="GitHub activity for pvtarget-glitch" src="https://github-readme-stats-fast.vercel.app/api?username=pvtarget-glitch&amp;bg_color=00000000&amp;hide_border=true&amp;title_color=eab308&amp;text_color=c3ccdc&amp;icon_color=eab308&amp;show_icons=true">
</picture>
<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=pvtarget-glitch&amp;bg_color=00000000&amp;hide_border=true&amp;title_color=946000&amp;text_color=334155&amp;icon_color=946000&amp;layout=compact">
  <img height="155" alt="Most used languages in public repositories" src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=pvtarget-glitch&amp;bg_color=00000000&amp;hide_border=true&amp;title_color=eab308&amp;text_color=c3ccdc&amp;icon_color=eab308&amp;layout=compact">
</picture>
