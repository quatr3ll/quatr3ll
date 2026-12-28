<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="quat" src="./assets/banner-dark.svg" width="100%">
</picture>

### Contributions

- **[LoLrD/tlou-nx](https://github.com/LoLrD/tlou-nx)** (The Last of Us Remastered on Nintendo Switch, collaborator, [all PRs](https://github.com/LoLrD/tlou-nx/pulls?q=is%3Apr+author%3Aquatr3ll))
  - Shader & GPU optimizations: [deferred skinning loads](https://github.com/LoLrD/tlou-nx/pull/16), [64-bit aligned global stores](https://github.com/LoLrD/tlou-nx/pull/22), [depth blur early exit](https://github.com/LoLrD/tlou-nx/pull/19), and [dynamic shader compilation balancing](https://github.com/LoLrD/tlou-nx/pull/8)
  - Switch runtime & sync: [wait-based `__cxa_guard_acquire`](https://github.com/LoLrD/tlou-nx/pull/39), [fewer `host_wake` syscalls](https://github.com/LoLrD/tlou-nx/pull/37), [RW-lock reader wake](https://github.com/LoLrD/tlou-nx/pull/29), and [safe audio ring advance](https://github.com/LoLrD/tlou-nx/pull/26)
  - Build & assets: [concurrent movie encoding](https://github.com/LoLrD/tlou-nx/pull/10), [LZ4HC dictionary reuse](https://github.com/LoLrD/tlou-nx/pull/33), [single-pass archive scans](https://github.com/LoLrD/tlou-nx/pull/35), and [x86-64 shader tools build](https://github.com/LoLrD/tlou-nx/pull/3)
- **[TelegramMessenger/telegram-macos](https://github.com/TelegramMessenger/telegram-macos)** (cross-platform Loom client for Linux & Windows, [all PRs](https://github.com/TelegramMessenger/telegram-macos/pulls?q=is%3Apr+author%3Aquatr3ll))
  - Fixed [Linux UTF-8 and URI clipboard reading](https://github.com/TelegramMessenger/telegram-macos/pull/5278), guarded [HLS buffer inserts against non-finite bounds](https://github.com/TelegramMessenger/telegram-macos/pull/5177), and unified [HLS track maps](https://github.com/TelegramMessenger/telegram-macos/pull/4136)
  - Fixed [SwiftPM source discovery in tgcheck](https://github.com/TelegramMessenger/telegram-macos/pull/4847), [kept platform dependencies during cleanup](https://github.com/TelegramMessenger/telegram-macos/pull/4765), and [reused the generated TelegramApi cache without SwiftPM](https://github.com/TelegramMessenger/telegram-macos/pull/5810)
  - Fixed [UTF-16 surrogate pair decoding in Xcode project parsing](https://github.com/TelegramMessenger/telegram-macos/pull/5107), [Rust grapheme-boundary matching](https://github.com/TelegramMessenger/telegram-macos/pull/5552), and shared [bold and bold-italic Unicode mapping in SwiftMath](https://github.com/TelegramMessenger/telegram-macos/pull/3993)
- **[LoLrD/gtav-nx](https://github.com/LoLrD/gtav-nx)** (GTA V on Nintendo Switch, collaborator, [all PRs](https://github.com/LoLrD/gtav-nx/pulls?q=is%3Apr+author%3Aquatr3ll))
  - [ARM64 NEON rewrites](https://github.com/LoLrD/gtav-nx/pull/40), [CPU optimizations](https://github.com/LoLrD/gtav-nx/pull/39), and [faster audio mixing](https://github.com/LoLrD/gtav-nx/pull/38)
  - [Fixed GPU strip joining](https://github.com/LoLrD/gtav-nx/pull/44#issuecomment-7989107162) (0.40 ms saved in the city) and [cut tile copy time from 0.14 to 0.06 ms](https://github.com/LoLrD/gtav-nx/pull/51#issuecomment-7999619687) in handheld mode
  - [HD rumble](https://github.com/LoLrD/gtav-nx/pull/29), [radar/subtitle scaling](https://github.com/LoLrD/gtav-nx/pull/31), [Xbox menu layout](https://github.com/LoLrD/gtav-nx/pull/66), and [pre-build XEX patch validation](https://github.com/LoLrD/gtav-nx/pull/64)
- **[moeru-ai/airi](https://github.com/moeru-ai/airi)**: fixed the [Minecraft planner sandbox on Node.js 26](https://github.com/moeru-ai/airi/pull/3739) and [stopped runaway LLM loops](https://github.com/moeru-ai/airi/pull/3884) on repeated failures.
- **[kmscon/libtsm](https://github.com/kmscon/libtsm)**: fixed [mouse selection in tmux under kmscon](https://github.com/kmscon/libtsm/pull/75).

### Stack

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/icons/c-dark.svg"><img alt="C" title="C" height="24" src="./assets/icons/c-light.svg"></picture>&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/icons/cplusplus-dark.svg"><img alt="C++" title="C++" height="24" src="./assets/icons/cplusplus-light.svg"></picture>&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/icons/python-dark.svg"><img alt="Python" title="Python" height="24" src="./assets/icons/python-light.svg"></picture>&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/icons/kotlin-dark.svg"><img alt="Kotlin" title="Kotlin" height="24" src="./assets/icons/kotlin-light.svg"></picture>&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/icons/typescript-dark.svg"><img alt="TypeScript" title="TypeScript" height="24" src="./assets/icons/typescript-light.svg"></picture>&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/icons/go-dark.svg"><img alt="Go" title="Go" height="24" src="./assets/icons/go-light.svg"></picture>&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/icons/sqlite-dark.svg"><img alt="SQLite" title="SQLite" height="24" src="./assets/icons/sqlite-light.svg"></picture>&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/icons/docker-dark.svg"><img alt="Docker" title="Docker" height="24" src="./assets/icons/docker-light.svg"></picture>&nbsp;&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/icons/archlinux-dark.svg"><img alt="Arch Linux" title="Arch Linux" height="24" src="./assets/icons/archlinux-light.svg"></picture>
</p>
