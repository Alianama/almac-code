<p align="center">
  <img src="port/assets/icon.png" alt="" width="128" height="128">
</p>

<h1 align="center">Almac Code</h1>

<p align="center">
  Visual Studio Code, rebuilt in Rust, with an Almac look
</p>

<p align="center">
  <a href="#build"><b>Build</b></a>
  &nbsp;·&nbsp;
  <a href="#whats-different">What's different</a>
  &nbsp;·&nbsp;
  <a href="#performance">Performance</a>
  &nbsp;·&nbsp;
  <a href="#coverage">Coverage</a>
  &nbsp;·&nbsp;
  <a href="#translation">Translation</a>
</p>

VS Code 1.150.0 rebuilt as a native app in Rust on [GPUI](https://www.gpui.rs). The workbench, editor and services are Rust; extensions run unchanged in VS Code's own extension host, on Bun, and come from Open VSX. Same keyboard, mouse, settings and extension API as VS Code. VS Code itself is a plain checkout of its release tag that the build reads and never edits.

Almac Code is the editor of the Almac family ([Almac Browruster](https://github.com/Alianama/almac-browruster)), and the successor of [Almac Coderuster](https://github.com/Alianama/almac-coderuster). It is built on [RSCode](https://github.com/rokartur/rscode) by Artur Rok.

Builds for macOS, Linux and Windows.

## What's different

- **Almac themes:** the nine Almac pixel skins as color themes (Preferences: Color Theme): Almac Classic, Classic Dark, Pastel, Midnight, Horror, Gaming, Game Boy, Terminal and Synthwave.
- **Almac branding:** its own name, icon, settings folder (`~/.almac-code`) and URL scheme (`almac-code://`), so it installs next to VS Code and RSCode without sharing their settings.
- Coming from Almac Coderuster: a live view of what Claude Code reads, edits and runs, a Cloud & IaC panel, and built-in Excel, Word and draw.io editors.

## Performance

RSCode, the base of Almac Code, opens the VS Code source (22,408 files) in 0.56 s, is ready in 2.3 s and peaks at about 232 MiB of memory, where VS Code 1.150.0 takes 12.2 s and 1,203 MiB. These are RSCode's own measurements on a Mac Studio (M1 Max): the method, raw samples and tool are in [port/results/benchmark.md](port/results/benchmark.md) and [`port/tools/bench`](port/tools/bench). Almac Code has not been benchmarked on its own yet.

## Coverage

<!-- coverage:start -->
**632 of 633 items done (99%).** 441 of the 442 parts of VS Code 1.150.0 the port covers match upstream 1:1. The other one works, with open gaps listed below. 156 more parts are left out on purpose. A part is one upstream folder: a feature, a service or a built-in extension; a work item is one row of a milestone's work (Linux, Windows, the uplift). Both are counted from the port's ledger, [port/ledger.md](port/ledger.md) and [port/ledger/](port/ledger).

```mermaid
%%{init: {"theme": "base", "themeVariables": {"pie1": "#2da44e", "pie2": "#d4a72c", "pie3": "#cf222e", "pie4": "#8c959f", "pieStrokeColor": "#ffffff", "pieOuterStrokeColor": "#ffffff", "pieSectionTextColor": "#ffffff", "pieLegendTextColor": "#8c959f", "pieTitleTextColor": "#8c959f"}}}%%
pie showData
    "Matches VS Code 1:1" : 441
    "Works, with open gaps" : 1
    "Work items still open" : 0
    "Left out on purpose" : 156
```

<details><summary>By area</summary>

| What | Matches 1:1 | With gaps | Left out | Done |
|---|---:|---:|---:|---|
| Platform services: files, configuration, keybindings, windows, updates | 68 | 1 | 43 | `███████████████████░` 98% |
| Workbench features: debug, Git, terminal, search, settings, extensions view | 73 | 0 | 34 | `████████████████████` 100% |
| Workbench services: editors, views, layout, themes, storage | 67 | 0 | 30 | `████████████████████` 100% |
| Built-in extensions: languages, themes, Git, Markdown, npm | 90 | 0 | 6 | `████████████████████` 100% |
| Extension API: the calls extensions make into the editor | 59 | 0 | 31 | `████████████████████` 100% |
| Editor features: find, folding, suggest, hover, multi-cursor | 57 | 0 | 3 | `████████████████████` 100% |
| Window parts: title bar, activity bar, side bar, panel, status bar | 12 | 0 | 2 | `████████████████████` 100% |
| Extension host: runs unmodified VS Code extensions | 7 | 0 | 0 | `████████████████████` 100% |
| Base library | 0 | 0 | 5 | all left out |
| Whole-app checks: look, memory, no telemetry, Open VSX gallery | 5 | 0 | 0 | `████████████████████` 100% |
| Text editor core: model, view, cursor | 2 | 0 | 2 | `████████████████████` 100% |
| Port-only features: settings import from VS Code | 1 | 0 | 0 | `████████████████████` 100% |
| **All** | **441** | **1** | **156** | `███████████████████░` 99% |

"Matches 1:1" means upstream's tests or a named check against VS Code pass. Parts that work with open gaps, by gap count:

`platform/globalKeybindings` 2.

| Milestone work | Done | Open | Progress |
|---|---:|---:|---|
| M23 Linux | 29 | 0 | `████████████████████` 100% |
| M24 Windows | 36 | 0 | `████████████████████` 100% |
| M21 uplift | 54 | 0 | `████████████████████` 100% |
| M29 uplift | 72 | 0 | `████████████████████` 100% |

</details>
<!-- coverage:end -->

Left out on purpose: AI features, Microsoft services, telemetry, remote and tunnels, by decision ([port/notes.md](port/notes.md)), and upstream's test infrastructure and the Electron process, IPC and DOM layers the native app replaces.

## Translation

<!-- translation:start -->
**1553 of 3177 UI strings of the port go through the display language (48%).** The port takes its translations from the language packs of the 13 languages VS Code 1.150.0 ships, the latest on Open VSX, and ships packs of its own for norsk bokmål, Tiếng Việt (`port/extensions/language-pack-*`). The rest of the UI shows English in every language. A UI string is a string the port shows that equals one of upstream's `localize` messages.

| Language | Pack | Translated |
|---|---|---|
| 中文(繁體) (zh-tw) | 1.148.0 | `█████████░░░░░░░░░░░` 48% |
| 中文(简体) (zh-cn) | 1.148.0 | `█████████░░░░░░░░░░░` 48% |
| 日本語 (ja) | 1.148.0 | `█████████░░░░░░░░░░░` 48% |
| 한국어 (ko) | 1.148.0 | `█████████░░░░░░░░░░░` 48% |
| Deutsch (de) | 1.148.0 | `█████████░░░░░░░░░░░` 48% |
| français (fr) | 1.148.0 | `█████████░░░░░░░░░░░` 48% |
| español (es) | 1.148.0 | `█████████░░░░░░░░░░░` 48% |
| русский (ru) | 1.148.0 | `█████████░░░░░░░░░░░` 48% |
| italiano (it) | 1.148.0 | `█████████░░░░░░░░░░░` 48% |
| português (Brasil) (pt-br) | 1.148.0 | `█████████░░░░░░░░░░░` 48% |
| Türkçe (tr) | 1.148.0 | `█████████░░░░░░░░░░░` 48% |
| čeština (cs) | 1.148.0 | `█████████░░░░░░░░░░░` 48% |
| polski (pl) | 1.148.0 | `█████████░░░░░░░░░░░` 48% |
| norsk bokmål (nb) | 1.0.0 | `█████████░░░░░░░░░░░` 48% |
| Tiếng Việt (vi) | 1.0.0 | `█████████░░░░░░░░░░░` 48% |
<!-- translation:end -->

## Download

There are no Almac Code releases yet: build it from source below. Releases will be on [GitHub Releases](https://github.com/Alianama/almac-code/releases).

## Build

Rust (stable) with [cargo-gc](https://cargo-gc.leostera.dev) 0.2.0, [Bun](https://bun.sh) 1.4.5, Node.js 24 and [Zig](https://ziglang.org) 0.17 (it builds the terminal's libghostty-vt):

```sh
git clone --branch 1.150.0 --depth 1 https://github.com/microsoft/vscode upstream
(cd upstream && npx -y pnpm@12.16.0 install && npx -y pnpm@12.16.0 run compile)
cargo install cargo-gc --version 0.2.0 --locked
bun port/tools/build-exthost
(cd native && cargo gc build --release -p app)
native/target/release/almac-code
```

[CI](.github/workflows/ci.yml) runs the ledger, README coverage and license checks, and `cargo test --workspace` on macOS arm64 and Linux x64 and arm64, on every push to main and pull request. Windows runs by hand in [windows.yml](.github/workflows/windows.yml) while it is paused.

`port/tools/package-app` (macOS) and `port/tools/package-linux` make the release app. How the work is tracked and checked: [CONTRIBUTING.md](CONTRIBUTING.md). Security issues: [SECURITY.md](SECURITY.md). Community rules: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## License

[Apache-2.0](LICENSE.txt). Almac Code by Alianama, based on RSCode by Artur Rok, derived from VS Code by Microsoft, whose MIT notice [NOTICE.txt](NOTICE.txt) keeps. The Almac themes are MIT. Third-party notices: VS Code's `ThirdPartyNotices.txt` in `upstream/`, which the packaged app ships with the licenses of the packages it adds.

<sub>Not affiliated with Microsoft or with RSCode. Visual Studio Code is a trademark of Microsoft.</sub>
