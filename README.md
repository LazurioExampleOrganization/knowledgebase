# Knowledgebase

The knowledgebase of **Lazurio Example Organization**, Lazurio's public
reference Organization. All content is fictional.

It holds the Organization's own durable knowledge: strategy, guardrails,
lessons learned, decision logic and stable vocabulary. Raw research,
experiment logs and financial evidence stay in their own modules; this module
receives the generalised lesson that should outlive a single sprint.

The module follows the
[Lazurio Module Standard](https://github.com/HumanAndMachines/Lazurio/blob/main/manual/module-standard.md).
It is document-native: the pages are Markdown in Git, and the App is a
read-only viewer.

## Layout

| Path | Holds |
|---|---|
| `data/v2/docs/` | The canonical pages, in English |
| `data/v2/sidebar.ts` | The navigation |
| `data/v2/public/` | Files published at stable root URLs |
| `app/v2/` | The viewer App (Astro and Starlight, TypeScript) |
| `lazurio.module.json` | Module id, port lease and Apps |

## Run it

Start the App through Lazurio, for example `lazurio module start
LazurioExampleOrganization/knowledgebase`, or open it from the Launchpad. The
App reads its host and port only from the listener that Lazurio assigns; run
directly without it, it refuses to start. Opened from `main`, Lazurio builds
the App (`bun run build`) and serves `dist/`; the Astro development server
runs only for a preview from a worktree or `lazurio module start --dev`.

## As an Application

The Organization's apps host `apps-01` serves the App at
`https://knowledgebase.lazurioexampleorganization.lazurio.app` as a static
Application. It deploys by itself after a merge to `main`, once the commit's
`check` run is green (release `on-merge` in the Deployment Repo). Entering it
takes an application role.

The apps host deploys the tip of `main` once every check run on that commit
has completed: the required `check` with success, any other one with success,
neutral or skipped. When several merges land while it waits, only the newest
tip deploys and the earlier ones are skipped. A tip with a check still pending
or failed is never replaced by an older green commit: the host waits. A commit
that does not build on the apps host is held back while the running version
keeps serving. A commit that builds but does not answer healthy triggers a
return: the host stops it and tries to start the previous version again. The
App can stay down when the previous version does not answer healthy either, or
when the stop of the new version cannot be confirmed, because the host then
starts nothing more. Either way the commit is held back from later tries.

Only the apps host's gateway reaches the App. The host serves it on a Unix
socket that only the gateway's group may open, no longer on a loopback port,
so another Application on the same host cannot connect to it (Machines
v0.12.284, from 2026-12-02).

The apps host adds Lazurio's shell element to every page it serves
(`<lazurio-buddy version="production">`, from `/.lazurio/shell.js` on the same
origin). The element decides from the person's account document what to
show. The host does not deliver that document yet, so today the element draws
nothing, even for a person who has Buddy. Once it does, a person without
Buddy still sees nothing. The Module itself carries nothing for it.

Each deployment leaves one record on the apps host, written when it starts and
kept after it ends: which commit it replaced, which one it deployed, when, and
whether the new version answered healthy. A deployment refused before the
switch, or cut short by a crash, leaves its record too.

## Develop

```sh
cd app/v2
bun install --frozen-lockfile
bun run prepare:app   # astro sync: generates the content types
bun run check         # astro check and biome
bun test              # content, start and build contracts
bun run build         # static build
```

## Origin

The module started from a pre-standard copy of a Lazurio knowledgebase
template. It has no template upstream: it was converted to the Module
Standard by hand and is maintained here on its own.
