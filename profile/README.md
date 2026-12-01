<div align="center">

<img src="https://raw.githubusercontent.com/velve-dev/velve-dev/main/velve-mark-accent-transparent-8192.png" width="150" alt="Velve">

# Velve

**Hosting you can check, not just trust. Deploys as simple as a git push.**

[velve.dev](https://velve.dev)

</div>

---

Hey. We're building Velve: one place for your app, your database and your storage, hosted in Europe. You connect a repository, you push, it runs. That part should feel boring. The interesting part is underneath, where we decide who can see your data and where it actually lives.

We're not there yet. Velve isn't a company yet: right now it's research and development, built in the open, and the launch comes when it's ready.

## Built in the open

Our rule is simple: **if it runs in production, its code is public.** At the latest on the day it goes live, often much earlier.

We want to be as transparent as we can without putting the service at risk. Code, architecture, decisions, mistakes and what we learned from them all go public. The only things we keep to ourselves are internal numbers, and the secrets and configuration that keep the service safe to run.

If you can't read how something handles your data, you have to take someone's word for it. We'd rather you didn't have to.

## What's here

| | |
|---|---|
| **[velve-auth](https://github.com/velve-dev/velve-auth)** | The sign-in behind Velve: an authentication library for TypeScript and PostgreSQL, on npm as [`@velve/auth`](https://www.npmjs.com/package/@velve/auth). Your users stay in your own database. |
| **[velve-waitlist](https://github.com/velve-dev/velve-waitlist)** | The page at [velve.dev](https://velve.dev). Double opt-in, no cookies, no database. Small, but it already follows the same rules as everything else. |

## What's underneath

Velve is being built on [Caprock](https://github.com/Caprock-OS), a capability-based microkernel by [Simon Vitzethum](https://github.com/SimonVitzethum). It's research-grade today and not in production yet. When it is, you'll be able to read every line of it here, like everything else.

## Licenses

Every repository carries its own license, and we pick it per project rather than once for everything. A library you build on gets a permissive one, so you can use it without asking us. The license file in each repository is the one that counts.

## Work with us

We're open to support and feedback of any size, from a typo to a design review. And we're always looking for people who want to build this with us for the long run. If that sounds like you, write to [hello@velve.dev](mailto:hello@velve.dev) and tell us what you'd like to work on.

Security issues go through the private reporting in each repository's `SECURITY.md`.

---

<div align="center">
<sub>Built in Germany. Hosted in Europe. A product by <a href="https://levo-studio.com">Levo Studio</a> · <a href="https://velve.dev/imprint">Imprint</a></sub>
</div>
