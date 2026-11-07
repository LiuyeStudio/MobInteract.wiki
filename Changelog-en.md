# Changelog

[简体中文](Changelog) | **English**

> [← Back to the index](Home-en)

This page answers the two questions a server owner actually has: **what changed in this version**, and **which setting do I need to touch when I upgrade**. For setup steps see [Installation](Installation-en); for the full meaning of any single key, see the page for that feature.

## At a glance

| Version | In one line | Upgrade effort |
| --- | --- | --- |
| **1.2.1** | Fixes "fails to load on first start on Paper / Purpur 26.2 and similar"; one jar now loads on 1.21.8 ~ 26.x | Swap the jar, change no settings |
| **1.2.0** | Two new config files (`message.yml`, `equip.yml`), player chase priority, mining under itself and mining the ceiling; plus a batch of mining and bridging feel fixes | Align 4 defaults by hand — see below |

If you just want it running: do the [1.2.1](#121-compatibility-fix) swap first, then come back to the [1.2.0](#120-features-and-feel) defaults table.

---

## 1.2.1 (compatibility fix)

> **Upgrade advice**: replace the jar and **change nothing in your config**. If you gave up on pre-26.3 servers because the plugin showed up red in `/plugins`, it is worth trying again.

### This release fixes "it will not install", not "it does not behave well"

On Paper / Purpur **26.2** and similar servers, 1.2.0 failed at the very first start. The symptoms are easy to recognise:

- the console shows `Could not load plugin ... InvalidPluginException: Unsupported API version 26.3`;
- the plugin appears red and disabled in `/plugins`;
- a later manual PlugMan `load` only returns `That file is not a valid plugin` or `Plugin didn't load any plugin providers?`.

The cause has nothing to do with your configuration: the API version declared inside the jar was hard-coded to `26.3`, and the server rejects a declaration newer than itself during the startup scan, before it ever reads a config file.

1.2.1 declares `api-version: 1.21.8` instead, so **the same jar loads on 1.21.8 ~ 26.x**. The minimum supported version is still **1.21.8** — older servers lack the pathfinding and scheduling capabilities the plugin relies on, and no setting can work around that.

### What was fixed

| What you saw | Root cause, in server-owner terms | What happens now |
| --- | --- | --- |
| First start on Paper / Purpur **26.2** failed to load, reporting `InvalidPluginException: Unsupported API version 26.3`; red in `/plugins`; a later PlugMan `load` did not help either | The API version declared in the jar was hard-coded to `26.3`, so the server rejected a declaration newer than itself during the startup scan | The declaration is now `api-version: 1.21.8`; one jar loads on 1.21.8 ~ 26.x. Minimum supported version: **1.21.8** |
| In the same failure, one code path called a pathfinding entry point that only newer servers (26.3) provide, which older servers do not have | That code assumed "every server has this new interface"; 1.21.8 does not | It now **probes the server for the capability first** and falls back to the older approach when it is missing, so both old and new servers work |
| After the first mob failed to attach its behaviour, **no mob behaved for the rest of the run**; only `/plugman reload` brought it back (the tell-tale symptom: it works again after a reload) | The plugin treated "this one attempt failed" (a transient situation such as a chunk unloading or an entity about to be removed) as "this server cannot take over mobs", latched that verdict permanently and stopped retrying | Only a server that **genuinely does not support it** is disabled permanently; a transient failure warns once in the console and later mobs keep being tried |
| The console was flooded with debug lines starting with `[diag]` | Temporary logging left over from 1.2.0 debugging | Removed |

### Upgrade steps

1. Stop the server and overwrite the old jar with the 1.2.1 jar (the file name is unchanged).
2. Start the server and confirm the plugin is green in `/plugins`.
3. Run `/mobinteract status` once and confirm it prints normally.
4. To prove mobs are really being taken over: `forceload` an area, `summon` a mob, then check that the "known mob state" count in `/mobinteract status` goes up — a rising count means the behaviour attached successfully.

Config files, permissions and command syntax are **unchanged** in 1.2.1; your existing configs work as they are.

---

## 1.2.0 (features and feel)

> **Upgrade advice**: set `break-time.hard-cap-seconds` to **180.0** and `placement.max-per-chase` to **32**; if your `placement.yml` still has the old `block-lifetime-seconds: 60`, change it to **15**. `equip.yml` and `message.yml` are generated automatically on first start — open them once and have a look.

### Added

| Item | What it means for you |
| --- | --- |
| `message.yml` | Every text sent to players (`/mobinteract status` / `inspect` / `reload`) is now yours to edit: `&` colour codes, `{placeholders}`, multi-line YAML lists. A missing key falls back to the built-in default, so deleting one never breaks anything. `reload` reloads it too and reports how many messages it read |
| `equip.yml` | The **master gate** for spawn equipment: `chance` defaults to **0.10**, and `worlds` can override it per world name (case-insensitive). Inside the gate, `tool.give.chance` / `backpack.chance` split the share of "carries a pickaxe" versus "carries blocks" |
| `/mobinteract status` | A new "spawn equipment" line showing the effective chance and how many per-world overrides are in effect |
| `trigger.dig-below-self` | When the target is below and nearby, the mob mines **the block under itself** and drops down to keep chasing instead of waiting at the edge (on by default) |
| `trigger.ceiling-blocked` | When the ceiling blocks the way, the mob mines that block away first instead of repeatedly switching columns (on by default) |
| `debug` | Mining debug logging (off by default) — turn it on when investigating "why is this mob not mining" |
| Temporary-block renewal | When a temporary block expires and a creature is standing on it, it is renewed for a full cycle, so it no longer vanishes from under their feet |
| `targeting.yml` | **Player chase priority**: when a chaseable player is nearby, the target switches to the nearest player (within 16 blocks, checked every 10 ticks, never swapped back and forth while already chasing a player, line of sight optionally required) |
| BlockLocker compatibility | BlockLocker is detected automatically; chests / doors / trapdoors it protects are neither mined nor blown up, and the plugin waits for BlockLocker to be ready at startup |
| `pickup.only-equipped` | Only mobs that passed the spawn-equipment gate pick items up, keeping the **combined** share of "pickaxe + blocks" mobs at or under `equip.chance` |
| Uninstall cleanup fallback | On uninstall / shutdown, blocks still awaiting cleanup are written to `pending-blocks.txt` before being deleted, and the next start cleans up again — even a hard kill leaves nothing permanent behind |

### Default changes

**This is the only part of the upgrade that may need your hands.** Upgrading never overwrites your existing config files: a value **you explicitly wrote stays as written**, and only keys still on the old default (or not present at all) run with the new default. The table below lists what a fresh install gets, and why it changed.

| Config | New default | Old default | Why |
| --- | --- | --- | --- |
| `break-time.multiplier` | **4.0** | 2.0 | Halves the mining speed, so a mob no longer hollows out a wall as if it were on fast-forward |
| `break-time.hard-cap-seconds` | **180.0** | 45 | The old value made the plugin give up on hard blocks such as obsidian, calling them "cannot be mined"; skipped materials produce one console notice |
| `placement.block-lifetime-seconds` | **15** | 60 | Meant to pair with "renew while someone stands on it": blocks live briefly but never disappear when needed, leaving less litter in the world |
| `placement.max-per-chase` | **32** | 10 | The old value made long bridges / tall pillars stop halfway; with `config-version < 2` and a value of 10 it runs as 32 and warns in the console |
| `tool.give.chance` / `backpack.chance` (built-in fallbacks) | 0.8 / 0.65 | — | Aligned with the bundled yml; only effective if you delete those keys |

**One exception, stated plainly**: `placement.max-per-chase` is the only value that changes behaviour on your behalf. If your `placement.yml` has `config-version` below 2 and `max-per-chase` is still the old default 10, the plugin runs with 32 and warns — because 10 is almost certainly an untouched leftover. Every other number you wrote yourself is respected.

### Fixes

| What you saw | Why it used to happen | Now |
| --- | --- | --- |
| Long mining was cut off and restarted every 3 seconds, obsidian most of all | The "is mining stuck" timestamp was recorded once at the start and never refreshed as progress advanced, so a working job looked stuck | The check is refreshed as progress advances, so long jobs finish in one go |
| A block-breaking task was judged timed out the instant it was submitted, and the mob swung once and walked off | The value recording when the current break started was never filled in, so the timeout check was always true | The start time is recorded correctly and nothing times out instantly |
| Expired temporary blocks never disappeared, or their records were mysteriously lost | Expiry deleted the record before checking whether the chunk was loaded (so the deletion was wasted), and a failed sweep submission was never retried | An expiry table plus periodic sweeping plus retries — an expired block is always cleaned up |
| Mobs stood uselessly in front of a fence without mining | Obstacles ahead were only checked "one block diagonally", which misses the case of standing at a corner | Both horizontal axes are checked separately, so walls and corners are recognised |
| Mobs paved the ground while walking across flat terrain, leaving a trail of blocks | Any drop of up to 3 blocks counted as a gap worth bridging | Small drops are simply walked down; only deeper gaps get a bridge |
| With the ceiling blocked, mobs switched columns over and over without doing any work | There was no path for "mine the block above first" | With a pickaxe they mine that block away first; mining and placing are mutually exclusive, and the mob keeps staring at the target block while mining |
| Far more mobs had spawn equipment than `equip.chance` allowed | One code path handed out equipment without passing the master gate | The gate result is decided when the mob is taken over, and every path honours it afterwards |
| Two config keys changed nothing no matter what you set | `approach.start-distance` / `approach.timeout-ticks` were read but never used by any behaviour | Both keys are gone; leaving them in the file does nothing (you can delete them) |

### Upgrade notes

- `equip.yml` / `message.yml` are **created automatically on first start** — do not create them by hand. To change wording, edit `message.yml` and run `/mobinteract reload`.
- An older `placement.yml` is recognised (`config-version` below 2) and **your file is not rewritten**; the new defaults are only applied at runtime.
- If you run BlockLocker, test it once after upgrading: send a mob at a protected chest and confirm it does not touch it.
- To make "mobs with pickaxes mining" rarer overall, lower `chance` in `equip.yml` (default 0.10). To make an individual mob work faster or slower, adjust `break-time.multiplier` (default 4.0 — higher is slower).

---

## Related pages

- [Installation](Installation-en) — install from scratch, back up before upgrading, where the configs live
- [Mining](Mining-en) — every key in `mining.yml`, pickaxe requirements, blacklists
- [Placement](Placement-en) — every key in `placement.yml`, temporary blocks, bridges and pillaring
- [Backpack and Pickup](Backpack-and-Pickup-en) — `pickup.only-equipped` and item filtering
- [Equipment and Messages](Equip-and-Messages-en) — the `equip.yml` gate and `message.yml` wording
- [Commands](Commands-en) — `/mobinteract status` / `inspect` / `reload`
- [FAQ](FAQ-en) — plugin shows red, mobs will not mine, blocks will not disappear
