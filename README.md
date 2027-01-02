# Awesome Blood [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome resources for Blood, the programming language by Anomaly, the team behind OpenCode.

[![Blood GitHub stars](https://img.shields.io/github/stars/anomalyco/blood?style=flat-square&logo=github)](https://github.com/anomalyco/blood)

Blood is a general-purpose programming language that compiles to native code and WebAssembly. Its first public release was on December 22, 2026, and it is available under the MIT license. According to the [official repository](https://github.com/anomalyco/blood) and its documentation, its main features include:

- Compile-time ownership checks, with no garbage collector and no lifetime parameters.
- Typed effects: functions declare the services they use with `needs` and their errors with `fails`, as described in the [effects guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/effects.md).
- A [compiler written in Blood](https://github.com/anomalyco/blood/blob/dev/compiler/README.md).
- Incremental checking. Anomaly reports that, in its own 3.6 million lines, checking a one-line change to a compiler function took about 0.2 seconds.
- Structured concurrency, compile-time code generation and built-in testing.

> [!NOTE]
> Blood is early pre-alpha and has no backward compatibility before 1.0. Its pure-Blood cryptography and TLS are unaudited. See the [official notes](https://github.com/anomalyco/blood#cryptography-and-tls).

This is an unofficial list.

## Contents

- [Official](#official)
- [Learning](#learning)
  - [Tutorials and Guides](#tutorials-and-guides)
  - [Articles](#articles)
  - [Videos](#videos)
- [Tooling](#tooling)
- [Libraries & Projects](#libraries--projects)
  - [Libraries](#libraries)
  - [Applications](#applications)
- [Community](#community)
- [Related](#related)
- [Unrelated Projects](#unrelated-projects)
- [Contributing](#contributing)

## Official

- [Blood](https://github.com/anomalyco/blood) [![GitHub stars](https://img.shields.io/github/stars/anomalyco/blood?style=flat-square&logo=github)](https://github.com/anomalyco/blood) - Source code of the language, its compiler, standard library and tools.
- [Website](https://blood-lang.org/) - Overview of the language and official installation instructions.
- [Getting Started](https://github.com/anomalyco/blood#get-started) - Installation steps and supported platforms.
- [Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/README.md) - Official guides to the language, ownership, effects, testing, concurrency and more.
- [Effects Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/effects.md) - How functions declare services with `needs` and errors with `fails`, and how tests replace services with `provide`.
- [Ownership Rules](https://github.com/anomalyco/blood/blob/dev/docs/features/ownership-spec.md) - Specification of the rules enforced by the ownership checker.
- [Compiler](https://github.com/anomalyco/blood/blob/dev/compiler/README.md) - Source and overview of the compiler, which is written in Blood.
- [Releases](https://github.com/anomalyco/blood/releases) - Prebuilt toolchains and release notes.
- [Changelog](https://blood-lang.org/changelog.html) - History of changes to the language and its toolchain.
- [Blood Playground](https://build-on-blood.github.io/blood-playground/) - Unofficial browser playground for trying Blood without installing it.
- [Benchmarks](https://github.com/anomalyco/blood-benchmarks) [![GitHub stars](https://img.shields.io/github/stars/anomalyco/blood-benchmarks?style=flat-square&logo=github)](https://github.com/anomalyco/blood-benchmarks) - Anomaly's reproducible benchmark suite comparing Blood with other languages.

## Learning

### Tutorials and Guides

- [Examples](https://github.com/anomalyco/blood/blob/dev/examples/README.md) - Small official programs demonstrating the language.
- [Blood Playbook](https://github.com/umeramin-durrani/blood-playbook) [![GitHub stars](https://img.shields.io/github/stars/umeramin-durrani/blood-playbook?style=flat-square&logo=github)](https://github.com/umeramin-durrani/blood-playbook) - Unofficial plain-English tutorials and templates, with checks of the claims made at launch.
- [Hands-on Blood Tutorial](https://github.com/davidamunga/blood-playground) [![GitHub stars](https://img.shields.io/github/stars/davidamunga/blood-playground?style=flat-square&logo=github)](https://github.com/davidamunga/blood-playground) - Lessons with tests that end with a command-line program and an HTTP server.
- [Rust to Blood](https://github.com/FrancescoXX/rust-to-blood) [![GitHub stars](https://img.shields.io/github/stars/FrancescoXX/rust-to-blood?style=flat-square&logo=github)](https://github.com/FrancescoXX/rust-to-blood) - Side-by-side examples and benchmarks for Rust developers.
- [Learn Blood](https://blood.so/learn/) - Community book and lessons covering borrowing, effects, testing and concurrency.
- [Blood for Coding Agents](https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md) - Official instructions for coding agents that write Blood.
- [Learn Blood Syntax by Building a Quiz Scorer](https://gauab.com/en/articles/blood-programming-language-syntax-quiz) - GAUAB tutorial on functions, enums, pattern matching, structs and tests.
- [Testing a Quiz Deadline with Blood's Typed Effects](https://gauab.com/en/articles/blood-typed-effects-clock-testing) - GAUAB guide to typed effects, fixed clocks, failures and property tests.

### Articles

- [Blood, Anomaly's New Systems Language, Explained](https://radixical.com/blood-language-self-hosted-compiler) - Overview of the language, its compiler and early projects, with independent tests.
- [Blood Programming Language: A First Hands-on Look](https://www.bitdoze.com/blood-programming-language/) - Walkthrough of installation, testing, native UI and WebAssembly builds.
- [Testing Blood, the New Language from OpenCode's Makers](https://news.sulat.com/2026/12/23/blood-compiler/) - Evaluation of how AI models write Blood code and how the results perform.
- [Blood vs Go and Rust](https://www.bwplotka.dev/2026/blood-microbenchmarks-benchstat/) - Independent performance comparison of Blood, Go and Rust.
- [A Database Written in Blood](https://clickhouse.com/blog/a-database-written-in-blood) - ClickHouse article about a database written in Blood.

### Videos

- [I Tried Blood, the New Programming Language, as a Rust Developer](https://youtu.be/5e0Uw1mBAN8) - Francesco Ciulla compares Blood and Rust and builds a small command-line project.
- [Blood Programming Language for Agents in 6 Minutes](https://www.youtube.com/watch?v=tF1XM_RmHCI) - Developers Digest installs Blood, reruns a benchmark and explains its main features.

## Tooling

- [Editor Support](https://github.com/anomalyco/blood/blob/dev/editors/README.md) - Official setup for VS Code, Zed, Neovim and Sublime Text, and documentation for the built-in `blood lsp` language server.
- [Tree-sitter Grammar](https://github.com/anomalyco/tree-sitter-blood) [![GitHub stars](https://img.shields.io/github/stars/anomalyco/tree-sitter-blood?style=flat-square&logo=github)](https://github.com/anomalyco/tree-sitter-blood) - Tree-sitter grammar and generated parser for Blood.
- [TextMate and VS Code](https://github.com/anomalyco/blood/blob/dev/editors/textmate/README.md) - TextMate grammar, VS Code extension and debugger setup.
- [Packages](https://github.com/anomalyco/blood/blob/dev/docs/guide/packages.md) - Built-in package management with `package.blood` and `blood pkg`.
- [Compiler Workflow](https://github.com/anomalyco/blood/blob/dev/docs/compiler-workflow.md) - Working with the compiler and managing its cache.
- [Targets](https://github.com/anomalyco/blood/blob/dev/docs/targets.md) - Compilation targets and their configuration.
- [IntelliJ Blood](https://github.com/jonnyzzz/ij-blood) [![GitHub stars](https://img.shields.io/github/stars/jonnyzzz/ij-blood?style=flat-square&logo=github)](https://github.com/jonnyzzz/ij-blood) - Unofficial Blood plugin for IntelliJ-based IDEs.
- [Blood Zed](https://github.com/WillCraig/blood-zed) [![GitHub stars](https://img.shields.io/github/stars/WillCraig/blood-zed?style=flat-square&logo=github)](https://github.com/WillCraig/blood-zed) - Community Zed extension with syntax highlighting, language server support, tasks and runnable tests.
- [bloodfmt](https://github.com/devalade/bloodfmt) [![GitHub stars](https://img.shields.io/github/stars/devalade/bloodfmt?style=flat-square&logo=github)](https://github.com/devalade/bloodfmt) - Source formatter written in Blood.
- [Blood Scanner](https://github.com/hashgraph-online/blood-scanner) [![GitHub stars](https://img.shields.io/github/stars/hashgraph-online/blood-scanner?style=flat-square&logo=github)](https://github.com/hashgraph-online/blood-scanner) - Security scanner and linter for Blood projects.
- [Cells](https://github.com/R3DIANCE/cells) [![GitHub stars](https://img.shields.io/github/stars/R3DIANCE/cells?style=flat-square&logo=github)](https://github.com/R3DIANCE/cells) - Searchable community index of Blood packages.
- [Blood Bank](https://github.com/consolelabs/bloodbank) [![GitHub stars](https://img.shields.io/github/stars/consolelabs/bloodbank?style=flat-square&logo=github)](https://github.com/consolelabs/bloodbank) - Directory of Blood packages that checks whether each one installs and type-checks.
- [FLM](https://github.com/dev1lsconf/flm-harness) [![GitHub stars](https://img.shields.io/github/stars/dev1lsconf/flm-harness?style=flat-square&logo=github)](https://github.com/dev1lsconf/flm-harness) - Terminal agent harness written in Blood, with a TUI, streaming and local tools that require permission.
- [BloodRAG](https://github.com/KnightShadows/BloodRAG) [![GitHub stars](https://img.shields.io/github/stars/KnightShadows/BloodRAG?style=flat-square&logo=github)](https://github.com/KnightShadows/BloodRAG) - Local code and documentation RAG and web-extraction MCP server written in Blood.
- [Blood Impact](https://github.com/arsyadal/blood-impact) [![GitHub stars](https://img.shields.io/github/stars/arsyadal/blood-impact?style=flat-square&logo=github)](https://github.com/arsyadal/blood-impact) - Local MCP server that reports a Blood function's signature, callers and selected tests before a change.

## Libraries & Projects

### Libraries

- [Standard Library](https://github.com/anomalyco/blood/tree/dev/std) - Official standard library.
- [First-party Packages](https://github.com/anomalyco/blood/tree/dev/pkg) - Official packages for native UI, SQL, HTTP and more.
- [BloodDB](https://github.com/0xkernveil/BloodDB) [![GitHub stars](https://img.shields.io/github/stars/0xkernveil/BloodDB?style=flat-square&logo=github)](https://github.com/0xkernveil/BloodDB) - Embedded database with Git-style branches, merges and vector search.
- [bgpu](https://github.com/Joseluk/bgpu) [![GitHub stars](https://img.shields.io/github/stars/Joseluk/bgpu?style=flat-square&logo=github)](https://github.com/Joseluk/bgpu) - Cross-platform graphics API written in Blood, based on wgpu.
- [Blood Native](https://github.com/erkamyaman/blood-native) [![GitHub stars](https://img.shields.io/github/stars/erkamyaman/blood-native?style=flat-square&logo=github)](https://github.com/erkamyaman/blood-native) - Framework for building iOS and Android apps in Blood with Expo.
- [Blust](https://github.com/amragaey/blust) [![GitHub stars](https://img.shields.io/github/stars/amragaey/blust?style=flat-square&logo=github)](https://github.com/amragaey/blust) - Web framework for building HTTP APIs in Blood.
- [ThreeBlood](https://github.com/ThreeNativeHQ/threeblood) [![GitHub stars](https://img.shields.io/github/stars/ThreeNativeHQ/threeblood?style=flat-square&logo=github)](https://github.com/ThreeNativeHQ/threeblood) - Three.js-style API for Blood, targeting the browser and native platforms.
- [hemoglob](https://github.com/Twigpine/hemoglob) [![GitHub stars](https://img.shields.io/github/stars/Twigpine/hemoglob?style=flat-square&logo=github)](https://github.com/Twigpine/hemoglob) - Unofficial Blood port of the minimatch glob-matching library.
- [blood-uuid](https://github.com/nx2io/blood-uuid) [![GitHub stars](https://img.shields.io/github/stars/nx2io/blood-uuid?style=flat-square&logo=github)](https://github.com/nx2io/blood-uuid) - Generates, parses and orders RFC 9562 UUIDs, including v4, v5 and v7.
- [html-to-docx for Blood](https://github.com/TurboDocx/html-to-docx-blood) [![GitHub stars](https://img.shields.io/github/stars/TurboDocx/html-to-docx-blood?style=flat-square&logo=github)](https://github.com/TurboDocx/html-to-docx-blood) - Converts HTML into Word documents; a Blood port of TurboDocx html-to-docx.
- [Noble Blood](https://github.com/tunnckoCoreHQ/noble-blood) [![GitHub stars](https://img.shields.io/github/stars/tunnckoCoreHQ/noble-blood?style=flat-square&logo=github)](https://github.com/tunnckoCoreHQ/noble-blood) - Cryptography library for Blood with hashes, curves, signatures, encryption and post-quantum key exchange.
- [Bleam](https://github.com/dl-alexandre/bleam) [![GitHub stars](https://img.shields.io/github/stars/dl-alexandre/bleam?style=flat-square&logo=github)](https://github.com/dl-alexandre/bleam) - Experimental BEAM runtime written in Blood that runs compiled Erlang and Elixir modules.

### Applications

- [Official Apps](https://github.com/anomalyco/blood/tree/dev/apps) - Command-line tools written in Blood, including `bgrep`, `bfd` and `bjq`.
- [Bloodshot](https://github.com/anomalyco/bloodshot) [![GitHub stars](https://img.shields.io/github/stars/anomalyco/bloodshot?style=flat-square&logo=github)](https://github.com/anomalyco/bloodshot) - Code-first film studio written in Blood.
- [Switchblade](https://github.com/anomalyco/switchblade) [![GitHub stars](https://img.shields.io/github/stars/anomalyco/switchblade?style=flat-square&logo=github)](https://github.com/anomalyco/switchblade) - Native keyboard launcher for macOS, Windows and Linux.
- [Blood Browser](https://github.com/context-dot-dev/blood-browser) [![GitHub stars](https://img.shields.io/github/stars/context-dot-dev/blood-browser?style=flat-square&logo=github)](https://github.com/context-dot-dev/blood-browser) - Headless browser written from scratch, with automation support for Playwright, Puppeteer, Selenium and MCP.
- [Bloom](https://github.com/R44VC0RP/bloom) [![GitHub stars](https://img.shields.io/github/stars/R44VC0RP/bloom?style=flat-square&logo=github)](https://github.com/R44VC0RP/bloom) - DOOM's shareware episode rewritten in Blood and compiled to WebAssembly.
- [BOOM](https://github.com/dynodevv/BOOM) [![GitHub stars](https://img.shields.io/github/stars/dynodevv/BOOM?style=flat-square&logo=github)](https://github.com/dynodevv/BOOM) - Rewrite of DOOM from scratch in Blood.
- [Marrow](https://github.com/MarrowMC/marrow) [![GitHub stars](https://img.shields.io/github/stars/MarrowMC/marrow?style=flat-square&logo=github)](https://github.com/MarrowMC/marrow) - Standalone Minecraft mod loader with live reload and headless testing.
- [Transfuse](https://github.com/s-kris/transfuse) [![GitHub stars](https://img.shields.io/github/stars/s-kris/transfuse?style=flat-square&logo=github)](https://github.com/s-kris/transfuse) - Cross-platform API client that imports Postman and Bruno collections.
- [llama.blood by Heman10x-NGU](https://github.com/Heman10x-NGU/llama.blood) [![GitHub stars](https://img.shields.io/github/stars/Heman10x-NGU/llama.blood?style=flat-square&logo=github)](https://github.com/Heman10x-NGU/llama.blood) - LLM inference engine written in Blood for Apple Metal and NVIDIA CUDA.
- [llama.blood by elberacasa](https://github.com/elberacasa/llama.blood) [![GitHub stars](https://img.shields.io/github/stars/elberacasa/llama.blood?style=flat-square&logo=github)](https://github.com/elberacasa/llama.blood) - GGUF inference engine written in pure Blood.
- [microgpt-blood](https://github.com/vixhal-baraiya/microgpt-blood) [![GitHub stars](https://img.shields.io/github/stars/vixhal-baraiya/microgpt-blood?style=flat-square&logo=github)](https://github.com/vixhal-baraiya/microgpt-blood) - Pure Blood implementation of a small GPT for training and inference.
- [Tian Dao](https://github.com/iyihuyluruh-arch/TianDao) [![GitHub stars](https://img.shields.io/github/stars/iyihuyluruh-arch/TianDao?style=flat-square&logo=github)](https://github.com/iyihuyluruh-arch/TianDao) - Native Windows multi-agent environment built in Blood with a thin Win32 layer.
- [Obseis](https://github.com/st-audio/obseis) [![GitHub stars](https://img.shields.io/github/stars/st-audio/obseis?style=flat-square&logo=github)](https://github.com/st-audio/obseis) - OB-6 polyphonic analog synthesizer emulation written in Blood, as VST3, CLAP, AUv2 and a standalone app.
- [Plasmanet](https://github.com/scoegrams/plasmanet) [![GitHub stars](https://img.shields.io/github/stars/scoegrams/plasmanet?style=flat-square&logo=github)](https://github.com/scoegrams/plasmanet) - Local network that shows public Blood repositories as buildings in a city.
- [BloodOS](https://github.com/0xLulzSec/bloodos) [![GitHub stars](https://img.shields.io/github/stars/0xLulzSec/bloodos?style=flat-square&logo=github)](https://github.com/0xLulzSec/bloodos) - x86_64 operating system whose kernel is written almost entirely in Blood.
- [BloodASR](https://github.com/SaddexRnx/BloodASR) [![GitHub stars](https://img.shields.io/github/stars/SaddexRnx/BloodASR?style=flat-square&logo=github)](https://github.com/SaddexRnx/BloodASR) - Offline speech-to-text for Windows, Android and the browser, written in Blood.
- [cohere-transcribe.blood](https://github.com/tristan-mcinnis/cohere-transcribe.blood) [![GitHub stars](https://img.shields.io/github/stars/tristan-mcinnis/cohere-transcribe.blood?style=flat-square&logo=github)](https://github.com/tristan-mcinnis/cohere-transcribe.blood) - Offline multilingual speech-to-text engine for Cohere Transcribe 2.0 Nano, written in Blood for Apple Metal.
- [Plasma](https://github.com/NOOB-3301/Plasma) [![GitHub stars](https://img.shields.io/github/stars/NOOB-3301/Plasma?style=flat-square&logo=github)](https://github.com/NOOB-3301/Plasma) - Small headless browser for coding agents and end-to-end tests, written from scratch in Blood.
- [Blood Notes](https://github.com/exclude-barrier/BloodNotes) [![GitHub stars](https://img.shields.io/github/stars/exclude-barrier/BloodNotes?style=flat-square&logo=github)](https://github.com/exclude-barrier/BloodNotes) - Native notes app for Windows and Linux, written in Blood, with local storage and no account.
- [Relembra](https://github.com/mneves75/relembra-blood) [![GitHub stars](https://img.shields.io/github/stars/mneves75/relembra-blood?style=flat-square&logo=github)](https://github.com/mneves75/relembra-blood) - Permanent memory and MCP server for coding agents, ported to Blood, with SQLite or PostgreSQL storage.
- [Open Candle](https://github.com/pedroberaldo87/OpenCandle) [![GitHub stars](https://img.shields.io/github/stars/pedroberaldo87/OpenCandle?style=flat-square&logo=github)](https://github.com/pedroberaldo87/OpenCandle) - Browser candle simulator whose engine is written in Blood and compiled to WebAssembly.
- [BloodmarQ](https://github.com/SwonDev/BloodmarQ) [![GitHub stars](https://img.shields.io/github/stars/SwonDev/BloodmarQ?style=flat-square&logo=github)](https://github.com/SwonDev/BloodmarQ) - Native macOS bookmark and reading library written in Blood, with local semantic search.
- [Holmes](https://github.com/jjeremycai/holmes) [![GitHub stars](https://img.shields.io/github/stars/jjeremycai/holmes?style=flat-square&logo=github)](https://github.com/jjeremycai/holmes) - Agent that reads an X feed, writes a digest and posts only approved text; the standalone server is written in Blood.
- [SkylightEngine](https://github.com/de-Flash/SkylightEngine) [![GitHub stars](https://img.shields.io/github/stars/de-Flash/SkylightEngine?style=flat-square&logo=github)](https://github.com/de-Flash/SkylightEngine) - Browser 2D game maker whose game rules run in a WebAssembly module written in Blood.
- [Bondi](https://github.com/facuuurz/blood-bondi) [![GitHub stars](https://img.shields.io/github/stars/facuuurz/blood-bondi?style=flat-square&logo=github)](https://github.com/facuuurz/blood-bondi) - Bus-driving game on real Buenos Aires streets, with game logic written in Blood and compiled to WebAssembly.
- [croc-bleed](https://github.com/LogicIncZo/croc-bleed) [![GitHub stars](https://img.shields.io/github/stars/LogicIncZo/croc-bleed?style=flat-square&logo=github)](https://github.com/LogicIncZo/croc-bleed) - Clean-room Blood implementation of the croc end-to-end encrypted file-transfer protocol.
- [AIMP Bridge](https://github.com/kaisersong/aimp-bridge) [![GitHub stars](https://img.shields.io/github/stars/kaisersong/aimp-bridge?style=flat-square&logo=github)](https://github.com/kaisersong/aimp-bridge) - Local bridge, CLI and MCP server for AIMP Network, with protocol decisions and permission checks written in Blood.
- [BloodLineGate](https://www.tzar.tech/bloodlinegate) - API gateway written in Blood Lang that imports routes from Kong, Traefik, APISIX and Spring Cloud Gateway.
- [Coldblood](https://github.com/0motionguy/coldblood) [![GitHub stars](https://img.shields.io/github/stars/0motionguy/coldblood?style=flat-square&logo=github)](https://github.com/0motionguy/coldblood) - Turns web pages, PDFs and Office files into Markdown and crawls websites; its engines are Blood, built to WebAssembly.

## Community

- [Discord](https://discord.gg/blood-lang) - Community server linked from the official website.
- [Issues](https://github.com/anomalyco/blood/issues) - Bug reports and ideas for the language.
- [Blood on X](https://x.com/blood_lang) - X account for the Blood programming language.
- [Anomaly on X](https://x.com/anomalyco) - X account of Anomaly, the team behind Blood and OpenCode.
- [Kit Langton on X](https://x.com/kitlangton) - X account of the creator of Blood.
- [Hacker News: The Blood Programming Language](https://news.ycombinator.com/item?id=51013015) - Launch discussion of the language.
- [Hacker News: Blood Microbenchmarks](https://news.ycombinator.com/item?id=51131852) - Discussion of independent benchmarks comparing Blood, Go and Rust.
- [Blood Watch](https://blood-watch.kit-langton.workers.dev/) - Tracker of public Blood repositories on GitHub.
- [Use Blood](https://useblood.dev/category/official/) - Directory of Blood resources.
- [Awesome Blood by FrancescoXX](https://github.com/FrancescoXX/awesome-blood) [![GitHub stars](https://img.shields.io/github/stars/FrancescoXX/awesome-blood?style=flat-square&logo=github)](https://github.com/FrancescoXX/awesome-blood) - Another curated list of Blood projects, libraries, tools and resources.
- [Awesome Blood Agents](https://github.com/yanstd888/awesome-blood-agents) [![GitHub stars](https://img.shields.io/github/stars/yanstd888/awesome-blood-agents?style=flat-square&logo=github)](https://github.com/yanstd888/awesome-blood-agents) - Curated list of agent and AI infrastructure projects written in Blood.
- [Blood apps](https://blood-apps.org/) - Directory of open-source apps, tools and libraries built with Blood.

## Related

- [Koka](https://github.com/koka-lang/koka) [![GitHub stars](https://img.shields.io/github/stars/koka-lang/koka?style=flat-square&logo=github)](https://github.com/koka-lang/koka) - Strongly typed functional language with effect types and handlers.
- [Effekt](https://github.com/effekt-lang/effekt) [![GitHub stars](https://img.shields.io/github/stars/effekt-lang/effekt?style=flat-square&logo=github)](https://github.com/effekt-lang/effekt) - Language with lexical effect handlers and effect polymorphism.
- [Unison](https://github.com/unisonweb/unison) [![GitHub stars](https://img.shields.io/github/stars/unisonweb/unison?style=flat-square&logo=github)](https://github.com/unisonweb/unison) - Statically typed functional language with type inference, an effect system and content-addressed code.
- [Roc](https://github.com/roc-lang/roc) [![GitHub stars](https://img.shields.io/github/stars/roc-lang/roc?style=flat-square&logo=github)](https://github.com/roc-lang/roc) - Fast, friendly functional language.

## Unrelated Projects

Other projects share the name. The [Blood research compiler by jkindrix](https://github.com/jkindrix/blood) is a separate project and is not affiliated with Anomaly's Blood.

## Contributing

Contributions are welcome. Please suggest resources that are specifically about Anomaly's Blood language.

- Check that the resource is not already listed.
- Add one resource per pull request, in the most relevant section.
- Use the format `- [Name](link) - Description.`, with a short, factual description.
- For a GitHub repository, add a live stars badge from shields.io after the link.
- Make sure the link works and that the description matches the resource.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this work under [CC0 1.0](LICENSE).
