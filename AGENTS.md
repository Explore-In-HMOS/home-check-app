# Home Check App

Smart wearable (HarmonyOS watch) leave-home checklist. The home screen has an "Add Item" arc button at the top, a center button to Check Home and a "My Items" arc button at the bottom. Items (name, category, note, critical flag) are stored in a relational database and can be added, edited and deleted. Check Home shows one item at a time; holding the screen for the configured time (1, 2, 3, 5 or 10 s, default 5 s) moves to the next item. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a router map (`router_map.json`); `ArcList`, `ArcButton` components |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`; no `targetSdkVersion`) |
| Kits | ArkData (`relationalStore`), ArkUI (`promptAction`, `window`), Ability Kit, Basic Services Kit, Core File Kit (backup ability), Performance Analysis Kit |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` root and `IndexHome` with the three buttons |
| `entry/src/main/ets/pages/AddItemPage.ets` | New item form |
| `entry/src/main/ets/pages/MyItemsPage.ets` | Item list with actions (edit, delete) |
| `entry/src/main/ets/pages/CheckHome.ets` | One-by-one check flow, long-press progress, hold time picker |
| `entry/src/main/ets/components/` | `EditItemDialog`, `ItemActionsDialog`, `ItemCardView`, `MyItemsView`, `ItemBuilders`, `ArcButtonComponent` |
| `entry/src/main/ets/common/utils/DBUtils.ets` | RDB `homecheck.db`: create, insert, query, update, delete, backup, restore |
| `entry/src/main/ets/common/constants/CommonConstants.ets` | Table `items` schema, queries, built-in item names |
| `entry/src/main/ets/model/` | `EditItemData`, `PageItem` |
| `entry/src/main/resources/base/profile/router_map.json` | Routes `IndexHome`, `AddItemPage`, `MyItemsPage`, `CheckHome` |

## Data model

- Table `items`: `id` (autoincrement), `name` (required), `category`, `note`, `is_critical` (0/1, indexed).
- `SQL_QUERY_ALL_ITEMS` orders by category, then name, then id; Check Home builds its pages in that order.
- The hold time is kept in `AppStorage` (`holdTime`), not in the database, so it resets on restart.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `build-profile.json5` has no `signingConfigs` entry. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Runs on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Keep SQL in `CommonConstants.ets` and database access in `DBUtils.ets`; pages do not touch `relationalStore` directly.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
