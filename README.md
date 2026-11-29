# Canyon Vault (v1.0) — UE5 Action-Puzzle Vertical Slice

> A 3rd-person stylized desert Action-Puzzle Vertical Slice built in **Unreal Engine 5**, showcasing decoupled **Zero-Cast Interface architecture**, tactical **Dual-Ring Behavior Tree Swarm AI**, pre-arena **Inventory Snapshot checkpoints**, and an end-to-end **GPU/VRAM profiling optimization pass**.

## Gameplay Showcase

* **60-Second Highlight Trailer:** [Watch on YouTube (120+ FPS Packaged Build)](https://youtu.be/q5Ca4crXw6w)

* **Full 6-Minute Uncut Playthrough (Zone 1 → Zone 4 Victory):** [Watch Full Walkthrough on YouTube](https://youtu.be/fbk02--ya2I)

* **Playable Win64 Shipping Build (`.exe`): **[Canyon Vault (v1.0) — UE5 Action-Puzzle Vertical Slice by Sumit_404](https://sumit-404.itch.io/canyon-vault-v10-ue5-action-puzzle-vertical-slice)

## Core 4-Zone Gameplay Loop

1. **Zone 1 — Companion Narrative & Escort AI:** Meet companion NPC **Kaelen** (`BP_Character_Coursera_NPC`) with smooth camera-blend dialogues (`W_Narrative`), dual-mode walk-and-talk transitions, and dynamic quest tracking (`W_Questing`).

2. **Zone 2 — Botanical Gathering & Alchemy Crafting:** Harvest **Cave Mushrooms** and **Luminous Crystals** (with slide-in `+1` pickup toast notifications via `W_ItemToast` bound to `AC_Inventory`) and brew **Health**, **Magic**, and **Invisibility Potions** at the Alchemy Cauldron (`Actor_Crafting_Station`).

3. **Zone 3 — Stealth-to-Lockdown Combat Arena:** Use the dithered **Invisibility Shader** for silent takedowns before a 90-second arena lockdown (`BP_Actor_ArenaManager`) against **7 enemies** (2 Patrol Archers, 1 Watchtower 3D Sniper, 2 Shield Marauders, 2 Greatsword Berserkers).

4. **Zone 4 — 3-Keystone Vault Puzzle & Rescue:** Collect 3 radially launched Keystones (**Cone**, **Cylinder**, **Cube**) on arena clear and slot them into the 3-slot Vault Pedestal (`Actor_Puzzle`) to unlock the Vault Gate and complete the rescue.

## Technical Architecture

### 1. Zero-Cast Modular Communication

All cross-system interactions avoid hard Blueprint Casts to eliminate circular memory dependencies and keep assets decoupled:

* **`BPI_Character_Master`** — Health modification, death states, hit reactions (`ce_PlayHitReaction`), and inventory snapshot triggers.

* **`BPI_Arena_Interface`** — Attack token requests/releases, lockdown triggers, door locking, and full arena state resets.

* **`Interface_Character_AI`** — AI attack triggers and zero-cast movement speed switching (`Interface_Set_Move_Speed`).

* **`Interface_W_Arena_HUD`** — Live countdown timer updates, Victory/Defeat banners, and clean HUD resets.

### 2. Tactical Swarm AI (`BT_EnemyMaster` & `BB_EnemyMaster`)

* **Dual-Ring Melee Positioning + Attack Tokens:** `BP_Actor_ArenaManager` manages hold-until-death attack tokens so melee enemies never dogpile the player at once. Token holders rush the **Inner Attack Ring** (`Run`), while non-token enemies orbit dynamically in the **Outer Strafe Ring** (`BTT_GetStrafePoint`) with continuous `Set Focus` and NavMesh validity guards.

* **Watchtower 3D Sniper (`BP_AI_Bow_Tower`):** Isolated 3D `Find Look at Rotation` projectile aiming from elevated terrain without affecting ground archers or the player's camera-trace bow aiming.

* **Custom Vision Cone Perception (`BTS_PerceptionService`):** Respects player invisibility state and triggers instant arena lockdown on detection.

### 3. Pre-Arena Inventory Snapshot & Deterministic Respawn

* **Snapshot on Craft (`AC_Inventory`):** Crafting at the Zone 2 Cauldron automatically saves `Saved_Inventory` and `Saved_Inventory_Quantity` snapshots.

* **Full Arena Reset (`f_Reset_Arena_State`):** On death or `00:00` slow-mo timeout (`0.2x` dilation → `W_Dead` at `0.01x`), respawning teleports the player to `Actor_Respawn`, restores their exact pre-arena potion inventory, resets both Patrol (`Actor_Spawner_AI`) and Lockdown (`BP_EnemySpawner`) spawners, clears timers/tokens, and resets the HUD cleanly.

## GPU & VRAM Profiling Optimization Case Study

During Playtest 2 on a mid-range laptop GPU, the project hit severe frame spikes and VRAM overflow. Using Unreal Engine's **`stat gpu`** and **`stat unit`** profilers, each bottleneck was isolated and resolved without downgrading visual clarity:

| Metric | Before Optimization | After Optimization | Improvement | 
| ----- | ----- | ----- | ----- | 
| **Main Menu Frame Time** | `105.52 ms` (`9.48 FPS`) | `7.80 ms` (`60+ FPS`) | **-92.6% GPU Time** | 
| **Zone 3 Combat GPU Time** | `20.73 – 61.25 ms` | **`8.34 ms`** (`120–145 FPS` in `.exe`) | **-60% to -86% GPU Time** | 
| **VRAM Consumption** | `3.56 GB / 3.27 GB` (Red / Thrashing) | **`2.14 GB / 3.27 GB`** (Green) | **-1.42 GB VRAM** | 
| **Render Resolution** | `100% Native` | `100% Native` (`Zero Scaling Compromise`) | **Full Sharpness Retained** | 

**Key Fixes Applied:**

1. Removed `VolumetricCloud` actor (eliminated `65–79 ms` sky render spikes).

2. Disabled Lumen GI & Mesh Distance Fields; replaced with a lightweight static-capture `SkyLight`.

3. Disabled project-wide Nanite and switched Anti-Aliasing from `TSR` (`4.97 ms`) to `TAA` (`0.55 ms`) with Motion Blur off.

4. Enforced `r.Streaming.PoolSize=1000` and `r.Streaming.LimitPoolSizeToVRAM=1` in `Config/DefaultEngine.ini`.

5. Audited `DungeonEscapeMap` via **Size Map** (`965.1 MiB` total disk footprint) and packaged with compressed cooked packages.

## Controls

| Input | Action | 
| ----- | ----- | 
| **W / A / S / D** | Move | 
| **Mouse** | Camera / Aim | 
| **1 / 2** | Switch Weapon (Greatsword / Bow) | 
| **LMB** | Primary Attack (Slash / Arrow Shot) | 
| **RMB** | Heavy Cleave (Greatsword) / Scope Aim (Bow) | 
| **E** | Combat Kick | 
| **Q** | Overhead Ground Slam (Greatsword) / Bow Punch AoE (Bow) | 
| **C** | Sprint | 
| **Left Shift** | Dodge Roll (Ground & Single Air-Dodge) | 
| **F** | Interact (NPC, Loot, Cauldron, Vault Pedestal) | 
| **I** | Open / Close Inventory | 
| **Esc** | Pause / Options Menu | 

## How to Run (Packaged Build)

1. Download and extract the `DungeonEscape_v1.0.zip` archive from the Itch.io release page.

2. Run `DungeonEscape_SDE.exe`.

3. *Windows 11 Note:* Because this is an unsigned indie portfolio build, if Windows SmartScreen or Smart App Control blocks launch (`CreateProcess 11c7`), right-click the `.zip` → **Properties** → check **Unblock** before extracting.

## Roadmap — v2.0 C++ Hybrid Upgrade (`feat/cpp-hybrid-v2`)

The next engineering milestone migrates performance-critical Blueprint systems to native **UE5 C++**:

* `UInventoryComponent` — Native C++ inventory storage, recipe validation, and snapshot serialization.

* `AMasterAICharacter` — C++ base AI class with native perception/vision-cone math and hit-reaction gating.

* **Custom C++ Editor Asset Linter Plugin** — Automated pre-cook checks for unassigned DataTables, texture caps, and cast-free compliance.

**Developed by [Sumit Kushwaha](https://www.google.com/search?q=https://github.com/Sumit404-MAX)** | B.Tech Final Year — Unreal Engine 5 & C++ Game Programming Portfolio