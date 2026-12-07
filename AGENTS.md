# Agent Constitution

This file is the canonical cross-tool constitution for this repository.

## What Happier is

Happier is a cross-device client and companion for coding agents. Think of it as what you would get if Claude Desktop, Codex App, Cursor Glass and Conductor were merged into one open-source app.

Agent sessions run on computers, VPSs and dev boxes users control. Happier can connect to one or many of these machines and lets users monitor, steer, approve, review, resume and continue their sessions from a phone, browser or desktop.


## Tier 0 — the ten invariants

1. Git safety: never switch branches, reset, restore, clean, or otherwise discard local work in the primary checkout.
2. Never remove or “clean up” unrelated uncommitted changes; dirty work is normal in this shared checkout and is not proof that another agent owns the file.
3. Production behavior changes require test-first RED → GREEN; content-only and mechanical changes do not.
4. Mock genuine system boundaries only, never internal logic.
5. Split-brain ownership is a correctness bug: fix the canonical owner, not a local symptom, and never give a consumer authority in a live path before its producer and lifecycle are proven.
6. Evidence first: distinguish observed, derived, and assumed claims; never claim a check ran when it did not.
7. Root cause over workaround; any unavoidable mitigation stays narrow, tested, labeled, and paired with its follow-up fix.
8. Feature gates fail closed when used, but refactors replace the canonical owner in place unless a gate is justified by a genuine new capability, rollout control, or supported compatibility transition; encryption envelopes are parsed explicitly rather than assumed.
9. Product runtime paths are binary-safe: no direct `node`/`npm`/`npx`/`pnpm`/`yarn`/`bunx` spawns.
10. Report outcomes faithfully: lead with the result, surface failed or skipped checks, and end with residual risk.


## Instruction routing

- Before changing a package, read its `AGENTS.md`: `apps/ui`, `apps/cli`, `apps/server`, `apps/stack`, `apps/docs`.
- Repository skills live in `.agents/skills/`. Use one when the task matches its purpose; its `SKILL.md` says when.
- Do not create repository plan files or ad-hoc summary/report files unless the user asks.

## Multi-agent and Git safety

- Assume the checkout is actively shared and uncommitted changes are normal. They may be concurrent work, but they do not reserve a file; inspect and preserve them while adding compatible in-scope changes.
- Never remove, revert, overwrite, or “clean up” unrelated work. If an unrelated change looks accidental, ask before altering it.
- Stop only processes you started and recorded by PID. Never use pattern or port kills (`pkill -f`, `killall`, kill-by-port) in a shared environment: patterns match other agents' browsers, sign-in helpers and shells.
- Never switch branches in the primary checkout.
- Do not create or delete branches unless explicitly requested.
- Never run or emulate destructive cleanup without explicit approval, including `git reset`, `git restore`, `git clean`, `git checkout`, `git switch`, or any command intended to discard work.
- Use read-only Git commands for inspection unless the user requested a mutation.
- Never stage (`git add`) or commit unless the user asked for a commit.


## Testing

- Run tests, typechecks, lint/static analysis, and read-only repository searches through `./apps/stack/bin/hstack-exec -- <command> [args...]` from this checkout's root. Standalone checkouts without an executable sibling `../0.3` executor retain local execution with the same arguments, streams, and exit status. In this shared environment, agents must never set `HAPPIER_ROUTED_EXECUTOR=0` (or `off`, `false`, or `disabled`) to work around a routing error; report the error instead.
- Use the smallest relevant test slice while iterating, then the touched package's typecheck.
- Never claim a test, typecheck or build passed unless it actually ran.

## Type safety and code hygiene

- Keep TypeScript strict; do not weaken `tsconfig` or type rules to pass checks.
- `@ts-ignore` is forbidden. Use `@ts-expect-error` only on the exact expected-failure line with a short rationale.
- Prefer inference for local variables, private implementation details, and obvious return values. Add explicit types when they prevent widening, expose an invariant, stabilize inference, or define an exported/public, wire, persistence, package, or security-sensitive contract.
- Production `any` types and broad `as any` casts are forbidden except at a narrowly isolated genuinely untyped external boundary or boundary fixture/harness with a one-line rationale. Prefer `unknown`, validate it, and narrow to a real type immediately.
- Prefer `satisfies`, explicit interfaces, typed fixtures, and canonical schemas over casting.
- No production TODO/FIXME placeholders, stray debug output, dead code, or commented-out blocks.

### TypeScript compiler ownership

- First-party compilation uses TypeScript 7 from `@typescript/native` through repository/workspace scripts. For an ad hoc development invocation, use `node scripts/workspaces/runTypeScriptCli.mjs ...`.
- Never invoke bare `tsc`, `npx tsc`, `node_modules/.bin/tsc`, or `typescript/bin/tsc`; those can select the retained TypeScript 5 API package.
- `scripts/workspaces/typescriptCommand.mjs` is the only compiler-selection owner. Orchestrators import it or use `runTypeScriptCli.mjs`/`buildTypeScriptPackageDist.mjs`; never add compiler fallbacks.
- The `typescript` dependency remains on 5.9 for compiler-API consumers. Do not use it for compilation, remove it, or upgrade it independently without inventorying and validating those consumers.
- The direct-`node` prohibition applies to shipped product runtime paths, not documented repository development commands.


## Path canonicalization

Do not hand-roll home-directory handling. Use the owning helper:

- UI absolute expansion: `apps/ui/sources/utils/path/pathUtils.ts#resolveAbsolutePath`
- UI display formatting: `apps/ui/sources/utils/sessions/formatPathRelativeToHome.ts`
- CLI env/path expansion: `apps/cli/src/utils/path/expandHomeDirPath.ts`
- CLI handoff normalization: `apps/cli/src/session/handoff/paths/sessionHandoffPathNormalization.ts`

For path equality, identity, dedupe, or persistence keys, accept both `~/...` and `~\\...`, trim both separator styles at the home boundary, normalize mixed separators, and guard sibling-prefix collisions such as `C:\\Users\\alice` versus `C:\\Users\\alice2`.

## Provider and catalog architecture

When touching provider behavior, read `docs/agents-catalog.md`.

- Shared provider facts belong in `packages/agents/*`.
- CLI executable wiring belongs in `apps/cli/src/backends/catalog.ts` and `apps/cli/src/backends/<provider>/**`.
- UI provider composition belongs in `apps/ui/sources/agents/registry/**` and `apps/ui/sources/agents/providers/<provider>/**`.
- Protocol-owned provider policy/defaults belong in `packages/protocol/src/providers/<providerId>/**`.
- Shared/core code must not branch on provider ids when a catalog entry, adapter hook, or registry result can own the variation.
- Extend the canonical entry/hook shape and implement provider-specific behavior in the provider-owned module.

## Feature, encryption, and runtime triggers

- Feature work: read `docs/feature-gating.md` before deciding that a gate is appropriate. Refactors and replacements are in-place by default; genuine new/experimental capabilities use canonical feature ids/decision helpers, enforce dependencies centrally, gate only on `readServerEnabledBit(...) === true`, and treat missing/malformed bits as disabled. `capabilities` are diagnostic, not gates.
- Encryption/storage work: read `docs/encryption.md`. Parse `{ t: 'encrypted', c }` and `{ t: 'plain', v }` explicitly, enforce storage-mode/content compatibility at write boundaries, and keep sharing/data-key requirements mode-correct.
- Runtime/install/package work: read `docs/binary-runtime.md` and `docs/cli-architecture.md`. Shipped paths must work without system Node/package managers, detection/install/validation/spawn must share one source of truth, and the importing package owns each dependency. Published hosts bundle the internal workspace dependency closure.


## Other pointers

- Wire, persistence, schema, upgrade or mixed-version changes: read `docs/compatibility.md`.
- `docs/**` holds internal technical documentation; `apps/docs/content/docs/**` holds published documentation. Update the canonical page when behavior it describes changes.
- Commits use Conventional Commits: `<type>[optional scope][!]: <description>`.
