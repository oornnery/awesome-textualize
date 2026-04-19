<!--lint disable awesome-git-repo-age-->
<p align="center">
  <br />
    <img src="media/awesome-textualize.svg" width="100%" alt="Awesome Textualize"/>
  <br />
</p>

# Awesome Textualize

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome) [![GitHub Actions status](https://github.com/oornnery/awesome-textualize/actions/workflows/lint.yml/badge.svg)](https://github.com/oornnery/awesome-textualize/actions/workflows/lint.yml) [![GitHub stars](https://img.shields.io/github/stars/oornnery/awesome-textualize?style=flat-square&label=stars)](https://github.com/oornnery/awesome-textualize)

A curated list of awesome projects, libraries, and resources for the [Textualize](https://www.textualize.io/) ecosystem -- [Textual](https://github.com/Textualize/textual), [Rich](https://github.com/Textualize/rich), and community.

## Contents

- [Official Projects](#official-projects)
- [Libraries & Widgets](#libraries--widgets)
- [Developer Tools](#developer-tools)
- [System & Infrastructure](#system--infrastructure)
- [Productivity & Task Management](#productivity--task-management)
- [Data & Databases](#data--databases)
- [File Management & Search](#file-management--search)
- [Communication & AI](#communication--ai)
- [Creative & Fun](#creative--fun)
- [Learning & Tutorials](#learning--tutorials)
- [Testing & Dev Tools](#testing--dev-tools)
- [Misc & Specialized](#misc--specialized)
- [Resources](#resources)
- [Contributing](#contributing)
- [License](#license)

---

## Official Projects

Projects maintained by the Textualize organization.

- [Frogmouth](https://github.com/Textualize/frogmouth) - Markdown browser for your terminal.
- [Rich](https://github.com/Textualize/rich) - Terminal formatting library: tables, progress bars, trees, syntax highlighting.
- [Rich CLI](https://github.com/Textualize/rich-cli) - Rich output from the command line. Syntax highlighting for many file types.
- [Textual](https://github.com/Textualize/textual) - Application framework for Python. Build sophisticated TUIs with a simple API.
- [Textual Serve](https://github.com/Textualize/textual-serve) - Serve Textual apps locally in the browser (self-hosted).
- [Textual Web](https://github.com/Textualize/textual-web) - Run TUIs and terminals in the browser (cloud-hosted).
- [Toolong](https://github.com/Textualize/toolong) - View, tail, merge, and search log files (plus JSONL).
- [Trogon](https://github.com/Textualize/trogon) - Turn Click CLIs into powerful terminal applications.

## Libraries & Widgets

Libraries, widgets, and components for building Textual applications. These are packages you import, not standalone apps.

- [Autocomplete](https://github.com/darrenburns/textual-autocomplete) - Dropdown autocomplete for Textual apps.
- [Canvas](https://github.com/davep/textual-canvas) - Character-based canvas widget.
- [Netext](https://github.com/mahrz24/netext) - Graph/network rendering library for the terminal. Integrates with NetworkX.
- [Color Matic](https://github.com/edward-jazzhands/textual-coloromatic) - Color editor widget.
- [Color Picker](https://github.com/TomJGooding/textual-colorpicker) - Color picker widget.
- [Date Picker](https://github.com/mitosch/textual-datepicker) - Date picker widget.
- [Dialog](https://github.com/driscollis/textual-cogs) - Dialog widgets and cogs.
- [Effects](https://github.com/ggozad/textualeffects) - Visual effects for Textual apps.
- [File Drop](https://github.com/agmmnn/textual-filedrop) - Drag and drop file support.
- [Fluxtual](https://github.com/firedotguy/fluxtual) - Flutter-like layout for Textual.
- [Forms](https://github.com/holdenweb/textual-wtf) - Form widgets (What The Forms).
- [FS Picker](https://github.com/davep/textual-fspicker) - Filesystem picker widget for Textual apps.
- [Hires Canvas](https://github.com/davidfokkema/textual-hires-canvas) - High-resolution canvas widget.
- [Image](https://github.com/lnqs/textual-image) - Display images in Textual apps.
- [Palettepal](https://github.com/cdelker/palettepal) - Color palette editor and generator.
- [PDF](https://github.com/NSPC911/textual-pdf) - View PDFs in Textual apps.
- [Pixels](https://github.com/darrenburns/rich-pixels) - Pixel and ASCII art display (Rich-compatible).
- [Plotext](https://github.com/Textualize/textual-plotext) - Plotext plotting widget wrapper.
- [QR Code](https://github.com/davep/textual-qrcode) - Generate QR codes in Textual apps.
- [RichColorPicker](https://github.com/PlusPlusMan/RichColorPicker) - Rich color picker.
- [Shell](https://github.com/Jason-Lawrence/textual-shell) - Embed a shell in Textual apps.
- [Slide Container](https://github.com/edward-jazzhands/textual-slidecontainer) - Sidebar and container widget.
- [Slider](https://github.com/TomJGooding/textual-slider) - Slider widget.
- [Snowfall](https://github.com/lllama/textual-snowfall) - Snow animation effect.
- [Speedups](https://github.com/willmcgugan/textual-speedups) - Performance boosters for Textual.
- [Tags](https://github.com/Zaloog/textual-tags) - Tag widget.
- [Terminal](https://github.com/mitosch/textual-terminal) - Embed a terminal emulator in Textual apps.
- [Textual Astview](https://github.com/davep/textual-astview) - Python AST viewing widget library.
- [Textual Countdown](https://github.com/davep/textual-countdown) - Visual countdown timer widget.
- [Textual Dad Joke](https://github.com/davep/textual-dad-joke) - Dad joke widget.
- [Textual Pandas](https://github.com/dannywade/textual-pandas) - Pandas DataFrame display widget.
- [Textual Universal DirectoryTree](https://github.com/juftin/textual-universal-directorytree) - Remote filesystem DirectoryTree widget.
- [Time Piece](https://github.com/ddkasa/textual-timepiece) - Time and clock widget.
- [TTY](https://github.com/ttygroup/textual-tty) - Terminal emulator widget (VT100/XTerm).
- [Tuilwindcss](https://github.com/koaning/tuilwindcss) - Tailwind-inspired CSS utility classes for Textual.
- [Video](https://github.com/firedotguy/textual-video) - Play videos in Textual apps.
- [Zandev Widgets](https://github.com/ZandevOxford/zandev_textual_widgets) - Custom widget collection.

## Developer Tools

Standalone applications for developers: IDEs, debuggers, viewers, and utilities.

- [Browsr](https://github.com/juftin/browsr) - Pleasant file explorer for the terminal.
- [Django-TUI](https://github.com/anze3db/django-tui) - Inspect and run Django commands in a TUI.
- [Dunk](https://github.com/darrenburns/dunk) - Prettier Git diffs in the terminal.
- [Gtraceroute](https://github.com/LeviBorodenko/gtraceroute) - Graphical network diagnostics tool.
- [Harlequin](https://github.com/tconbeer/harlequin) - The DuckDB/SQL IDE for your terminal.
- [Hexabyte](https://github.com/thetacom/hexabyte) - Modern, modular TUI hex editor.
- [HTTP TUI](https://github.com/treyhunner/http-tui) - HTTP testing client.
- [ISD](https://github.com/kainctl/isd) - Interactive systemd unit manager.
- [Jira TUI](https://github.com/whyisdifficult/jiratui) - Jira client for the terminal.
- [Logmerger](https://github.com/ptmcg/logmerger) - View multiple log files with a merged timeline.
- [Memray](https://github.com/bloomberg/memray) - Python memory profiler with live TUI mode.
- [LSP Devtools](https://github.com/swyddfa/lsp-devtools) - Tooling for working with language servers and clients.
- [Moulti](https://github.com/xavierog/moulti) - CLI-driven TUI that organizes script output into collapsible steps.
- [Posting](https://github.com/darrenburns/posting) - Beautiful terminal API client (Postman-like).
- [Prune-envs](https://github.com/davidfokkema/prune-envs) - Conda environment pruner.
- [Shira](https://github.com/darrenburns/shira) - Python object inspector.
- [Spiel](https://github.com/JoshKarpel/spiel) - Terminal-based presentation tool.
- [sqlit](https://github.com/Maxteabag/sqlit) - The lazygit of SQL databases. Supports 20+ databases.
- [SWE-agent](https://github.com/SWE-agent/mini-swe-agent) - Mini software engineering agent.
- [Terraform TUI](https://github.com/idoavrah/terraform-tui) - Terraform management TUI.
- [Textual Code](https://github.com/rishubil/textual-code) - Code viewer in the terminal.
- [Vignore](https://github.com/james4ever0/vignore) - Gitignore visualizer.

## System & Infrastructure

Standalone tools for monitoring, managing, and inspecting systems and services.

- [Blueutil TUI](https://github.com/Zaloog/blueutil-tui) - Bluetooth Low Energy scanner.
- [DC Metro](https://github.com/HarunFeraidon/dcmetro) - Live transit info client for DC Metro.
- [Dolphie](https://github.com/charles-001/dolphie) - Real-time MySQL/MariaDB & ProxySQL monitoring.
- [PBS TUI](https://github.com/saforem2/pbs-tui) - PBS Pro scheduler TUI for HPC clusters.
- [Pocker](https://github.com/pommee/Pocker) - Docker management TUI. View containers, logs, stats.
- [SSHaMan](https://github.com/cornyhorse/sshaman) - SSH connection management tool.
- [SSH Click](https://github.com/karlot/sshclick) - SSH connection manager.
- [SuricataLog](https://github.com/josevnz/SuricataLog) - Suricata log parser and viewer.
- [Textual Prometheus](https://github.com/UmBsublime/textual-prometheus) - Prometheus/Thanos API plotter.
- [TuiRedis](https://github.com/Wooden-Robot/TuiRedis) - Redis management TUI with key browser and CRUD.
- [TU SSH](https://github.com/kimusan/tussh) - SSH TUI.
- [tt-smi](https://github.com/tenstorrent/tt-smi) - Hardware info program for Tenstorrent devices.

## Productivity & Task Management

Standalone apps for personal organization, notes, and task management.

- [Avocet](https://github.com/JoshuaOliphant/avocet) - Bookmark manager using the raindrop.io API.
- [Dotenvhub](https://github.com/Zaloog/dotenvhub) - Centralized .env file manager.
- [Dooit](https://github.com/dooit-org/dooit) - Feature-rich todo manager.
- [Dunce](https://github.com/mj2p/dunce) - Note-taking app.
- [Feeling](https://github.com/davep/feeling) - Feelings tracker (CLI/CHUI).
- [Girok](https://github.com/noisrucer/girok) - Terminal task manager.
- [Kanban TUI](https://github.com/Zaloog/kanban-tui) - Kanban task manager with SQLite, Jira, and Claude backends.
- [Moneyterm](https://github.com/ChrisBuilds/moneyterm) - Expense and budget tracker.
- [NoteSH](https://github.com/cvaniak/notesh) - Sticky notes app for the terminal.
- [OIDIA](https://github.com/davep/oidia) - Streak tracker.
- [Sack](https://github.com/mati-33/sack) - Task manager.
- [Simple Todo](https://github.com/mathspp/textual-todo) - Minimal todo app built from the Textual tutorial.
- [Task TUI](https://github.com/lbesnard/task-tui) - Taskwarrior TUI with fuzzy search and Vim-like navigation.
- [Textual Passphrase](https://github.com/JoshPaulie/textual-passphrase) - Passphrase generator.
- [Textual TOTP](https://github.com/jepler/textual-totp) - TOTP authenticator.
- [Tinboard](https://github.com/davep/tinboard) - Pinboard bookmarking client.
- [Tuido](https://github.com/dmostoller/tuido) - Todo app with themes, Pomodoro timer, and cloud sync.
- [Words TUI](https://github.com/anze3db/words-tui) - Daily writing app.

## Data & Databases

Standalone apps for viewing, querying, and managing data and databases.

- [Parq Inspector](https://github.com/jkausti/parq-inspector) - Parquet viewer for the terminal.
- [PQViewer](https://github.com/thread53/pqviewer) - Apache Parquet viewer.
- [Sqint](https://github.com/cdelker/sqint) - View, query, and modify SQLite databases.

## File Management & Search

Standalone apps for file browsing, viewing, search, and recovery.

- [CoBib](https://gitlab.com/cobib/cobib) - Bibliography management tool.
- [Imageview](https://github.com/adamviola/textual-imageview) - Terminal-based image viewer.
- [Kindle Highlights](https://github.com/frica/kindle-highlights) - Kindle highlight viewer.
- [Kupo](https://github.com/darrenburns/kupo) - Terminal file browser.
- [RecoverPy](https://github.com/PabloLec/RecoverPy) - Interactively find and recover deleted or overwritten files.

## Communication & AI

Standalone apps for chat, AI interfaces, social media, and news.

- [Chat UI](https://github.com/ttyobiwan/chatui) - Chat interface built with Textual.
- [Datadog QA](https://datadoghq.dev/ddqa/) - GitHub release QA manager.
- [Elia](https://github.com/darrenburns/elia) - Terminal ChatGPT client.
- [GPTTextual](https://github.com/stefankirchfeld/gptextual) - LLM chat client.
- [Gupshup](https://github.com/kraanzu/gupshup) - Terminal chat application.
- [Mistral Vibe](https://github.com/mistralai/mistral-vibe) - Minimal CLI coding agent by Mistral.
- [OSHit](https://github.com/davep/oshit) - HackerNews reader.
- [Toad](https://github.com/batrachianai/toad) - Terminal front-end for AI coding tools.
- [Tooi](https://codeberg.org/ihabunek/tooi) - Mastodon/Pleroma client.
- [Vibecore](https://github.com/serialx/vibecore) - AI coding interface.

## Creative & Fun

Standalone apps for games, art, music, and entertainment.

- [Conway's Game of Life](https://github.com/thomascrha/textual-game-of-life) - Cellular automata in the terminal.
- [Evolve Words](https://github.com/davep/evolve-words) - Evolution visualization via mutation.
- [FivePyFive](https://github.com/davep/fivepyfive) - An annoying puzzle for the terminal.
- [Flameshow](https://github.com/laixintao/flameshow) - Terminal flamegraph viewer.
- [Mandelbrot](https://github.com/davep/textual-mandelbrot) - Fractal explorer for the terminal.
- [Mlauncher CLI](https://github.com/drHyperion451/mlauncher-cli) - Doom2 Master Levels launcher.
- [PyMusicTerm](https://github.com/ZachVFXX/PyMusicTerm) - Music player in the terminal.
- [Quizzical](https://github.com/davep/quizzical) - Terminal trivia quiz.
- [Secret Santa](https://github.com/rodrigogiraoserrao/Secret-Santa) - Drawing tool for Secret Santa.
- [Smassh](https://github.com/kraanzu/smassh) - Keyboard typing trainer.
- [Termtyper](https://github.com/kraanzu/termtyper) - Typing practice app.
- [Textual Bee](https://github.com/torshepherd/textual-bee) - Word puzzle game (Spelling Bee).
- [Textual Music Player](https://github.com/bluematt/textual-musicplayer) - MP3 music player.
- [Textual Paint](https://github.com/1j01/textual-paint) - MS Paint in your terminal.
- [UPiano](https://github.com/eliasdorneles/upiano) - A piano in your terminal.
- [USolitaire](https://github.com/eliasdorneles/usolitaire) - Solitaire in your terminal.
- [Visual Selection](https://github.com/davep/visual-selection) - Natural selection visualization.
- [Unbored](https://github.com/davep/unbored) - Bored API client for activity suggestions.

## Learning & Tutorials

Documentation, tutorials, cookbooks, and learning resources.

- [Dissect](https://github.com/TomJGooding/textual-dissect) - Widget introspection and debugging tool.
- [Fedora Magazine Crash Course](https://fedoramagazine.org/crash-course-on-using-textual/) - Installing, debugging, and writing unit tests for Textual apps.
- [Playground](https://github.com/davidfokkema/playground-textual) - Interactive playground for experimenting with Textual.
- [Textual Cookbook](https://github.com/ttygroup/textual-cookbook) - Cookbook examples for Textual development.
- [Textual Demo](https://github.com/Textualize/textual-demo) - Interactive demo and teaching application.
- [Textual Docs](https://textual.textualize.io/) - Official Textual documentation.
- [Textual Tutorial](https://textual.textualize.io/tutorial/) - Step-by-step official tutorial.
- [Textual Videos](https://github.com/Textualize/videos) - Video tutorials for Textual.
- [TODO Tutorial](https://github.com/Textualize/TODO-tutorial) - Build a TODO app from scratch.
- [TUI Apps](https://github.com/learnbyexample/TUI-apps) - Tutorial applications for learning Textual.

## Testing & Dev Tools

Testing frameworks, development tools, and editor integrations.

- [pytest-textual-snapshot](https://github.com/Textualize/pytest-textual-snapshot) - Snapshot testing for Textual applications.
- [Query Sandbox](https://github.com/davep/textual-query-sandbox) - DOM query tester for Textual.
- [Textual Dev](https://github.com/Textualize/textual-dev) - Development tools for Textual (dev console, debugging).
- [VSCode Syntax Highlighter](https://marketplace.visualstudio.com/items?itemName=Textualize.textual-syntax-highlighter) - TCSS syntax highlighting for VS Code.

## Misc & Specialized

Niche standalone apps that don't fit other categories.

- [Baca](https://github.com/wustho/baca) - TUI ebook reader.
- [Dip Coater](https://github.com/IvS-KULeuven/dip_coater) - Motor controller for dip coaters.
- [DooPass](https://github.com/doopath/PasswordManager) - TUI password manager.
- [FV-1 Programmer](https://github.com/audiofab/fv1_programmer) - Audiofab Easy Spin effects pedal UI.
- [Gridinfo](https://github.com/davep/gridinfo) - Second Life grid stats viewer.
- [JPTerm](https://github.com/davidbrochart/jpterm) - Jupyter in the terminal.
- [Jtree](https://github.com/oleksis/jtree) - JSON display in a tree view.
- [LangChain Serve](https://github.com/jina-ai/langchain-serve) - babyagi-as-a-service playground.
- [Meine](https://github.com/Balaji01-4D/meine) - Terminal dashboard.
- [Net](https://github.com/JulioPDX/net-textual) - Network information TUI.
- [Paita](https://github.com/villekr/paita) - AWS profile management TUI.
- [SkyLab](https://github.com/SerhiiStets/skylab) - Rocket launch tracker.
- [Tab Pal](https://github.com/ben-n93/tab-pal) - Tableau color palette editor.
- [Terminal Launcher](https://github.com/falldeaf/termlauncher) - Key-based application launcher.
- [Textual TUI Skill](https://github.com/aperepel/textual-tui-skill) - Claude Code skill for building Textual TUIs.
- [TwoBee](https://github.com/davep/twobee) - 2bit file viewer and reader.
- [Txt2dub](https://github.com/NotYourDadsMath/txt2dub) - Voiceover script editor and TTS generator.

---

## Resources

- [Textualize Official Site](https://www.textualize.io/) - Official homepage.
- [Textualize Blog](https://www.textualize.io/blog) - Announcements and articles.
- [Textualize Community](https://community.textualize.io/) - Forum for terminal UI development.
- [Textualize Discord](https://discord.gg/Enf6Z3qhVr) - Real-time help and discussion.
- [Textualize on YouTube](https://www.youtube.com/@Textualize-official) - Video content.
- [Textualize GitHub](https://github.com/Textualize) - Official GitHub organization.

## Contributing

Contributions are welcome! Please read the [contribution guidelines](https://github.com/oornnery/awesome-textualize/blob/master/CONTRIBUTING.md) first.

## License

[CC0](https://creativecommons.org/publicdomain/zero/1.0/)
