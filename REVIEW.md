# Review guide

For Claude Code Review, `/code-review` and human reviewers of this repo.

## Important

Report a finding as Important only when it is one of these:

- A bug that changes what a user or caller gets: wrong output, a crash, lost or corrupted data.
- A security problem: a secret in code or logs, missing validation or auth at a trust boundary, injection.
- Behaviour that changed with no test covering it, or a test weakened, skipped or deleted to get green.
- A change that breaks this repo's check (`bun run check`) or a rule in `CLAUDE.md`.

Everything else is a nit.

## Nits

At most 3 nits per review, each prefixed `nit:`. If there are more, add one line saying "plus N similar" and stop. Do not report anything the formatter or linter already settles.

## Skip

Do not review, and do not count toward any finding:

- Lockfiles: `bun.lock`, `server/engine/bun.lock`, `server/gateway/bun.lock`, `server/webclient/bun.lock`
- Generated or vendored files: `sdk/API.md` (`bun run docs:api`), `sdk/collision-data.json`, `wiki/items/`, `wiki/npcs/`, `wiki/shops/` (written by `wiki/generate-*.ts`), `server/vendor/`, `server/content/`. `server/engine/` and `server/webclient/` are vendored LostCity trees too, but carry the local patches listed in `server/PATCHES.md`: review changes there

## Evidence

Every finding cites `path/to/file:line` and says what breaks and which input or state triggers it. A finding without a `file:line` is not reported.
