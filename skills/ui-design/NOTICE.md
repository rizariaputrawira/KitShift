# Third-Party Notices

This project includes content derived from third-party work, used under the terms of its original license.

## Platform Design Skills

The `skill/reference/ios.md` and `skill/reference/android.md` platform reference files are distilled from ehmo's `platform-design-skills` (Apple Human Interface Guidelines and Material Design 3 rules), rewritten in Impeccable's voice.

**Original work:** https://github.com/ehmo/platform-design-skills
**Original license:** MIT
**Author:** ehmo

## Taste marketing references

The selective marketing guidance incorporates an adaptation of Taste material, separately attributed and licensed from the retained Impeccable material. The [source record](reference/taste/SOURCES.md) identifies the comparison revisions, local adaptation, and provenance limits. The full MIT notices are [LICENSE.leonxlnx](reference/taste/LICENSE.leonxlnx) and [LICENSE.taste](reference/taste/LICENSE.taste); this adaptation is not an upstream refresh or rights clearance.

## Local adaptation

The entrypoint records the Impeccable 4.5.0 comparison revision. Local changes retain its design guidance while making persistent helper workflows opt-in, ordinary UI work independent of any particular host, and launcher download/cache/execution effects subject to current authority. Command references and role prompts use available tool/delegation contracts, separate reporting from persistence/repair, and preserve the brief over style defaults. Bundled foreign-format role files are passive references, not registered roles on any host or model/application profiles. Provider-specific helper hooks are not assumed to integrate with any host; use them only when supported and authorized.

The external-generation reference follows current loaded MCP schemas rather than the retired PERSONALITY integration contract or cached endpoint assumptions. Unsupported timing, model-tier and quality-superiority claims are removed from affected workflow guidance. Source/loading verification is not proof of consuming-agent behavior, engine implementation, sandbox enforcement or rendered UI quality. Existing third-party license and attribution notices remain applicable.

The critique browser-evidence branch now reads the shared `ui-browser` guidance for interface selection and session isolation instead of permitting existing-tab reuse independently. The shared policy remains the canonical owner; this correction does not authorize browser execution, profile access, helper startup or injection.

## Static simplicity corrections

The added-package source review aligned command metadata, hook descriptions and browser-panel hints with the existing opt-in workflow owner. Web/native audit scoring now names unassessed dimensions and actual denominators; detector checks remain conditional. Live guidance follows the returned event count instead of forcing three, retains identity constraints for typography/color actions, and uses the browser reader's canonical end marker. CSP setup checks the actual guard and directive references rather than treating a variable name as proof.

The review also corrected sample token references, CSS height units, below-fold lazy-loading context, an unlabeled input and raw user-facing exception output. Design heuristics no longer impose unsupported visible-choice quotas, font/authorship tests, destructive copy/legal cuts or a mandatory overdrive response banner. The POSIX launcher now requires a successful probe exit as well as a matching response. Browser ignore globs respect complete directory segments; font-stack rendering no longer appends an empty fallback, and Markdown links reject executable/unsupported protocols.

These changes were inspected statically. No launcher, engine, bundled workflow, build, dependency installation, browser smoke or consuming-agent assessment was executed during this review.

## Retained helper and data limits

`scripts/modern-screenshot.umd.js` is a retained minified screenshot library loaded by the live browser helper from the local helper service. The bundled bytes match `modern-screenshot@4.7.0`, `dist/index.js` (npm package metadata identifies gitHead `792d6db7411839c62940a6e930161f8e376e817f`; repository: https://github.com/qq15725/modern-screenshot). Its MIT license is included in `LICENSE.modern-screenshot`. No dependency/license completeness or exhaustive implementation security review is claimed.

The exact release is recorded in the [npm metadata](https://registry.npmjs.org/modern-screenshot/4.7.0); the [source license at its recorded gitHead](https://github.com/qq15725/modern-screenshot/blob/792d6db7411839c62940a6e930161f8e376e817f/LICENSE) names Copyright (c) 2021-present wxm. Both the bundled helper and npm's `package/dist/index.js` have SHA-256 `bb36665889124a0b6e15f16045265737449c3bdcf2712cdb08af3cfa01563e2b`. The full unchanged notice is [LICENSE.modern-screenshot](LICENSE.modern-screenshot); the former unknown-version/source statement is superseded by this exact-byte comparison, not by a runtime or security audit.

The two `scripts/data/font-index*.json` files match the Impeccable pin's generated font-match fingerprints and generation-failure records; they are not bundled fonts or proof of font licensing, availability or rendering. Their structure/role was inspected without regenerating or rewriting the data.

The large `scripts/live-browser.js` helper received static integration/dataflow review and bounded source corrections, not an exhaustive audit of every rendering branch or of the separately distributed engine. The local engine source and server assemblers named by helper comments are not bundled here; no command execution, provider registration, sandbox enforcement, CLI/browser matcher parity or end-to-end engine compatibility is established by these prose and source changes. The historical import permissions and all nested third-party rights are not comprehensively established by this source record. Backups were excluded from the exported package.
