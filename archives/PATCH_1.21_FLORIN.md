# Neomachia — 1.21 "Florin" patch record

| | |
|---|---|
| Vanilla | **1.21.0.3 (Florin)**, `C:\Program Files (x86)\Steam\steamapps\common\Crusader Kings III` |
| Mod | Neomachia 2.21 "Stasis" → `supported_version` now `1.21.*` |
| Status | **Patched.** Every dead identifier below has been replaced or removed, and a re-scan against 1.21 comes back clean. |
| Not done | Nothing was loaded in-game. Braces, BOMs, quote parity and duplicate loc keys were checked statically; balance was not playtested. |
| Backups | `~/bak_121` (pre-patch copies of all 13 edited files) |

---

## Corrections to the first scan

Three findings in the previous version of this file were **wrong**, caused by a blind spot in the scanner: it indexed scripted triggers and effects only from `common/scripted_triggers/` and `common/scripted_effects/`, and CK3 also accepts `scripted_trigger name = { … }` and `scripted_effect name = { … }` declarations **inside event files**. Vanilla does this itself in `birth_events.txt`, `board_game_events.txt` and a dozen others.

- **There is no Carnalitas dependency.** All five `deviantorgy_*` identifiers are declared by Neomachia itself, in `events/narsid_events/00_nars_orgy_events.txt` lines 649–683. Nothing was inlined, because there was nothing to inline.
- **`nars_orgio_3090_secret_holder_trigger` is fine** where it is (same file, line 2024). It was not moved.
- **The `nars_naturalis` safety net already exists.** `nars_one_time_maintenance_on_action` triggers on `is_ethnically_selian` plus a `selian_initialized` flag and calls `nars_apply_setup_effect`, and it is hooked to `on_birthday`, `on_16th_birthday`, `on_join_court`, `on_guest_arrived_from_pool` and `random_yearly_everyone_pulse`. So even if the three unverified hooks never fire, every ethnically Selian character is initialised within a year. Nothing was added.

The `on_pool_character_created` / `on_ruler_designer_creation` / `on_trait_added` hooks still appear nowhere in vanilla 1.21, so they may do nothing — but the consequence is now just a delay until the next birthday, not a permanent miss.

---

## Applied

### Development → prosperity, halved

Development is gone from 1.21 (three unrelated tokens survive). Chosen approach: port to `prosperity_growth_factor` with magnitudes **halved**, since prosperity moves on a different scale.

| File | Was | Now |
|---|---|---|
| `common/buildings/00_nars_special_buildings.txt` | `development_growth = 0.4` (county_modifier) | `prosperity_growth_factor = 0.2` |
| `common/buildings/00_nars_special_buildings.txt` | `development_growth_factor = 0.1` (duchy_capital) | `prosperity_growth_factor = 0.05` |
| `common/modifiers/00_nars_conqueror_modifiers.txt` | `-0.25`, `-0.01` | `prosperity_growth_factor = -0.125`, `-0.005` |
| `common/religion/doctrine_types/00_nars_doctrines.txt` | `0.01` | `prosperity_growth_factor = 0.005` |
| `common/religion/tenet_types/00_nars_tenets.txt` | `0.25`, `0.2`, `0.25` | `prosperity_growth_factor = 0.125`, `0.1`, `0.125` |

Deleted outright, no equivalent exists: `tenet_pentarchy_development_growth_in_holy_sites` (tenets, ×2), `building_temples_gives_development` (tenets), `development_gain_on_building_complete` (tradition), `change_county_development = 1` (`00_nars_hegemon_events.txt`).

### Renamed modifier keys

| Was | Now | Sites |
|---|---|---|
| `county_opinion_add` | `popular_opinion_add` | special_buildings ×2, conqueror ×1 |
| `different_faith_county_opinion_mult` | `different_faith_popular_opinion_mult` | tenets ×1 |
| `monthly_county_control_growth_add` | `monthly_control_change` | duchy_buildings ×1, special_buildings ×1, conqueror ×1 |
| `tax_mult = -0.25` | `agricultural_tax_mult = -0.25` + `artisan_tax_mult = -0.25` | county_modifiers ×1 |
| `monthly_piety_mult` | `monthly_piety_gain_mult` | religious_events ×2 |

Two commented-out `monthly_county_control_growth_add` lines in `00_nars_duchy_buildings.txt` (47, 115) were left as comments. Uncommenting them later needs the new key.

### Traditions — remapped, with compensation

`tradition_nars_merchant`: `next_level_trade_ports` → `next_level_port_districts`, `maritime_mercantilism_coastal_holdings` → `maritime_mercantilism_coastal_districts`. Deleted `trade_ports_stationed_maa_bonus`, `trade_ports_give_control_growth`, `coastal_agriculture_building_bonuses`. To hold the power budget, its `character_modifier` gained `maritime_tax_mult = 0.1`, `commerce_tax_mult = 0.1`, `port_district_district_build_gold_cost = -0.1` — the keys vanilla's own `tradition_maritime_mercantilism` now uses.

`tradition_nars_builder`: `rice_cultivators_can_construct_paddy_fields_in_hills_and_jungle` → `rice_cultivators_next_level_paddy_fields`. Deleted `next_level_w_mills`, `farm_estates_pastures_unlock`, `development_gain_on_building_complete`. Its `character_modifier` gained `prosperity_growth_factor = 0.05` (standing in for development-on-build) and `agricultural_tax_mult = 0.1` (for the lost mill and pasture unlocks).

### Other renames

- `monastic_schools_allowed_in_every_holding_type` → `next_level_monasteries` (tenets 167). You had no preference here; I kept a working effect rather than dropping one, consistent with the compensation choice above. The effect differs — monasteries reach a higher level instead of being buildable everywhere.
- `alexandrian_catechism_catechesis_conversion` → `tenet_alexandrian_catechism_catechesis_conversion` (tenets 211). Vanilla added the `tenet_` prefix.
- `mercenary_fallback = no` → `fallback_in_hired_troops_if_unlocked = no` (men-at-arms, ×2). `holy_order_fallback` beside it is still valid.

### Knight localization — stopped shadowing vanilla

`common/customizable_localization/00_knight_culture.txt` → **`01_nars_knight_culture.txt`**. Vanilla's file now loads, so `KnightCultureConsonant` and the merchant-government variants come back; the mod's eight `KnightCulture*` entries still win by load order. Its header comment was rewritten to say so. This is standard CK3 load-order behaviour but was not tested in 1.21 — if the Selian knight name stops appearing, that is the thing to check first.

### Housekeeping

- `descriptor.mod` — `supported_version="1.21.*"`
- `localization/english/culture/nars_maa_l_english.yml` — `$Selino$` → `$game_concept_selino$`

---

## Still open

- **Balance.** The halved prosperity numbers are arithmetic, not playtesting. The conqueror and doctrine values are now very small (`-0.005`, `0.005`) and may be worth rounding up or dropping.
- **`common/coat_of_arms/template_lists/coa_templates.txt`** — no 1.21 action needed; vanilla's file is byte-identical (md5 `6478404b66d8ec58feff3afaef57ad96`) to the version this override was merged from. It still collides with any other mod shipping that file, Haegemonia included.
- **`common/event_themes/_event_themes.info`** — stale copy of vanilla's documentation file. Never read by the game; deletable whenever.
- **`gfx/interface/icons/traits/_frame_lifestyle.dds`** — replaces vanilla's lifestyle trait frame (7,328 bytes against vanilla's 14,528). Confirm this is deliberate and not an old copy.
- **`error.log` check** on first load, for the three unverified on-actions and anything this static pass could not see.

---

## Verified clean after patching

A re-scan against 1.21 finds no dead identifier anywhere in the mod. Every remaining flag is a Neomachia-defined name (`is_selian`, `is_archaic`, `is_ethnically_selian`, `nars_apply_setup_effect`, `selian_*_effect`, `nars_orgio_*`, `unlock_nars_t1`, and the mod's own doctrine parameters).

Also still clean, as before the patch: every referenced building key, trait, court position, event theme, tenet, cultural parameter, tradition, innovation, culture pillar, activity type, artifact type and visual, script value, gfx asset path and Glossary key. All 13 edited files have balanced braces and intact BOMs, and the localization carries no duplicate keys and no unbalanced quotes.

## Limitations

- The 1.19 and 1.20 installs are not connected to this session, so this was never an old-vs-new diff — it is "what breaks against 1.21", fixed.
- `gui/` files were not validated against 1.21's GUI templates.
- Replacement keys match what vanilla uses in the equivalent role; whether they *feel* equivalent is a balance question.
