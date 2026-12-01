---
description: Daily check for a new MCSR Ranked mod release; downloads the jar, regenerates the mod data and opens a PR that updates the parser to support it.

on:
  schedule: daily
  workflow_dispatch:

permissions:
  contents: read
  issues: read
  pull-requests: read

engine: copilot

timeout-minutes: 45

# Only run the agent when the check job found a newer stable release with no open PR.
if: needs.check.outputs.update == 'true'

network:
  allowed:
    - defaults
    - node
    - api.modrinth.com
    - cdn.modrinth.com

tools:
  edit:
  bash:
    - "npm *"
    - "node *"
    - "npx tsc *"
    - "git diff *"
    - "git status *"
    - "git log *"
    - "git show *"
    - "unzip *"
    - "javap *"
    - "cat *"
    - "ls *"
    - "grep *"
    - "head *"
    - "tail *"
    - "sed -n *"
    - "jq *"

jobs:
  check:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: read
    outputs:
      update: ${{ steps.check.outputs.update }}
      current: ${{ steps.check.outputs.current }}
      version: ${{ steps.check.outputs.version }}
      jar_url: ${{ steps.check.outputs.jar_url }}
      jar_name: ${{ steps.check.outputs.jar_name }}
      jar_sha512: ${{ steps.check.outputs.jar_sha512 }}
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - id: check
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          set -euo pipefail
          current=$(jq -r .modVersion data/mcsrranked.json)
          # Newest stable release of the mod for Minecraft 1.16.1 on Modrinth.
          curl -fsSL 'https://api.modrinth.com/v2/project/mcsr-ranked/version?game_versions=%5B%221.16.1%22%5D' \
            -A "${GITHUB_REPOSITORY} mcsr-mod-update" -o versions.json
          jq -c '[.[] | select(.version_type == "release")] | sort_by(.date_published) | last
            | {version: .version_number, file: (.files | (map(select(.primary)) + .)[0])}' versions.json > latest.json
          version=$(jq -r .version latest.json)
          if [ -z "$version" ] || [ "$version" = null ]; then echo "No stable release found" >&2; exit 1; fi
          newer=$(node -e '
            const p = (v) => v.split(/[.+-]/).map((x) => parseInt(x, 10) || 0);
            const [a, b] = [p(process.argv[1]), p(process.argv[2])];
            for (let i = 0; i < Math.max(a.length, b.length); i++) {
              if ((a[i] ?? 0) !== (b[i] ?? 0)) { console.log((a[i] ?? 0) > (b[i] ?? 0)); process.exit(0); }
            }
            console.log(false);' "$version" "$current")
          update=false
          if [ "$newer" = true ]; then
            open=$(gh pr list --repo "$GITHUB_REPOSITORY" --state open --search "\"Support MCSR Ranked $version\" in:title" --json number --jq length)
            if [ "$open" = 0 ]; then update=true; else echo "An open PR already targets $version"; fi
          fi
          echo "current=$current latest=$version update=$update"
          {
            echo "update=$update"
            echo "current=$current"
            echo "version=$version"
            echo "jar_url=$(jq -r .file.url latest.json)"
            echo "jar_name=$(jq -r .file.filename latest.json)"
            echo "jar_sha512=$(jq -r .file.hashes.sha512 latest.json)"
          } >> "$GITHUB_OUTPUT"

steps:
  - uses: actions/setup-node@v7
    with:
      node-version: 24.x
      cache: npm
  - run: npm ci
  - name: Download and verify the mod jar
    env:
      JAR_URL: ${{ needs.check.outputs.jar_url }}
      JAR_NAME: ${{ needs.check.outputs.jar_name }}
      JAR_SHA512: ${{ needs.check.outputs.jar_sha512 }}
    run: |
      set -euo pipefail
      case "$JAR_URL" in https://cdn.modrinth.com/*) ;; *) echo "Unexpected jar URL: $JAR_URL" >&2; exit 1 ;; esac
      case "$JAR_NAME" in mcsrranked-*.jar) ;; *) echo "Unexpected jar name: $JAR_NAME" >&2; exit 1 ;; esac
      curl -fsSL "$JAR_URL" -o "datagen/$JAR_NAME"
      echo "$JAR_SHA512  datagen/$JAR_NAME" | sha512sum -c -
  - name: Regenerate data/mcsrranked.json
    env:
      JAR_NAME: ${{ needs.check.outputs.jar_name }}
    run: |
      mkdir -p /tmp/gh-aw/agent
      npm run datagen:mod -- "datagen/$JAR_NAME" | tee /tmp/gh-aw/agent/datagen-mod.txt

safe-outputs:
  create-pull-request:
    title-prefix: "Support MCSR Ranked "
    labels: [mcsr-mod-update]
    draft: true
    max: 1
  create-issue:
    title-prefix: "[mcsr-mod-update] "
    labels: [mcsr-mod-update]
    max: 1
  noop:
---

# Support a new MCSR Ranked mod version

A new stable MCSR Ranked release is out: **${{ needs.check.outputs.version }}** (the parser currently supports
**${{ needs.check.outputs.current }}**). Update this package so it fully supports the new mod version.

The setup steps have already:

- downloaded the release jar from Modrinth to `datagen/${{ needs.check.outputs.jar_name }}` and verified its SHA-512
  (`*.jar` is git-ignored, so it will not be committed);
- run `npm run datagen:mod` on it, which rewrote `data/mcsrranked.json`. Its output, listing what changed in the mod's
  replay tables, is in `/tmp/gh-aw/agent/datagen-mod.txt`.

## What to do

1. Read `README.md` ("Updating for a new mod version"), `datagen/README.md`, `docs/FORMAT.md`, and the last mod
   update commit (`git log --grep "Support MCSR Ranked" -n 1 -p`) to learn how a previous version bump was done.
2. Review `/tmp/gh-aw/agent/datagen-mod.txt` and `git diff data/mcsrranked.json`.
3. Run `npm run datagen:test`, `npm run typecheck` and `npm test`. `test/mod_data.test.ts` reports any record types,
   enums or factory byte layouts that `src/types.ts` and `src/decoders.ts` no longer match.
4. Fix what they report in `src/types.ts`, `src/decoders.ts` and related sources. Keep older replay formats decoding:
   if the mod changed a layout without bumping the replay format version, decode both layouts (see how `DRAGON_ZERO`
   handles the 6.0.9 variant). If the generated `factoryReads` aren't enough to understand a change, inspect the class
   files in the jar with `unzip` and `javap -c -p`. Never hand-edit `data/mcsrranked.json`.
5. Add or update tests for any new or changed decoding behavior, and update `docs/FORMAT.md`, `docs/EVENTS.md` and
   `README.md` where they mention the supported mod version, formats or record shapes.
6. Bump the package version in `package.json` and `package-lock.json` (`npm version --no-git-tag-version <patch|minor>`:
   patch if only the data changed, minor if the public API or decoded output gained anything), and add a
   `CHANGELOG.md` entry in the existing style.
7. Run `npm run datagen:test`, `npm run typecheck`, `npm test`, `npm run build` and `npm pack --dry-run`. All must pass.

## Output

- If everything passes, create a pull request titled `${{ needs.check.outputs.version }} (<new package version>)`
  (the `Support MCSR Ranked ` prefix is added automatically). In the body, summarize the mod changes from
  `/tmp/gh-aw/agent/datagen-mod.txt`, the parser changes you made and why, and the checks you ran. Don't include `dist/` or the jar.
- If you can't make every check pass, don't open a pull request. Create an issue titled
  `Can't support MCSR Ranked ${{ needs.check.outputs.version }}` describing what changed in the mod, what you tried and
  which checks still fail.
- If the regenerated data turns out to be identical to what was committed, call `noop` with a short explanation.
