# Reafy

Reflex trainer with three small games: Clicking Game (tap a shrinking target, three difficulty levels), Reaction Game (tap when the screen says "Tap!", measured in ms) and Memory Game (repeat a color sequence). Best results of the first two are saved. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `NavPathStack` |
| SDK | HarmonyOS 5.1.0(18), compatible; no `targetSdkVersion` set (`build-profile.json5`) |
| Kits | ArkData (`preferences`), Crypto Architecture Kit (`cryptoFramework` for random numbers) |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/`.

| Path | Role |
|---|---|
| `ets/pages/Index.ets` | Home with three buttons; `PagesMap` maps route names to games |
| `ets/pages/ClickingGame.ets` | Difficulty picker, timer, shrinking target, high score |
| `ets/pages/ReactionGame.ets` | `idle`, `waiting`, `ready`, `result` stages |
| `ets/pages/MemoryGame.ets` | `idle`, `showing`, `input`, `result` stages |
| `ets/components/BackButton.ets` | Back button shared by the games |
| `ets/utils/random.ets` | `cryptoRandInt(max)`: 0 to max - 1 |
| `resources/base/element/` | Texts and game colors |

## Game rules

| Game | Rules | Saved |
|---|---|---|
| Clicking | Target shrinks from 80 to 20 vp. Easy 7 s per target, 45 s game; Normal 5 s, 30 s; Hard 3 s, 20 s (`DIFFICULTY_CONFIG`) | `high_score` in `reafy_clicking`, one value for all levels |
| Reaction | Random wait of 2 to 5 s; an early tap returns to idle. Up to 200 ms excellent, 300 good, 450 average | `personal_best` in `reafy_reaction` (-1 means none) |
| Memory | 3 to 5 steps from 5 colors, 800 ms each with 300 ms gaps | Nothing |

- Each game clears its timers in `aboutToDisappear` and before going back; do the same for new timers.
- A new game needs a component, a `PagesMap` branch and a button in `Index.ets`.

## Build and run

1. Open the repository root in DevEco Studio 5.1.0 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).
5. Tests: `entry/src/test` and `entry/src/ohosTest` hold only the DevEco template tests.

## Conventions

- Use `cryptoRandInt` for random values.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The catalog index note stays at the top of `README.md`, above the title.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
