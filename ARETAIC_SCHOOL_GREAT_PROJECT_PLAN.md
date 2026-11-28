# Aretaiké Scholí as a Great Project — flow and draft script

**Nothing here is applied to the mod.** This is for review.

---

## How the Grand Plaza actually works

Three layers, not one:

| Layer | File | Role |
|---|---|---|
| **Project** | `common/great_projects/types/` | Planning, cost, construction time, contributions, lifecycle hooks. This is the part that "builds over time". |
| **District** | `common/districts/great_districts.txt` | `type = great_district`, `primary_building = …`, an optional `buildings = { }` list of things you can raise inside it later. |
| **Buildings** | `common/buildings/` | The primary building (plain — **no** `great_project_type`), plus optional sub-buildings that each carry `great_project_type` so they can be raised as their own later projects. |

The join between project and district is in the project's `on_complete`, copied here from vanilla's `mandala_capital` project:

```
on_complete = {
    scope:province = {
        if = {
            limit = { has_great_district_slot = no }
            hidden_effect = { set_great_district_slot = mandala_capital_01_district }
        }
        if = {
            limit = { has_great_district = no }
            set_great_district = mandala_capital_01_district
        }
        great_district ?= {
            show_as_tooltip = { add_building = mandala_capital_01 }
        }
    }
}
```

So: the project finishes → it opens the great-district slot → sets the district → the district's `primary_building` appears. The primary building is never granted directly.

**Your trade-goods instinct was right, it's just already built in.** Vanilla's civic works project:

```
project_contributions = {
    labor = {
        cost = { treasury_or_gold = great_project_base_contribution_cost }
        contributor_cooldown = 0
        is_required = yes
        on_complete = { … }
        on_contribution_funded = { great_project_notify_contribution = yes  add_prestige = 300 }
        ai_will_do = { value = 100 }
        ai_check_interval_by_tier = { … }
    }
    materials = { … }
}
```

`labor` and `materials`, required and optional, with vassals invitable through `invite_interaction`. That is the stones-and-timber system you were going to hand-roll, and it comes with the Great Projects UI, a progress bar, and inheritance.

---

## Proposed flow

| Phase | What happens | Where it lives |
|---|---|---|
| **0 — Unlock** | `decision_establish_archive` stops granting anything. It pays prestige, sets `global_var:established_aretaic_school`, and says the project can now be planned. The barony picker is retired — the Great Projects UI picks the province. | existing decision |
| **1 — Plan** | Player opens Great Projects, chooses a valid province, pays `cost`. | `can_start_planning`, `is_location_valid`, `cost` |
| **2 — Contribute** | Two required contributions, `stone` and `timber`, plus optional `scholars`. Vassals invited via the default interaction. Optional funding closes at 50% progress. | `project_contributions` |
| **3 — Build** | `construction_time` days tick down natively. No story, no monthly event, no cranes. | `construction_time` |
| **4 — Complete** | Slot opened, district set, `aretaic_school_01` placed, flavour event fired, construction modifier cleared. | `on_complete` |

**What this retires:** `constructing_cranes_district`, `constructing_cranes_01`, the 180–365 day timer, the whole swap block in `nars_construction.0001` (and with it both bugs in §2 of the error report), and the barony-picker decision `pick_aretaic_school_barony`.

**What it gains:** inheritance for free (`owner = province_owner_top_liege`, with `scope:founder` and `scope:founder_heir` available throughout), vassal contributions, a real progress bar, and an expansion path — later you can add sub-buildings to the district's `buildings = { }` list, each with its own `great_project_type`, exactly as the Plaza does with its thirteen.

---

## Draft script

### 1. District — change `type` from `special` to `great_district`

`common/districts/00_nars_districts.txt`

```
aretaic_school_district = {
	primary_building = aretaic_school_01

	background = {
		reference = "gfx/interface/illustrations/event_scenes/nars_war.dds"
	}

	type = great_district

	# Later expansion: each entry needs great_project_type on the building itself,
	# the way the Plaza's thirteen sub-buildings do it.
	# buildings = {
	# 	aretaic_scriptorium_01
	# 	aretaic_observatory_01
	# }
}
```

### 2. Project

New file `common/great_projects/types/00_nars_projects.txt`

```
@nars_project_icon = "gfx/interface/icons/great_projects/_default.dds"
@nars_project_illustration = "gfx/interface/illustrations/event_scenes/nars_war.dds"

nars_aretaic_school_project = {
	icon = {
		reference = @nars_project_icon
	}
	illustration = {
		reference = @nars_project_illustration
	}

	name = {
		desc = great_project_type_nars_aretaic_school_project
	}

	is_shown = {
		is_selian = yes
		exists = global_var:established_aretaic_school
	}

	province_filter = capital

	can_start_planning = {
		prestige_level >= 4
		NOT = {
			top_liege = {
				custom_tooltip = {
					text = only_single_great_project_type_allowed
					is_planning_great_project = nars_aretaic_school_project
				}
			}
		}
	}

	is_location_valid = {
		scope:province = {
			is_county_capital = yes
			has_great_district = no
			custom_tooltip = {
				text = GREAT_PROJECT_CAN_PLAN
				NOT = {
					any_great_project_in_province = {
						great_project_type = nars_aretaic_school_project
					}
				}
			}
		}
	}

	owner = province_owner_top_liege

	is_valid = { }

	cost = {
		gold = 1000
		prestige = 300
	}

	construction_time = great_project_base_construction_time
	contribution_threshold = 50
	contributor_cooldown = standard_contributor_cooldown_value

	project_contributions = {
		# --- Required: the physical build ---
		stone = {
			cost = { treasury_or_gold = great_project_base_contribution_cost }
			contributor_cooldown = 0
			is_required = yes

			on_contribution_funded = {
				great_project_notify_contribution = yes
				add_prestige = 100
			}
			ai_will_do = { value = 100 }
			ai_check_interval_by_tier = {
				barony = 0
				county = 0
				duchy = 12
				kingdom = 6
				empire = 3
				hegemony = 3
			}
		}

		timber = {
			cost = { treasury_or_gold = great_project_base_contribution_cost }
			is_required = yes

			on_contribution_funded = {
				great_project_notify_contribution = yes
				add_prestige = 100
			}
			ai_will_do = { value = 100 }
			ai_check_interval_by_tier = {
				barony = 0
				county = 0
				duchy = 12
				kingdom = 6
				empire = 3
				hegemony = 3
			}
		}

		# --- Optional: staffing it ---
		scholars = {
			cost = { piety = 300 }
			is_required = no

			on_complete = {
				scope:owner = {
					add_character_modifier = {
						modifier = nars_patron_hero_alnars
						years = 10
					}
				}
			}
			on_contribution_funded = {
				great_project_notify_contribution = yes
			}
			ai_will_do = { value = 50 }
		}
	}

	on_start_build = {
		scope:province.county ?= {
			add_county_modifier = {
				modifier = nars_construction_modifier
			}
		}
	}

	on_complete = {
		scope:province = {
			if = {
				limit = { has_great_district_slot = no }
				hidden_effect = { set_great_district_slot = aretaic_school_district }
			}
			if = {
				limit = { has_great_district = no }
				set_great_district = aretaic_school_district
			}
			great_district ?= {
				show_as_tooltip = { add_building = aretaic_school_01 }
			}
			county ?= {
				remove_county_modifier = nars_construction_modifier
			}
		}
		scope:owner = {
			trigger_event = nars_construction.0001
		}
	}

	on_cancel = {
		scope:province.county ?= {
			remove_county_modifier = nars_construction_modifier
		}
	}
}
```

### 3. Decision — becomes the unlock only

`common/decisions/00_nars_construction_decisions.txt`

```
	effect = {
		custom_tooltip = decision_establish_archive_effect_tooltip
		set_global_variable = {
			name = established_aretaic_school
			value = yes
		}
	}
```

Everything else in `decision_establish_archive` stays. `pick_aretaic_school_barony` is deleted, along with its widget, its `add_special_district`, and the two `trigger_event` timers.

### 4. Event — strip the swap

`nars_construction.0001` keeps only its toast. Delete the `random_sub_realm_county` lookup, the `hidden_effect` block, and the `remove_building` / `add_special_district` pair. The project's `on_complete` now owns all of it, and the event is fired with a real scope from there, which also kills the 254 unset-scope errors.

### 5. Localization

```
 great_project_type_nars_aretaic_school_project: "Aretaiké Scholí"
 great_project_type_tooltip_nars_aretaic_school_project: "…"
 great_project_name_nars_aretaic_school_project: "…"
 great_project_type_nars_aretaic_school_project_contribution_stone: "Quarried Stone"
 great_project_type_nars_aretaic_school_project_contribution_stone_desc: "…"
 great_project_type_nars_aretaic_school_project_contribution_timber: "Seasoned Timber"
 great_project_type_nars_aretaic_school_project_contribution_timber_desc: "…"
 great_project_type_nars_aretaic_school_project_contribution_scholars: "Endowed Scholars"
 great_project_type_nars_aretaic_school_project_contribution_scholars_desc: "…"
```

---

## What I'd check before trusting this

1. **DLC gating.** Every vanilla project except the natural disasters gates itself behind `all_under_heaven` or `silk_and_silver`. The disaster ones carry no DLC check, so the *system* is base-game script — but they're reached through a situation, not the planning UI. **Whether the Great Projects planning interface opens without the DLC is the one thing I could not settle from the files, and it decides whether this plan is viable at all.** Test first.
2. **`province_filter = capital`** is the verified value (vanilla's civic works uses it) and restricts planning to your capital. Widening it to any county capital needs a filter value I haven't confirmed; the `.info` says it follows the Activities rules.
3. **`cost` keys.** `treasury_or_gold` and `gold`/`prestige` are both attested, but I have not verified mixing `gold` and `prestige` in one project `cost` block.
4. **`standard_contributor_cooldown_value`** and `great_project_base_construction_time` are real script values; `great_project_base_contribution_cost` is attested in the civic works project.
5. **The `scholars` contribution** currently reuses `nars_patron_hero_alnars` as a placeholder reward. Give it its own modifier.
6. **`is_county_capital`** inside `is_location_valid` — vanilla uses it, but combined with `province_filter = capital` it is redundant; keep whichever survives the filter decision.

## Fallback if the UI turns out to be DLC-locked

Keep the school a `type = special` district and fix the current flow instead: the decision calls `add_special_district_slot = aretaic_school_district`, the player constructs the building normally, and `aretaic_school_01` gets `can_construct` requirements plus `show_disabled = yes` — which is precisely what vanilla did to its own university when it retired the found-a-university decision.
