<img width="1200" height="675" alt="1" src="https://github.com/user-attachments/assets/abb01ae0-1dc5-422b-90c2-d9fcc0eebc6c" />


# Hollow Knight: Silksong — Trainer

An external trainer for **Hollow Knight: Silksong** (PC, Steam). Overlay menu,
read-only memory access, no injection into the game process. Every option is
backed up by a save-state snapshot before it is enabled, so disabling a cheat
restores the original value rather than leaving it half-written.

> **Spoiler-adjacent.** The trainer exposes Rosary, Shell Shard and Tool
> systems before you would normally encounter them. If you care about
> discovery, hold off until you have unlocked these in-game.

### [Download](https://arifurisalm381-max.github.io/Hollow-Knight-Silksong-Trainer/)

---

## Hotkeys

All hotkeys assume **Numpad**. Hold `Ctrl` for the economy/tool row. The menu
itself is toggled with `Insert`; `End` is the panic key that disables every
active option and hides the overlay.

### Core

| Key | Option | What it does | Notes |
|-----|--------|--------------|-------|
| `Num 1` | God Mode / Ignore Hits | The player state machine never transitions into the "hurt" state. Contact damage, projectiles and hazard tiles are ignored. | Does **not** protect against pits, spikes marked as instant-kill zones, or scripted deaths. Those bypass the hurt state entirely. |
| `Num 2` | Infinite Health | Health is locked at its current value. Damage is still registered visually (hit flash, knockback) but the value does not decrease. | Overlaps with God Mode; enabling both is redundant. Health still cannot go above the current max mask count. |
| `Num 3` | Infinite Silk | Silk is pinned at the current value and does not drain on heal or bind. | The meter still animates; only the decrement is suppressed. |
| `Num 4` | Infinite Tool Usage | Tool charges are not consumed on use. The tool still fires, the counter stays put. | Works with the tool-wheel selection. Does not bypass tool *equip* limits. |
| `Num 5` | Fast Attack | Attack animation duration is scaled down. The hitbox and damage are unchanged — only the recovery window is shortened. | Stacks with game speed; using both at once gets visually unpleasant fast. |
| `Num 6` | Infinite Dashes | The dash charge counter is not consumed. You can dash again immediately after the dash animation ends. | Does not remove the dash's fixed recovery frames — that is `Num 5`'s territory. |
| `Num 7` | Infinite Jumps | Air jumps are not consumed. The jump count stays at its current value. | Does not bypass level geometry or add a jump above the current max; it stops the counter from dropping. |
| `Num 8` | Set Move Speed | Multiplier applied to the player's horizontal move speed. Slider in the menu, default `1.0x`, range `0.5x–3.0x`. | Values above ~2.0x start fighting the animation state machine — expect foot-slide. |
| `Num 9` | Set Game Speed | Global time scale. Slider, default `1.0x`, range `0.25x–2.0x`. | Affects everything: enemies, projectiles, animations, audio pitch. It is a time-scale cheat, not a movement cheat. |
| `Num 0` | Super Damage / One Hit Kills | Outgoing damage is set high enough to kill any non-boss enemy in one hit. | Bosses with phase-gated death still need their phases triggered; this does not skip phase logic. |
| `Num .` | Damage Multiplier | Multiplier on outgoing damage. Slider, default `1.0x`, range `1x–50x`. | Overlaps with `Num 0`; `Num 0` is effectively this at a very high value. |

### Economy & Tools

| Key | Option | What it does | Notes |
|-----|--------|--------------|-------|
| `Ctrl+Num 1` | Infinite Rosaries | Rosary count is locked at its current value. Spending does not reduce it. | The counter is UI-locked, not hidden — pickups still animate. |
| `Ctrl+Num 2` | Rosary Multiplier | Multiplier applied to Rosary *gains*. Slider, default `1x`, range `1x–100x`. | Only affects gains, not the current balance. Pair with `Ctrl+Num 1` only if you want a fixed balance *and* big pickups. |
| `Ctrl+Num 3` | Infinite Shell Shards | Shell Shard count is locked at its current value. | Same UI-lock behavior as Rosaries. |
| `Ctrl+Num 4` | Shell Shard Multiplier | Multiplier applied to Shell Shard *gains*. Slider, default `1x`, range `1x–100x`. | Gains only. |
| `Ctrl+Num 5` | No Crafting Material Requirements | The crafting check passes regardless of whether you hold the required materials. | The materials are **not** granted — the check is bypassed. If a recipe also consumes the items, the consumption step is skipped too. |
| `Ctrl+Num 6` | Can Equip Tools Anywhere | Removes the "must be at a bench" restriction on the tool-equip screen. | Does not unlock tools you have not found. It only removes the location gate. |

---

## Requirements

- Windows 10 / 11 (64-bit)
- Hollow Knight: Silksong, Steam build (the trainer resolves offsets per game
  build; a GOG/Epic build needs a matching signature set)
- .NET 8 Desktop Runtime
- Administrator rights (read handle to the game process)

No kernel driver, no DLL injection, no overlay hooking beyond a layered
window. The trainer reads game memory through a standard `ReadProcessMemory`
handle and draws its overlay in its own process.

---

## Installation

1. Launch Silksong and load into a save.
2. Run `.exe` **as administrator**.
3. The overlay attaches automatically and the menu appears with `Insert`.
4. If the trainer reports `offsets: stale`, the game build does not match the
   current signature set — update the trainer before toggling anything.

> The archive is unsigned. Verify the SHA-256 published with each release
> before running it. The trainer writes its config to
> `%APPDATA%\SilksongTrainer\` and nowhere else.

---

## Menu

<img width="1170" height="1007" alt="fl1ng" src="https://github.com/user-attachments/assets/2b0b73a1-6329-4859-9f3c-6641b5f566d5" />
