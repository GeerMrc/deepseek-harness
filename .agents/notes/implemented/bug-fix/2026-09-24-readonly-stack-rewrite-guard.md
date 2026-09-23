# Agent Note: Resolver importer diagnostics tolerate reconstructed read-only stacks

Status: implemented

English | [中文](2026-09-24-readonly-stack-rewrite-guard.zh.md)

## Problem

Runtime interception rewrites a routed resolver failure's message and stack so ESM diagnostics report the original importer instead of the internal declaring anchor ([profile resolution](../architecture/2026-09-09-profile-resolution-generations.md)). Launches that register async ESM loader hooks on Node 22 — the [tsx source launch](../architecture/2026-07-29-dsh-source-launch-tsx-esm.md) uses `module.register` worker threads — receive `resolveSync` failures reconstructed by Node's internal `error_serdes`: the serialized `stack` accessor descriptor loses its `writable` flag, so the reconstructed error carries a read-only own `stack` while `message` stays writable. The stack assignment in that rewrite then throws `TypeError: Cannot assign to read only property 'stack'`, which replaces the original error. Plugin metadata probing classifies absence by `code`, and the `TypeError` has none, so every plugin package without exported `./locale/*.json` resources — all of them outside the experimental tree — surfaced `Plugin metadata for <pkg>: TypeError: …` instead of silent metadata absence.

## Decision

- Both importer rewrites (`throwWithImporter` for ESM, `throwWithoutCjsAnchor` for CommonJS) route their stack alignment through one `alignStackWithMessage` helper. The stack assignment runs inside a `try`/`catch` that swallows only the read-only-stack assignment failure; a reconstructed stack stays untouched because the already-rewritten message carries the importer diagnostic.
- The message assignment stays unguarded: `error_serdes` reconstructs `message` as a writable own property, and an unguarded write keeps the rewrite symmetric with the surrounding mutation-based design.
- The original error object always propagates with identity and `code` intact, so downstream absence classification keeps working. The CommonJS guard is symmetric forward-proofing; `require` resolution does not cross async loader hooks on current Node.

## Alternatives considered

**Delete the stack rewrite and keep only the message rewrite.** Plain-Node resolver errors have writable stacks, and deleting the rewrite would leave their stacks citing the internal routed anchor after the message names the original importer. The guard keeps the diagnostic aligned wherever writing is legal.

**Force the write with `Object.defineProperty`.** Reconstructed stacks are configurable, so a redefinition would succeed today, but a non-configurable stack would throw again and still need the same guard. The added mechanism buys nothing over tolerating the read-only case.

**Teach metadata absence classification to recognize the `TypeError`.** That treats the symptom: the classification must never see a replacement error, because the rewrite exists to annotate the original failure, not to substitute for it.

## Consequences

Under async loader hooks the stack can keep the pre-rewrite message text while the message names the original importer; the two texts disagree only in that launch form, and the stack's cited module path remains correct. Plain-Node launches keep the fully aligned rewrite. The plugin inventory and plugin manager surfaces return to treating unexported locale resources as absent metadata.

## Testing

Regression tests fabricate the reconstructed error shape — read-only own `stack`, writable `message`, preserved `code` — throw it from a captured native resolver through the installed interception, and assert the same error object escapes with rewritten message for both the ESM and CommonJS paths. A service-level test pins `metaOf` falling back to package display fields for a package without locale exports through an installed resolution.

> **rc.2 适配（2026-09-26 S33 T2b）**：上游 rc.2 已以 `replaceErrorMessage`（Reflect.set + defineProperty）修复 importer 站点；本分支保留上游机制，并将 fork 守卫以同一助手移植到 `throwWithoutCjsAnchor`（CJS require-stack 站点，上游仍裸赋值）——两站点全覆盖，机制统一。
