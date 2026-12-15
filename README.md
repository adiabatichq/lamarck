<p align="center">
  <img src="desktop/shell/assets/lamarck-app-icon.png" width="96" alt="">
</p>

<h1 align="center">Lamarck</h1>

<p align="center">
  <strong>An open-source, local-first digital twin of your life.</strong><br>
  Build apps, automations, and agents on top of yourself.
</p>

<p align="center">
  <a href="https://lamarck.ai/download/macos/"><strong>Download for macOS</strong></a>
  · <a href="#quick-start"><strong>Install skills</strong></a>
  · <a href="#run-lamarck-from-source">Build from source</a>
  · <a href="https://lamarck.ai/">Website</a>
  · <a href="https://lamarck.ai/docs/">Docs</a>
  · <a href="https://discord.gg/CPQt6UDqZX">Discord</a>
</p>

## Why Lamarck

**What do your best days have in common?** The clues might be months apart,
scattered across your notes, sleep records, and work history.

Lamarck brings the sources you choose into one local timeline. From that
history, you build a **digital twin** — a model of your habits, goals, and
routines that you can revise as you learn more about yourself.

Suppose you notice you do your best work on mornings you leave unscheduled.
You could build a planner that keeps those hours free, then look back a month
later to see if it helped. If your routine changes, you can revise the model
or replace the planner and keep your history.

## Quick start

[Lamarck Skills](https://github.com/adiabatichq/lamarck-skills) teach your
coding agent to explore your timeline, build apps, and set up automations.

**1. Install the CLI and skills** with Node.js 24.12+ and select your agent
when prompted.

```sh
npm install -g @lamarck/cli
npx skills add adiabatichq/lamarck-skills --global --skill '*'
```

**2. Open [Lamarck Desktop](https://lamarck.ai/download/macos/)** (alpha for
Apple silicon). Create or select a workspace and leave Desktop running.

**3. Ask your agent what you can connect.**

> What connectors are available in Lamarck, and what would each one add to my timeline?

<a name="how-it-works"></a>

## What makes up your digital twin?

Lamarck is built around five primitives.

| Primitive | What it represents |
| --- | --- |
| **Source** | How your twin observes the world. |
| **Timeline** | What has happened in your life. |
| **Document** | What you think, believe, and intend. |
| **Table** | What can be measured, structured, and computed. |
| **App** | What your twin can do. |

You decide what matters, how to model it, and what capabilities to build around it.

Your history accumulates. Your model evolves. Your capabilities grow.

### Build on your twin

- Browse available connectors with the [CLI](desktop/cli/README.md) using `lamarck marketplace list --kind connector`.
- Build apps and automations in TypeScript or JavaScript with the [System SDK](desktop/system-sdk/README.md).
- Connect another source with the [connector guide](https://lamarck.ai/docs/connectors/) and [examples](connectors/).

## Run Lamarck from source

The desktop build requires macOS 14+ on Apple silicon, Xcode 16+ command line
tools, Node.js 24.12+, and npm 11.16.0.

```sh
git clone https://github.com/adiabatichq/lamarck.git
cd lamarck
npm ci
node scripts/fetch-guest-release.mjs
npm run capsule-vm:build:macos
npm start
```

The fetch script verifies the pinned Linux guest image used by the app sandbox.
Run `npm run dev` for development or `npm run verify` to check your changes.

[Report a bug](https://github.com/adiabatichq/lamarck/issues) · [Release guide](RELEASING.md) · [Apache 2.0](LICENSE)

## Vision

I'm building Lamarck so your digital twin can evolve with you for decades.

I believe self-improvement should not become another job. AI can remember
what happened, spot patterns you might miss, review your progress, and
improve the system around you.

You decide what matters and what a better life means—then spend your time
living it.

---

<h3 align="center">Software for human evolution.</h3>

<p align="center">You shape your twin. Your twin shapes you.</p>
