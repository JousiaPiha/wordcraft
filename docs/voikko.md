# Finnish proofing with Voikko

> **Last reviewed:** 2026-12-30 · **Last updated:** 2026-12-30 · **Change:** minor (upstream 0.22.0 sync retaining Finnish proofing)

## Upstream 0.22.0 sync (2026-12-30)

The fork incorporates [WordCraft v0.22.0](https://github.com/storytold/wordcraft/commit/e059dd7ec2d5477a367195d7789ad085a39a8368).
The vendored `craft-proof` follows [craft-libs `c09cc994`](https://github.com/storytold/craft-libs/tree/c09cc994ba803972cbf7ae7f0c911035a6f43ce4/crates/proof)
with the fork’s Finnish integration. Builds without `CRAFT_I18N_DIR` still include
the Finnish interface and Voikko data.

WordCraft includes Finnish spelling, correction suggestions, grammar checking and
hyphenation through the Rust implementation of Voikko. The engine and Finnish
dictionary are built into the application, including WebAssembly builds. There
is no Voikko package, DLL, Homebrew installation or dictionary download to manage.
Voikko processes document text locally.

### Building 0.22.0 on Apple Silicon

Use native ARM64 Rust and Xcode Command Line Tools. Run these commands from the
root of the synced repository to embed the same shared language data and fonts
as CI. The font checkout supplies the glyphs used by the interface coverage tests.

```sh
rustup toolchain install 1.95.0 --profile minimal
rustup target add --toolchain 1.95.0 aarch64-apple-darwin
i18n_dir="$(mktemp -d "${TMPDIR:-/tmp}/wordcraft-i18n.XXXXXX")"
fonts_dir="$(mktemp -d "${TMPDIR:-/tmp}/wordcraft-fonts.XXXXXX")"
git clone https://github.com/storytold/craft-i18n.git "$i18n_dir"
git -C "$i18n_dir" checkout --detach "$(cat craft-i18n.rev)"
git clone https://github.com/storytold/craft-fonts.git "$fonts_dir"
git -C "$fonts_dir" checkout --detach b076417b5880bd4154bd22f00695b1d28c6bea83
export RUSTUP_TOOLCHAIN=1.95.0
export CRAFT_I18N_DIR="$i18n_dir" CRAFT_I18N_REQUIRED=1
export CRAFT_FONTS_DIR="$fonts_dir" CRAFT_FONTS_REQUIRED=1
cargo test --locked -p wordcraft-voikko -p craft-proof
cargo test --locked -p wordcraft-layout -p wordcraft-engine -p wordcraft-ui-egui finnish
cargo run --locked -p wordcraft-voikko --example smoke
MACOS_SIGN_IDENTITY=- bash packaging/macos/package.sh --arch aarch64
hdiutil verify dist/release/wordcraft-0.22.0-macos-aarch64.dmg
unzip -t dist/release/wordcraft-cli-0.22.0-macos-aarch64.zip
```

With the default output directory, expect `dist/release/wordcraft-0.22.0-macos-aarch64.dmg` and
`dist/release/wordcraft-cli-0.22.0-macos-aarch64.zip`. The packaging script verifies
the ad-hoc signature on the app, the copy inside the DMG and a copy installed
from the image. This build is for local testing and has no Apple notarization.
Native acceptance of v0.22.0 on Apple Silicon is pending. Run the
[manual checks](#tests-and-platform-checklist) on the packaged app.

## Using Finnish

Choose **File › Options › Language › Suomi** for the Finnish interface. An untouched
blank document and new documents then use Finnish proofing automatically. Existing
documents keep their languages; an explicitly saved default proofing language takes
precedence. The catalog from [PR #2807](https://github.com/storytold/wordcraft/pull/2807)
includes 72 translations added for 0.10.0 and 107 added for 0.14.0.
See [localization-fi.md](localization-fi.md).

Select text and choose **Review → Language → Finnish**, or choose Finnish as the
document's default language in that dialog. The status-bar language menu also
includes Finnish. **Spelling & Grammar (F7)**, spelling underlines, correction
suggestions, and automatic/manual hyphenation use Voikko for Finnish text.
Language can vary within a paragraph and is inherited through styles and table
formatting. English, Polish, Portuguese, Italian, Croatian and Bulgarian keep their existing tools.

Ignore All, the user dictionary, spelling preferences, hidden/deleted text and
no-proof formatting are respected. Grammar checking does not treat a formatting
or language boundary as a new sentence. Language tags persist in saved documents.

`review.proofingStatus={"lang":"fi-FI"}` reports `backend: "voikko-rust"` and
`available: true` when initialization succeeds. Omit `lang` for the caret's
language. Review, suggestions, correction and manual hyphenation commands use
the same implementation as the editor. Unsupported languages remain unavailable.

## Implementation

`wordcraft-voikko` wraps the external `voikko-fi` and `voikko-core` Rust crates at
revision `beba2cd7c0b3839b63f54c18948c4e2add318bc1` of
[yongsk0066/corevoikko](https://github.com/yongsk0066/corevoikko).
The matching `mor.vfst` and `autocorr.vfst` files are embedded from `assets/voikko/`.
Both desktop and browser builds use the same API and data. A handle and cache are
initialized once per proofing thread. All WordCraft crates forbid unsafe code;
the previous C adapter and its local exception have been removed.

Inputs reject NUL, empty words, words over 255 Unicode scalars and paragraphs over
100,000 UTF-8 bytes. Grammar paragraphs containing oversized tokens are skipped
rather than split into artificial sentences. Suggestions are capped at 32 and
returned grammar issues at 500. Grammar character offsets become checked UTF-8
byte ranges. Hyphenation uses insertion markers only; replacement markers are
omitted because WordCraft cannot replace a glyph while laying out a line.

A last-resort panic guard disables a failed handle on targets with unwinding;
status then reports it unavailable. Aborting targets such as browser WASM cannot
recover from a dependency panic. Bounds, trusted dictionary data and Unicode
regressions are the primary safeguards, not this guard.

## Tests and platform checklist

No system Voikko installation is needed. Use the pinned language data and fonts
shown in the [build recipe](#building-0220-on-apple-silicon) for the full suite.
Install rustfmt, Clippy and the `wasm32-unknown-unknown` target for `cargo xtask ci`.

```sh
cargo test --locked -p wordcraft-voikko -p craft-proof -p wordcraft-layout -p wordcraft-engine
cargo run --locked -p wordcraft-voikko --example smoke
cargo xtask ci
```

Use the local commands above to verify this fork. The older `Finnish proofing`
workflow still refers to `wordcraft-proof`, the dependency alias. Cargo selects
the vendored package by its name, `craft-proof`. Native macOS and Windows
acceptance for this version remains pending.

Build the desktop and CLI on each machine with Rust 1.95.0 or newer. On Windows,
use Rust's MSVC toolchain with Visual Studio C++ Build Tools and the Windows SDK.
On Apple Silicon, install Xcode Command Line Tools and the native aarch64 Rust
toolchain. The [Rust installer](https://www.rust-lang.org/tools/install) explains
these prerequisites. Linux build packages are listed in the existing
`.github/workflows/printing.yml` workflow. No Voikko development tools are needed:

```sh
cargo build --release --locked -p wordcraft -p wordcraft-cli
```

Run `target/release/wordcraft` (`wordcraft.exe` on Windows). Installer scripts
remain `packaging/linux/package.sh`, `packaging/windows/package.ps1 -Arch x64`,
and `packaging/macos/package.sh --arch aarch64`; see their headers for packaging
tools and signing requirements. The Linux script needs nfpm for .deb generation.

Run these checks on **each** target.

1. Set Finnish as the default language in a new document.
2. Type `Äiti ja koirra.`. Only `koirra` should have a spelling underline;
   choose `koira`, then undo and verify the original text returns.
3. Type `Äiti on on kotona.`. Grammar review should select `on on`, not part
   of `Äiti`; accept the proposed single `on`.
4. Type `Äiti on kotona.`. It should have no Finnish proofing marks.
5. Enable automatic hyphenation in a narrow column with repeated
   `kansantalous tietokone talossanikinko`. Check manual hyphenation too.
6. Mix an English sentence and a Finnish sentence, assigning their languages;
   bold part of a Finnish word and verify it is still checked as one word.
7. Save as DOCX, reopen, and verify language and correction behavior persist.
8. Repeat after disconnecting the network, with no system Voikko installed.

## Attribution and distribution

WordCraft's original integration retains MIT/Apache-2.0 licensing. The external
Rust library declares MPL-1.1 / GPL-2.0-or-later / LGPL-2.1-or-later alternatives;
this integration uses its MPL-1.1 option. The Finnish dictionary is separate
GPL-2.0-or-later data. See `assets/voikko/README.md`, its license files, `NOTICE`
and `ATTRIBUTION.md` for provenance, hashes and corresponding source links.
Packaging includes the notices in Linux, Windows, macOS and web outputs.

Before public distribution, provide the pinned corresponding source archive
alongside the binaries and have maintainers review the dependency and dictionary
licensing. No upstream acceptance, relicensing of WordCraft, or ongoing maintainer
role for this contribution is assumed.

## Historical results

These records apply to the versions identified in each entry.

### Upstream 0.19.1 sync (2026-11-27)

The November 25 WordCraft v0.19.1 release (`5d658dc0`) used the same craft-libs
revision (`93dac78c`) as the previous sync. The fork retained the Finnish interface
and embedded Voikko on desktop and WebAssembly.

### Upstream 0.18.1 sync (2026-11-18)

The fork incorporates upstream `6ef13b2c` and updates the vendored `craft-proof`
to the upstream craft-libs revision `93dac78c`. The Finnish interface and Voikko
dictionary remain embedded on desktop and WebAssembly. The pinned `craft-i18n`
checkout supplies other interface catalogs and shared language data.

Linux x86_64 validation on 2026-11-18 passed all nine `cargo +1.95.0 xtask ci`
gates: formatting, strict Clippy, workspace tests, translation audit, language
data, doctests, asset attribution, layering and WebAssembly. The workspace suite
passed 5,887 tests with no failures and 10 existing ignored tests; all three
pagination tests that failed in the 0.16.0 build now pass. Finnish spelling,
suggestions, grammar, hyphenation, interface defaults and saved preferences pass.
The translation audit reports 133 missing Finnish strings, which fall back to
English, and 21 intentionally retained English strings.

Tests and release builds use both the pinned `craft-i18n` data and the same
`craft-fonts` revision as CI (`b076417b5880bd4154bd22f00695b1d28c6bea83`). Without
that font input, the strict Arabic and CJK interface glyph tests fail; no tests
were skipped or relaxed to pass this sync. The first release build also passed
Finnish proofing and DOCX save/reopen checks. The final installer is validated
separately after packaging.

### Upstream 0.16.0 sync (2026-11-07)

Synced upstream `02a802cb` while preserving embedded Rust Voikko and the Finnish
interface. Upstream now loads translations from the pinned `craft-i18n` checkout;
this fork also embeds its Finnish catalog as a fallback. Release builds use
`CRAFT_I18N_DIR` at the revision in `craft-i18n.rev` for the other interface languages.
Finnish remains available without that optional checkout. Mixed Finnish text keeps
the upstream English and Spanish regional proofing variants.

The complete CI run on 2026-11-07 did not pass: three upstream pagination
tests concerning floats and footnotes also fail against the untouched 0.16.0
release on this machine. The fork owner requested merging and pushing this
version despite those known failures so it can be built and tested on the Mac.
With those three tests excluded, 5,872 workspace tests passed; formatting,
Clippy, the translation audit, language-data check, doctests, assets, layering
and WebAssembly checks passed. The translation audit reported 67 interface
strings without Finnish translations; they fall back to English. The packaged
CLI passed Finnish spelling, suggestions, grammar and DOCX reopen checks.

The three failing tests are in `wordcraft-layout`:

- `a_float_anchored_on_a_line_a_footnote_pushes_on_is_drawn_on_the_next_page`
- `a_float_anchored_on_a_line_widow_control_takes_on_is_drawn_on_the_next_page`
- `a_footnote_pushed_on_by_a_float_coming_back_is_on_its_reference_s_page_only`

### Upstream 0.14.0 validation (2026-11-02)

All eight `cargo +1.95.0 xtask ci` gates passed, 4,818 tests passed,
none failed and four upstream tests were ignored; all 17 WebAssembly crates checked.
The graphical tests used Mesa software drivers (`VK_DRIVER_FILES` selecting
`lvp_icd.json`, Mesa EGL vendor selection, `LIBGL_ALWAYS_SOFTWARE=1`) after the
sandbox's concurrent NVIDIA/Vulkan driver enumeration crashed the test harness.
The pagination fixture now uses the existing bundled-font helper and enough text
to cross a page; its original boundary assertions remain intact.

### Local verification (2026-10-13)

Linux x86_64, Rust 1.95.0: 1,945 workspace tests passed, 0 failed, 2 unrelated
tests ignored. The new adapter passes strict Clippy; all 17 WASM-safe workspace
crates build. The `smoke` example was also compiled to wasm32-unknown-unknown and
executed in Node's WebAssembly runtime with no host imports: spelling, suggestions,
grammar UTF-8 ranges and hyphenation passed. This is a backend runtime test, not
a browser UI test. Asset attribution (59 files) and layering (21 crates) pass.

The full `cargo +1.95.0 xtask ci` command passes all six gates: formatting,
workspace Clippy, tests, asset attribution, dependency layering and WASM builds.
Small, behavior-preserving cleanups for Rust 1.95 Clippy are included in a separate
commit. Windows x86_64 execution and user acceptance remain pending. Apple Silicon
automated, visual and owner acceptance results follow.

### Apple Silicon macOS (2026-10-13)

Tested source and packaged binaries: `663f3a07d7392eefde2a80895ce0f88ab0910225`
on `feat/voikko-finnish`, initially a clean checkout. Machine: Apple M4 Pro,
macOS 26.6.2 (25G83), native `arm64`, `sysctl.proc_translated=0` (no Rosetta).
Rust: `rustc 1.95.0 (59807616e 2026-04-14)`, host
`aarch64-apple-darwin`; the compiler itself is ARM64. Installed the minimal
1.95.0 toolchain, rustfmt, Clippy and `wasm32-unknown-unknown`, and set a local
rustup directory override. Existing Xcode Command Line Tools were sufficient.
No system Voikko package or dictionary was installed.

The local `plan/` files and referenced `../../craftrules` checkout were absent.
The public-roadmap fallback was read. Attempts to read the shared craftrules
instructions through the public URL and authenticated GitHub API returned 404;
the repository's own instructions remained applicable.

**Automated checks:** the requested locked test command passed 800 tests;
the native Voikko `smoke` example passed. `cargo xtask ci` passed all six gates:
formatting, strict workspace Clippy, tests (1,944 passed, 0 failed, 2 ignored),
asset attribution (59 files), layering (21 crates), and WASM (17 crates).
WASM checking emitted existing unused-mutability/dead-code warnings; it completed
successfully. This is a WASM compile check, not a Mac browser runtime test.
No macOS-specific source or packaging fixes were required, and the dependency
pin and lockfile are unchanged.

Built with `MACOS_SIGN_IDENTITY=- bash packaging/macos/package.sh --arch aarch64`.
The app and CLI contain only `arm64`; strict code-signature verification passed
for the app, CLI and DMG, and `hdiutil verify` passed. Signing is ad hoc, with no
notarization. Dynamic dependencies contain no libvoikko or Homebrew library.
The mounted DMG and CLI ZIP both contain byte-identical copies of `NOTICE`,
`ATTRIBUTION.md`, and `voikko/{README.md,CONTRIBUTORS.txt,COPYING-dictionary.txt,
LICENSE-libvoikko.txt}` from the source checkout.

**Packaged-app checks:** ran the executable inside the read-only mounted DMG,
with `WORDCRAFT_NO_PREFS=1`. An additional per-process `sandbox-exec` policy
denied external networking while allowing the loopback control channel. A curl
probe under that policy failed to connect externally; the app initialized
`voikko-rust` and completed the checks below. The Mac's network and security
settings were not changed. All inputs used the documented control channel,
without global keystrokes. Screenshots captured only WordCraft's window and were
opened for visual inspection.

| Checklist item | Automated packaged-app result | Visual result |
| --- | --- | --- |
| 2026-10-22 | minor | Merged Finnish UI PR #2807 at `f0368c41`, filled 72 new catalog keys, and connected Suomi to embedded Finnish proofing |
| 2026-10-22 | minor | Synced upstream 0.10.0 at `9130181a`; retained embedded Finnish proofing, English regional spelling, Indonesian availability and list-item grammar context |
| 2026-10-18 | minor | Synced upstream 0.8.0; preserved Finnish alongside new Czech, Russian and Turkish proofing and inherited Language dialog choices |
| 2026-10-14 | minor | Synced upstream 0.7.0; retained Finnish and integrated Italian/Croatian routing and upstream spelling optimization |
| Finnish default and availability | `fi-FI`, `voikko-rust`, available | Status bar displays Finnish |
| `Äiti ja koirra.` | Only spelling issue is `koirra`; `koira` offered; correction and undo pass, including clicking the visible context-menu suggestion | Red underline only on `koirra`; suggestion menu displays `koira` |
| `Äiti on on kotona.` | Grammar range is UTF-8 bytes 6–11; selection is exactly `on on`; correction gives `Äiti on kotona.` | Selection and grammar underline cover `on on`, not `Äiti` |
| `Äiti on kotona.` | No proofing issues | No spelling or grammar marks |
| Automatic hyphenation | Enabled in a narrow text area with repeated `kansantalous tietokone talossanikinko` | Turning it on adds Finnish line-end breaks, including `kansan-talous` and `tieto-kone` |
| Manual hyphenation | `kansantalous` points `[3,6,8]`; clicking Yes at 6 inserts U+00AD; survives DOCX reopen | Dialog shows `kan-san-ta-lous`; reopened page breaks at `kansan-talous` |
| Mixed languages and formatting | English sentence + Finnish sentence; bold `irr` inside `koirra`; whole word remains one Finnish spelling issue | English sentence unmarked; whole Finnish misspelling underlined |
| DOCX save/reopen | `en-US`/`fi-FI` run languages, bold formatting, issue range, suggestions, correction and undo preserved | Reopened text and spelling mark displayed correctly |
| Embedded dictionaries offline | All preceding app checks passed with external networking denied | Same proofing marks and dialogs displayed offline |

After correcting `Äiti ja koirra.` to `Äiti ja koira.`, the spelling mark clears,
but Voikko reports a missing-main-verb grammar warning on that sentence fragment.
That is distinct from the clean complete-sentence test `Äiti on kotona.`.

**Owner acceptance (2026-10-13):** after receiving the local DMG, the owner
reported: “Mac version works.” Mac personal acceptance is therefore confirmed.
This is an overall user report, not an item-by-item manual test record: the
Finder installation path, Language-menu selection, physical typing/F7, Finnish
linguistic quality on personal documents and physically disconnected-network use
were not individually reported. The automated and visual evidence above remains
separate. Windows x86_64 runtime, packaged-app testing and user acceptance remain
pending; broader Word parity is not established by these checks.

Local outputs, relative to the checkout:

- App: `target/macos-package/WordCraft.app`
- DMG: `dist/release/wordcraft-0.6.1-macos-aarch64.dmg`
- CLI ZIP: `dist/release/wordcraft-cli-0.6.1-macos-aarch64.zip`
- Logs, control replies, synthetic DOCX files and window screenshots:
  `target/voikko-macos-validation/` (gitignored).

The test instance was closed and its read-only DMG unmounted after verification.
No release or PR was published; no ongoing maintainer role is assumed.

### Upstream sync (2026-10-14)

Merged upstream `a124d58` (0.7.0, 70 commits after the previous base). Finnish
remains built in. The shared adapter now reports Italian and Croatian Hunspell
availability, checks their grammar without inventing sentence boundaries, and
uses the upstream spelling-token optimization. The updated language menu keeps
Finnish and the full language dialog. Regression tests cover the new backends
and Finnish internet-token handling.

Linux x86_64, Rust 1.95.0: the full `cargo +1.95.0 xtask ci` passes all six
gates after the merge, with 2,162 tests passed, no failures, one ignored test,
and all 17 WASM-safe crates checked. Three equivalent boolean-expression
cleanups in upstream code are included for Rust 1.95 Clippy. A focused review
found no important proofing merge regressions.

The owner also confirmed manual acceptance of the previous Linux x86_64 `.deb`.
The Mac acceptance above applies to the earlier tested commit; the merged version
has not been retested on Mac or Windows.

### Upstream sync (2026-10-18)

Merged upstream `f2e15cf` (0.8.0, 241 commits after the previous base). Finnish
remains embedded. The adapter includes upstream Czech, Russian and Turkish
availability and grammar. Russian and Turkish checks preserve sentence context
when a paragraph mixes these languages with Finnish. Regression tests cover
backend availability, false sentence-start capitals and UTF-8 issue offsets in
mixed-language paragraphs. The Language dialog keeps inherited proofing choices
and the Finnish integration's table-aware language resolution.

Linux x86_64, Rust 1.95.0: all six `cargo +1.95.0 xtask ci` gates pass,
with 2,803 tests passed, no failures, two ignored tests, and all 17 WASM-safe
crates checked. A sequential proofing run also passes all 211 tests. The merge
includes equivalent match-guard/boolean rewrites for strict Clippy checks.
Independent review found no remaining merge-specific issues after removing a
partial Turkish test dictionary that could interfere with upstream tests.
Mac and Windows runtime checks have not been repeated for this revision.

### Upstream sync (2026-10-22)

Merged upstream `9130181a` (0.10.0, 843 commits after the previous base).
Finnish remains embedded. Mixed Finnish paragraphs preserve British and Canadian
spelling variants and the upstream list-item capitalization rule. The adapter
reports Indonesian dictionary availability and delegates non-Finnish grammar to
the new upstream context-aware dispatcher, removing the older per-language
wrappers. Table-language inheritance also follows upstream's skipped grid columns.
Regression tests cover regional spelling, availability, list context and table
proofing. The new text-box pagination fixture uses explicit filler spacing so its
page counts do not depend on host font metrics; its original assertions remain.
The native workspace suite passed 3,926 tests (four upstream tests ignored).
The corrected fixture also passed independently after review. After adding the
Finnish interface, all six CI gates passed again: 3,932 native tests passed, none
failed, and four upstream tests remained ignored. The interface tests verify
actual Voikko status and suggestions, existing-document preservation, and the
precedence of an explicitly saved proofing default.

## Revision history

| Date | Change | Summary |
| --- | --- | --- |
| 2026-12-30 | minor | Synced upstream v0.22.0 (`e059dd7e`), refreshed vendored craft-proof from craft-libs `c09cc994` and updated the Apple Silicon build recipe |
| 2026-11-27 | minor | Synced upstream release v0.19.1 (`5d658dc0`) with the Finnish interface and embedded Voikko |
| 2026-11-18 | minor | Synced upstream 0.18.1 (`6ef13b2c`) and refreshed vendored craft-proof from craft-libs `93dac78c` with Finnish Voikko support |
| 2026-11-07 | minor | Synced upstream 0.16.0 (`02a802cb`); retained Finnish interface and embedded Voikko with craft-proof vendored from craft-libs `01315d9` |
| 2026-11-02 | minor | Synced upstream 0.14.0 (`fd7f6621`); retained embedded Voikko, regional proofing and Finnish UI through shared catalog migration |
| 2026-10-14 | minor | Synced upstream 0.7.0; retained Finnish and integrated Italian/Croatian routing and upstream spelling optimization |
| 2026-10-13 | minor | Owner confirmed the Mac version works; recorded overall Mac acceptance separately from automated checks and unreported manual details; Windows testing remains pending |
| 2026-10-13 | minor | Recorded native Apple Silicon build, ad-hoc package, offline app automation and visual results; personal acceptance and Windows testing pending |
