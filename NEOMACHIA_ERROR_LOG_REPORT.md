# Neomachia — error.log scan

| | |
|---|---|
| Log | 221,833 lines, **54,954 error records**, session 21:38 → 22:34 |
| Game | CK3 1.21.0.3 "Florin" |
| Method | Every record parsed and grouped by signature, then split into Neomachia / not-Neomachia by the files each record names. |
| Note | **75% of the entire log is one bug** (§1). Fix that first and the log becomes readable. |

---

## 1. The flood — 41,232 records, one effect

```
Error: add_domicile_building effect [ Wrong scope for effect: character, expected domicile ]
  common/scripted_effects/00_nars_culture_effects.txt lines 254, 308, 309
    (nars_laamp_camp_setup_effect)
  fired from events/narsid_events/00_nars_maintenance_events.txt line 15
    (nars_maintenance.0002:immediate)
```

`add_domicile_building` needs a **domicile** scope; `nars_laamp_camp_setup_effect` is calling it in **character** scope. Wrap the calls in `domicile ?= { ... }` (or scope to the camp before calling). Because `nars_maintenance.0002` fires on a timer for many characters, this repeats endlessly.

**This single fix removes three quarters of the log.**

---

## 2. Why the cranes never become the Aretaic School

Two separate bugs in `events/narsid_events/00_nars_construction_events.txt`.

### 2a. The district slot is already taken

```
Error: add_special_district effect [ Province 'Montargis' already has a special district ]
  line 21 (nars_construction.0001:immediate)
```

Line 20 does `remove_building = constructing_cranes_01`, which removes the **building** but leaves the **district** sitting in the province's only special slot, so `add_special_district` is refused and the school never appears.

Fix options, in order of preference:

1. Drop the cranes district entirely. Have the decision call `add_special_district_slot = aretaic_school_district` so the slot opens and the school is constructed into it — this is also exactly what the decision tooltip already promises ("a slot will be added … will be available to be constructed").
2. Keep the cranes, but free the slot before the swap. `remove_building` alone does not do it.
3. Move to the Great Project framework (see the companion plan document).

### 2b. `scope:construction_site` is frequently unset — 254 records

```
Error: Undefined event target 'construction_site'     line 17  (×127) and line 91 (×124)
Error: Event target link 'scope' returned an unset scope
→ cascades into:
  remove_county_modifier [ Wrong scope: none, expected landed_title ]   line 18
  title_province         [ Wrong scope: none, expected landed_title ]   line 19
  send_interface_message [ Invalid scope type empty ]                   line 25
```

The `random_sub_realm_county` limited to `has_county_modifier = nars_construction_modifier` finds nothing, so every effect after it runs in an empty scope. Likely because the modifier was already consumed by an earlier firing, or the county is no longer in sub-realm scope. Guard the whole block with `if = { limit = { any_sub_realm_county = { has_county_modifier = nars_construction_modifier } } … }`. The same fault hits `nars_construction.1001` at line 91.

---

## 3. Other Neomachia script errors

| Count | Error | Location |
|---|---|---|
| 24 | Comparison between `character` and `boolean` | `00_nars_maa_types.txt` 79 (`nars_t2:can_recruit`) |
| 5 | `create_character [ Invalid/missing location or employer ]` | `nars_hegemon.1100` 490; `nars_hegemon.1300` 656, 674, 692, 710 |
| 1 | `create_character [ Cannot specify both location and employer ]` | `nars_courtiers.9000` 56 |
| 1 | `create_character [ Invalid/missing location or employer ]` | `nars_courtiers.0011` 135 |
| 1 | `create_character [ needs a location because they will be sent to the pool ]` | `nars_intro.0001` 197 |
| 1 | `add_opinion [ Unknown opinion modifier disapproval ]` | `00_nars_cb.txt` 581 |
| 2 | `add_opinion [ Unknown opinion modifier approved_opinion ]` | `nars_faith.0001` 187, `nars_faith.0006` 720 |
| 1 | `add_opinion [ 'grateful_opinion' with monthly_change cannot have a duration ]` | `nars_hegemon.1300` 793 |
| 1 | `add_opinion [ 'approval_opinion' with monthly_change cannot have a duration ]` | `nars_faith.0003` 345 |
| 1 | `add_county_modifier [ 'nars_brutal_purges_modifier' doesn't match type 'county', due to 'different_culture_opinion' ]` | `nars_hegemon.1400` 902 |
| 1 | `add_to_variable_list [ Expected opening bracket ]` + `[ name flag resulted in error flag ]` | `nars_hegemony.0004` 142 |
| 1 | `change_cultural_acceptance [ No desc field ]` | `nars_hegemon.1400` 926 |
| 2 | `add_title_law [ Failed to add law ]` | `nars_intro.0001` 295, 397 |
| 1 | `add_saint [ invalid or doesn't have the saint … ]` | `nars_intro.0001` 249 |

**`nars_brutal_purges_modifier` is a leftover from the 1.21 pass.** I validated modifier *keys* against 1.21 but not their *scope*: `different_culture_opinion` is a character key and the modifier is applied with `add_county_modifier`. Either move that line to a character modifier or drop it.

### Character-scope failures

```
Error: untyped trigger [ Scoped object of type 'character' is not valid ((no character) …) ]
```

- `00_nars_racial_effects.txt` lines 11, 19, 27, 35, 43 (`nars_naturalis_set_tier_xp_effect`) — ×2 each
- `nars_intro.0001` lines 302, 310, 321, 404, 408, 412, 423
- every artifact helper: `create_aidokyne_effect` 5, `create_athanaton_effect` 35, `create_wanaktika_effect` 65, `create_peithous_perone_effect` 95, `create_metidos_daktylios_effect` 125, `create_phokados_hormos_effect` 155, `create_dolos_effect` 185, `create_pelekys_stelanou_effect` 215, `create_aspis_alnars_effect` 245, plus `create_anduril_effect` and `create_ilyanil_effect` in `00_nars_scheme_effects.txt`

All of these run with no character in scope at some call site. The artifact ones share one root cause, so one fix likely clears all eleven.

---

## 4. Localization and data

| Count | Problem | Where |
|---|---|---|
| 61 | Invalid character in the **key name** `OÍMOI_GLOSS` — the key itself cannot contain `Í` | `nars_glossaries_l_english.yml` line 30 |
| 61 | `$game_concept_narsokratia$` needs quote-escaping: `$game_concept_narsokratia\|q$` | `nars_decisions_l_english.yml` (`narsokratia_declared_toast_title`) |
| 71 | `[gods\|E]` — **`gods` is neither a concept nor an alias anywhere in vanilla 1.21**, so the link always fails | `piously_devote_scheme_desc_general` |
| 99 | Data function `recruited` not found | `decision_recruit_nars_start_tt` |
| 123 | Data error in loc string | `IT_RECEIVES_COUNTY_MODIFIER` |
| 1 | Faith references a tenet that does not exist: **`tenet_nars_tolerance`** | `00_nars_faiths.txt` line 18 (`nars_1_faith`) |

The `recruited` errors may predate the current text of `decision_recruit_nars_start_tt` — the string has since been rewritten and no longer obviously contains it. Worth one re-check after a cold start.

`tenet_nars_tolerance` is a genuine gap my earlier tenet audit missed: I checked tenet *definitions*, not faith→tenet *references*.

### Unused / unset variables (33 records each, cosmetic)

Used but never set: `flag_produce_amphora_decision`, `nars_endgame_tenet_unlocked`, `mastiges_recruitable`, `s_chosen_deity`.

Set but never used: `haao_made_an_amphora`, `narsil_scheme_intensity_chosen`, `mend_narsil_story_ref`, `nikator_aspirant`, `selian_coalition_members`, `nars_char`, `meithios_scheme_intensity_chosen`, `established_brothel`, `produce_amphora_story_ref`, `amphora_scheme_intensity_chosen`.

---

## 5. Startup and asset errors

- **Dynasty** — missing name for `dynn_naresios`, `common/dynasties/00_nars_dynasty.txt:1`
- **Ethnicity** — ten invalid gene categories in `00_nars_ethnicity.txt` (lines 424–500): `gene_bs_butt_size`, `gene_bs_nipples`, `gene_bs_hips`, `gene_bs_shoulders`, `gene_bs_waist`, `gene_areolas`, `gene_bs_body_fat_distribution`, `gene_bs_upper_body_muscle`, `gene_bs_lower_body_muscle`, `gene_muscle_definition`. These look like Carnalitas body-shape genes — they resolve only if that mod loads first.
- **Portraits** — `Unexpected token: selection_behaviour` at `gfx/portraits/portrait_modifiers/07_clothes_nars.txt:3`, and `Can't find accessory 'blindfold'` at line 8. The bad token at line 3 probably invalidates the whole file.
- **Game concepts** — alias collision: `heroized` collides with an existing concept or alias.

---

## 6. Not Neomachia — safe to ignore

| Count | What | Why it isn't yours |
|---|---|---|
| 6,664 | `Duplicate district building type X, for district Y` | All name **vanilla** districts (mine, grain, wool, rice, port…), 1,666 distinct pairs, four times each. Another mod or a load-order duplicate. |
| 2,163 | `No valid picture found for 'is_shown' / 'effect' / '}'` | All twelve `picture` blocks in Neomachia's decision files are well-formed. |
| 2,112 | `Could not find texture due to 'VFSOpen Error'` | Empty texture paths, no file named. |
| 520 | `faith 'X': missing custom localization 'SunGodName'` etc. | Every faith named is vanilla (`akom_pagan`, …). |
| 42+ | `scope:owner trigger [ Failed context switch ]` | `fabricate_hook` / `agent_events` — vanilla scheme code. |

---

## 7. One false alarm

```
[22:22:38] Assertion failed: Attempting to create the entry 'aretaic_school_district'
           but the database is locked from further editing!
```

This fired 45 minutes into the session, not at load. The districts database cannot accept new entries after startup, so this is a **hot-reload artifact** from the file appearing on disk mid-session, not a defect in the file. It needs a cold start to confirm the district loads cleanly.

---

## Suggested order

1. §1 — the domicile scope bug (removes 75% of the log)
2. §2 — the construction event (the bug you actually reported)
3. §4 — `tenet_nars_tolerance`, the `OÍMOI_GLOSS` key, `[gods|E]`, the quote-escape
4. §3 — the opinion modifiers and `create_character` calls, then the eleven character-scope failures
5. §5 — portraits and ethnicity, once you've decided whether Carnalitas is a hard dependency
