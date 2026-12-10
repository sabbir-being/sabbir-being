<div align="center">

<a href="https://realsabbir.dev">
  <picture>
    <source media="(max-width: 500px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/banner-mobile-dark.svg">
    <source media="(max-width: 500px) and (prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/banner-mobile-light.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/banner-light.svg">
    <img alt="Md. Sabbir Howlader, Full-Stack Engineer" width="100%" src="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/banner-dark.svg">
  </picture>
</a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=640&height=42&lines=Identity+%26+device+trust;Immutable+Linux+workstations;Hand-written+Go+WebSocket+servers;Multi-tenant+SaaS+platforms">
  <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&pause=1200&color=0969DA&center=true&vCenter=true&width=640&height=42&lines=Identity+%26+device+trust;Immutable+Linux+workstations;Hand-written+Go+WebSocket+servers;Multi-tenant+SaaS+platforms">
  <img alt="Identity &amp; device trust · Immutable Linux workstations · Hand-written Go WebSocket servers · Multi-tenant SaaS platforms" src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=640&height=42&lines=Identity+%26+device+trust;Immutable+Linux+workstations;Hand-written+Go+WebSocket+servers;Multi-tenant+SaaS+platforms">
</picture>

<a href="https://realsabbir.dev"><img alt="realsabbir.dev" src="https://img.shields.io/badge/realsabbir.dev-58A6FF?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=0D1117"></a>
<a href="mailto:being.sabbirhowlader@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0D1117"></a>
<a href="https://www.linkedin.com/in/sabbirbeing"><img alt="LinkedIn" src="https://custom-icon-badges.demolab.com/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0D1117"></a>
<a href="https://x.com/sabbir_being_"><img alt="X" src="https://img.shields.io/badge/X-1D9BF0?style=for-the-badge&logo=x&logoColor=white&labelColor=0D1117"></a>

</div>

## About

Full-stack engineer from Bangladesh. I build the internal platforms a company actually runs on, then
keep going past the browser into desktop clients, device identity and the operating system underneath.

- **Engineering at NeXbit LTD.** Multi-tenant internal platforms: finance, lead, HR and POS systems
- **Currently deep in** identity and device trust: device keypairs, OTP unlock, challenge/response SSO

## Stack

<div align="center">

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=ts,nextjs,react,tailwind,go,nodejs,postgres,prisma,electron,linux,python&theme=light">
  <img alt="TypeScript, Next.js, React, Tailwind, Go, Node.js, Postgres, Prisma, Electron, Linux, Python" src="https://skillicons.dev/icons?i=ts,nextjs,react,tailwind,go,nodejs,postgres,prisma,electron,linux,python&theme=dark">
</picture>

</div>

## Open Source

### CrxTrace
Error tracking that understands Manifest V3. Events survive service-worker death, content-script
errors group by host, and `track()` names the task that died. These are the failure modes MV3 introduced and
general-purpose trackers were never built for.

`TypeScript` · zero runtime dependencies · `MIT` · [Docs →](https://crxtrace.dev) · [Repo →](https://github.com/sabbir-being/crxtrace) · [![crxtrace on npm](https://img.shields.io/npm/v/crxtrace?style=flat-square&label=npm&color=58A6FF&labelColor=0D1117)](https://www.npmjs.com/package/crxtrace)

### bd-commerce
Typed clients for the infrastructure Bangladeshi e-commerce actually runs on: Steadfast, Pathao and
RedX for delivery, bKash and Nagad for payment. Every shop writes these five integrations and most
repeat the same expensive mistakes: unsettled delivery statuses treated as final, payments marked paid
on a redirect that never executed, a retry that ships the parcel twice. This is one careful
implementation with those designed out.

`TypeScript` · zero runtime dependencies · `MIT` · [Repo →](https://github.com/sabbir-being/bd-commerce) · [![bd-commerce on npm](https://img.shields.io/npm/v/bd-commerce?style=flat-square&label=npm&color=58A6FF&labelColor=0D1117)](https://www.npmjs.com/package/bd-commerce)

## Selected Work

### NeX OS
An immutable, centrally-managed workstation operating system. A normal daily-use machine that happens
to be encrypted and tamper-evident: `/usr` mounted read-only so nothing can modify the OS at runtime,
users are not administrators, and a whole fleet updates from one signed image.

`Linux` · `Immutable images` · `Fleet management` · *private* · [Install guide →](https://github.com/sabbir-being/nexos-install)

### Enterprise Browser
An enterprise-first browser and identity platform. The Electron client stays locked at launch until
organizational OTP unlock; a device keypair is generated on first run and held in the OS keychain,
then registered for challenge/response login and SSO into internal apps. Paired with an identity
server and an HR/IT admin panel for devices, policies, approvals and audit. 19 signed releases so far,
on an auto-update channel serving an installed fleet.

`Electron` · `Next.js` · `Prisma` · `TypeScript` · *private* · [Signed installers →](https://github.com/sabbir-being/enterprise-browser-releases)

### FinLedger v2
Multi-tenant financial ledger SaaS. One user belongs to many organizations and switches between them;
accounts, invoices, expenses and monthly carry-forward are isolated per tenant, with Owner / Admin /
Accountant / Viewer permissions resolved per membership rather than per account.

`Next.js 16` · `React 19` · `Prisma 7` · `Neon Postgres` · `Auth.js v5` · [Live →](https://financial-ledger-v2.vercel.app)

### Seylo
Private-by-design messaging: end-to-end encrypted, with messages that delete themselves and inference
that runs on the device instead of a server. A Next.js client on a hand-written Go server: WebSockets,
JWT auth, Web Push, and `web-llm` in the browser.

`Next.js` · `Go` · `Postgres (pgx)` · `shadcn/ui` · [Live →](https://seylo.realsabbir.dev)

### TxnGuard
Transaction tracker for Bangladeshi mobile-banking agents (bKash / Nagad / Rocket / Upay). Shopkeepers
record who transacted with which ID, attach photo proof, flag suspicious entries and spot repeat
numbers at a glance, a practical guard against fraud and off-book transfers.

`Next.js 15` · `Prisma` · `Neon Postgres` · `Tailwind` · [Live →](https://txnguard.vercel.app)

**Also:** [Domain Guard](https://github.com/sabbir-being/domain-guard), a Next.js admin panel for domain
allowlisting with one-click approve, recorded denials and an audit trail · [DevPulse](https://github.com/sabbir-being/l2-assignment-2-devpulse),
an issue-tracker API with JWT auth and role-based filtering ([API →](https://devpulse-gamma-nine.vercel.app))

## GitHub in Numbers

<div align="center">

<picture>
  <source media="(max-width: 500px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/card-streak-mobile-dark.svg">
  <source media="(max-width: 500px) and (prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/card-streak-mobile-light.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/card-streak-light.svg">
  <img alt="Contribution streak: total contributions, current streak, longest streak" width="98%" src="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/card-streak-dark.svg">
</picture>
<picture>
  <source media="(max-width: 500px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/card-languages-mobile-dark.svg">
  <source media="(max-width: 500px) and (prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/card-languages-mobile-light.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/card-languages-light.svg">
  <img alt="Language breakdown by bytes of code across every repository, public and private" width="98%" src="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/card-languages-dark.svg">
</picture>
<picture>
  <source media="(max-width: 500px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/card-numbers-mobile-dark.svg">
  <source media="(max-width: 500px) and (prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/card-numbers-mobile-light.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/card-numbers-light.svg">
  <img alt="Headline totals: commits all time, share in private repos, repository counts, top language share" width="98%" src="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/card-numbers-dark.svg">
</picture>
<picture>
  <source media="(max-width: 500px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/card-commits-mobile-dark.svg">
  <source media="(max-width: 500px) and (prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/card-commits-mobile-light.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/card-commits-light.svg">
  <img alt="Commits per year, split public versus private, current year to date" width="98%" src="https://raw.githubusercontent.com/sabbir-being/sabbir-being/main/Images/card-commits-dark.svg">
</picture>

<sub><b>On these numbers.</b> Public card services only see public repositories, so every card above is
generated from an authenticated token instead
(<a href="scripts/gen_cards.py"><code>scripts/gen_cards.py</code></a>, refreshed weekly) and covers every
repository, private included. Language share is measured in bytes of code rather than repository count.
Commit and streak figures come from the GitHub contribution calendar, which counts private work even
where the repositories stay closed. Nothing here is served by a third party.</sub>

</div>

### My year on YearShipped

<div align="center">

<a href="https://yearshipped.com/sabbir-being"><picture><source media="(prefers-color-scheme: dark)" srcset="https://yearshipped.com/card/sabbir-being.svg"><img alt="My year in code on YearShipped" src="https://yearshipped.com/card/sabbir-being.svg?theme=light"></picture></a>

<sub>A live card from <a href="https://yearshipped.com">YearShipped</a>, a year in code for any GitHub username, which I built. Get yours at yearshipped.com.</sub>

</div>

---

Open to backend, platform and full-stack work. GMT+6, remote.
Reach me at [being.sabbirhowlader@gmail.com](mailto:being.sabbirhowlader@gmail.com).

<div align="right">
  <img alt="Profile views" src="https://komarev.com/ghpvc/?username=sabbir-being&label=Profile%20views&color=58a6ff&style=flat-square">
</div>
