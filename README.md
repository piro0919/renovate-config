# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for all `piro0919` repositories.

## Usage

In each consuming repo's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>piro0919/renovate-config"]
}
```

## Legacy preset

For apps on an old foundation (Next 11 や 12 など)、周辺のパッケージが対応を打ち切っていて
major を通せないことがある。その場合は `legacy` を使う。minor/patch とロックファイル整備は
そのまま流れ、major だけ止まる。

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>piro0919/renovate-config:legacy"]
}
```

土台ごと作り直したら `github>piro0919/renovate-config` に戻す。

## Private preset

For private repositories, which pay for Actions minutes. Everything in the default preset stays, except:

- Renovate works only on Saturday before 9am (Asia/Tokyo), not the whole weekend. Outside that window it does not rebase open PRs, so a push to the base branch costs no Renovate CI run
- Every minor, patch, pin and digest update goes in one PR (`all non-major`), so one CI run covers them. Separate PRs rebuilt each other: each automerge left the rest behind the base branch, and Renovate rebased and re-tested them all
- At most two Renovate PRs are open at once (`prConcurrentLimit`)
- Lock file maintenance runs on the first day of the month, not every Monday
- A major update waits for a tick on the Dependency Dashboard before Renovate opens its PR. Major PRs never automerge, so without this they sat open and re-ran CI on every rebase

In 2026-12-01..12, before these changes, Renovate PRs used about 1,170 of the 2,070 Actions minutes across the private repositories.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>piro0919/renovate-config:private"]
}
```

## What it does

- Runs on weekends (Asia/Tokyo), and leaves open PRs alone on weekdays (`updateNotScheduled: false`) so every push to the base branch does not rebase them and rerun CI
- Waits three days after a release before proposing it (`minimumReleaseAge`), except for lock file maintenance, which has no release date to wait on
- Auto-merges minor/patch updates (both `dependencies` and `devDependencies`)
- Groups major updates per framework (Next.js, React, TypeScript, Tailwind, Biome) for manual review
- Weekly lock file maintenance (Monday before 5am). Its PRs are still processed outside that window, because a skipped branch never reaches automerge
- Regenerates npm lock files with npm 10 (`constraints.npm: "<11"`), unless the repo sets `engines.npm` itself
- Bumps version ranges in `package.json` (`rangeStrategy: "bump"`)
- Widens `peerDependencies` instead of bumping them (`rangeStrategy: "widen"`)
- Puts ESLint and stylelint majors, with their plugins and configs, in groups of their own
- Never touches `engines` (`engines.node` is raised by hand), and leaves Node majors to be made by hand

### Why ESLint and stylelint get their own groups

All majors that are not in a framework group share one "other major updates" PR,
so one update that cannot pass fails the whole group. A linter major only
installs together with the plugins and configs that peer on it, and ESLint 10
removed `context.getFilename` and friends, which `eslint-plugin-react` and
`eslint-plugin-import` still call, so lint dies before checking a single file.
In their own PRs these wait for upstream without holding back anything else.

### Why engines are left alone

Renovate bumped `engines.node` to `>=26` as soon as Node 26 shipped. Machines and
build images still on Node 24 then warned on install, and repos with
`engine-strict=true` in `.npmrc` failed to install at all. The engines range is
what the project promises to support, so it changes by hand.

A Node major is held for the same reason. With engines left alone, Renovate
still raised `.nvmrc` and the CI `node-version` to 26, and a repo pinning
`engines.node` to an exact 24 release failed `npm ci` with `EBADENGINE`. A Node
major moves engines, version files and CI together, so it is one manual change.
Minor and patch releases of Node still update automatically.

### Why peers widen

`bump` rewrites a range to start at the version it just updated to. That is what
an app wants, but on a published library's `peerDependencies` it raises the floor
to the latest release — `react: ">=19.2.8"` — and every consumer on an older
patch suddenly gets a peer warning, or an install error under strict peers, for
code that never needed the newer version. So peers only widen: `^18 || ^19`
becomes `^18 || ^19 || ^20` when React 20 ships, and the floor stays wherever the
library author set it. A range such as `>=18` already covers new majors, so
Renovate leaves it alone. Raise a peer floor by hand when the code starts to need it.

### Why npm stays on 10

With no npm version in the repo, Renovate regenerates `package-lock.json` with the
latest npm. npm 12 refuses git dependencies (`EALLOWGIT`) and some remote tarballs
(`EALLOWREMOTE`) by default, and several repos pull `@piro0919/eslint-config` or
`@piro0919/biome-config` from `github:`. The lock file refresh failed, and the lock
file maintenance PRs kept a weeks-old lock file that no longer matched `package.json`.

npm 11 is not enough either. Most of these repos run CI on Node 22, which ships
npm 10, and `npm ci` on npm 10 rejected a lock file written by npm 11 as out of
sync (a nested copy that npm 11 resolves through a peer was missing). A lock file
written by npm 10 passed `npm ci` on both npm 10 and npm 11.

A repo can still raise it in its own `renovate.json` (`"constraints": { "npm": "<12" }`).
siritori-timer does, because npm 10.9.10 crashes with `Cannot read properties of
null (reading 'edgesOut')` while resolving its vitest peers, and the npm 11 lock
file passes `npm ci` on npm 10 there.
