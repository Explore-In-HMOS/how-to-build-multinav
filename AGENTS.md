# How to Build MultiNav on HarmonyOS

HarmonyOS smart watch codelab for parallel navigation stacks. A three-tab watch shell (Fit, Social, Prefs) keeps one `MultiNavPathStack` per tab, each hosted by `MultiNavigation`, so every tab has its own back-stack history and its own `ArcList` scroll position. Tapping a card pushes a named `FitnessDetail` route with parameters through `NavPushPathHelper` (falling back to `MultiNavPathStack.pushPathByName`); Pop and Reset act on the active stack. The whole app sits inside an `AtomicServiceNavigation` shell. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/Index`) |
| SDK | Target HarmonyOS 6.1.1(24), compatible 6.0.1(21) (`build-profile.json5`) |
| Kits | ArkUI (`@ohos.arkui.advanced.MultiNavigation`, `@ohos.arkui.ArcList`, `@ohos.atomicservice.NavPushPathHelper`, `@ohos.atomicservice.AtomicServiceNavigation`) |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5, HarmonyOS wearable emulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Everything: tab bar, three `MultiNavPathStack`s, `MultiNavigation` hosts, `NavDestination` builder, `ArcList` home lists, scroll save/restore, push/pop/reset |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `pages/Index` |
| `entry/src/main/resources/base/profile/main_pages.json` | Single page entry |
| `entry/src/ohosTest/`, `entry/src/test/` | Template Hypium tests only |

## How the stacks work

- `seedStack` pushes a home route (`WorkoutHome`, `SocialHome`, `SettingsHome`) with `SplitPolicy.HOME_PAGE`, calls `keepBottomPage(true)` and sets a `<Tab>Placeholder` page for split mode. `FitnessDestination` renders the home list when `param.metric === 'Home'`, otherwise a detail body.
- There is no `route_map.json`: `NavPushPathHelper.pushPathByName('entry', 'FitnessDetail', ...)` can reject, and the `.catch` falls back to `stack.pushPathByName(..., SplitPolicy.DETAIL_PAGE)`. Keep the fallback if you change routing.
- All three tab columns stay mounted and are switched with `visibility`, so stacks survive tab changes. Scroll offsets are stored per tab on `onScrollStop` and restored with `scrollTo` after render.
- `pushFullScreenSummary` (`SplitPolicy.FULL_PAGE`) exists but no button calls it.

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later (the README names 6.1.1).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
