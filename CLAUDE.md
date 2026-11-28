# KingsCoup

## Current state

> Sections 1, 2 and 6 are stable. Sections 3, 4 and 5 are moving: trim or rewrite them as work progresses.
> Handover written 2026-11-28.

---

## 1. Project overview (stable)

- **What:** 2.5D turn-based pixel-art RPG (Octopath Traveler / Sea of Stars style), story inspired by a D&D campaign. Full design decisions live in `memory/kingscoup_game_design.md` (Claude auto-memory) — treat as source of truth for "what the game is".
- **Stack:** Unreal Engine 5.8, **Blueprints only** (no C++ module). Plugins: PaperZD, CommonUI, GameInput, Modeling Tools, plus the editor MCP plugins `ModelContextProtocol`, `EditorToolset`, `Terminal`.
- **Project file:** `KingsCoup.uproject` (EngineAssociation 5.8). Engine at `C:\Program Files\Epic Games\UE_5.8`.
- **Open the editor:**
  ```powershell
  & "C:\Program Files\Epic Games\UE_5.8\Engine\Binaries\Win64\UnrealEditor.exe" "C:\Users\jorda\Documents\Unreal Projects\KingsCoup\KingsCoup.uproject"
  ```
- **Run / test:** no build step and no automated tests. Press Play (PIE) in the editor. Overworld test level: `/Game/Blueprints/Overworld/KingsfieldCastleDungeon` (game mode `GM_Overworld`). Battle is tested through `GM_Combat`.
- **Claude's access to the editor:** the `unreal-mcp` MCP server (tools `list_toolsets`, `describe_toolset`, `call_tool`). The editor must be open and the MCP plugin running. Last session it was refusing connections (ECONNREFUSED): if it fails, ask the user to check the editor is open and retry.
- **Content layout:**
  - `/Game/Blueprints/Core/` — `BP_PartyManager`, `BP_KingsCoupGameInstance` (holds `PartyManager`, `BondManager`, `EncounterManager`), `F_*` structs, `E_*` enums
  - `/Game/Blueprints/Combat/` — `GM_Combat`, `BP_TurnManager`, `BP_CombatUnitBase`, `BP_PlayerCombatUnit`, `BP_EnemyCombatUnit`, components (`BP_StatsComponent`, `BP_AbilityLoadoutComponent`, ...), `BFL_Stats`, `BFL_CombatMath`
  - `/Game/Blueprints/Overworld/` — `BP_PlayerOverwordPawn` (typo in name, rename optional), `GM_Overworld`, `Input/IA_Move`, `Input/IA_Menu`, `Input/IMC_Overworld`
  - `/Game/Data/Characters/` — `DA_CharacterDefinition` + per-character assets and `Sprites/`, `Portraits/`
  - `/Game/UI/` — `WBP_CommonButton`, `CBS_CommonButton`, `Art/` (`T_UI_*`), `Battle/`, `Overworld/`

## 2. Conventions (stable)

**How the user works with Claude**
- **The user writes all Blueprint logic themselves, to learn. Claude must not write, rewire or fix graphs** (no `write_graph_dsl` / `connect_pins` / `create_node` on gameplay graphs), and must not offer to.
- Claude gives pin-by-pin breakdowns, and when asked to "check it" reads the graph back through the tools and reports problems without fixing them.
- Claude may do UI and asset edits occasionally (widget slot/property tweaks, texture settings, data-asset fields, imports). When it does, say exactly what changed and which items are variables.
- Claude's tools cannot add widgets to a Widget Blueprint layout or create a new Widget Blueprint from scratch. The user builds layouts from a spec of named widgets (tick **Is Variable** on anything the graph reads).
- **Never add `Co-Authored-By` lines or any AI attribution to commit messages or PR descriptions.** Commit only when asked.
- Use the word "Overworld" (not "Exploration") in file and asset names.

**Naming and patterns**
- Prefixes: `BP_` actors/components, `GM_` game modes, `WBP_` widgets, `DA_` data assets, `F_` structs, `E_` enums, `BFL_` function libraries, `BPI_` interfaces, `IA_`/`IMC_` input, `T_` textures, `FB_` flipbooks.
- **Ability references are hard refs everywhere. Character IDs are soft refs** (`Soft Object Reference -> DA_CharacterDefinition`), including function params, roster keys and arrays.
- Data assets are shared and read-only. Per-character progress lives in `F_CharacterRuntimeState` inside `BP_PartyManager.RosterState`. Edit with copy / modify / Set Array Elem; for maps or arrays inside structs use a local variable, then Set Members.
- Status (Learned / Learnable / Locked) is derived, never stored.
- Derived stats are calculated, not stored: use `BFL_Stats.GetEffectiveStats(BaseStats, GrowthStats, Level)`. Do not make a second copy of this maths. Store only what changes (`CurrentHP`, `CurrentMP`, `Level`, `CurrentXP`).
- UI: Common UI. Screens are `CommonActivatableWidget`; the overworld root is `WBP_OverworldRoot` with a `MenuStack` (`CommonActivatableWidgetStack`). Only the top widget in a stack is displayed.

## 6. Gotchas (stable)

**Editor tooling**
- Edit widgets via the **source** path (`/Game/UI/.../WBP_X.WBP_X:WidgetTree.<Name>`), never `WBP_X_C:WidgetTree`: compiling regenerates the class copy and reverts edits. Widget object names are like `HorizontalBox_179`, `Image_244`, not the hierarchy labels.
- `programmatic.execute_tool_script` rolls back everything if the script errors. Duplicating into a missing folder returns false.
- `read_graph_dsl` is lossy: it labels pins/nodes oddly (a `Set` node's output printed as a nested call, "Class|BPStatsComponent|GetBaseStats" for a plain variable get, `GetCharacterState` shown twice for one node) and does not show bodies attached to Enhanced Input event pins. Use `find_nodes` (title `""`) + `get_node_infos` to verify real wiring; a script that follows Knot reroutes works well.
- `compile_blueprint` returns null: it does not report errors. Read the Output Log if a compile looks broken.
- Flipbook `KeyFrames` can't be shrunk with `set_properties`; use `reset_properties` first. Sprite pivot and pixels-per-unit are not exposed in the Property Matrix.
- Common UI: `OnDisplayedWidgetChanged` is not exposed to Blueprints. `Clear Widgets`, `Get Active Widget`, `Get Num Widgets` are.
- Blueprint rules: a function with outputs needs every path to return; pure functions can't contain loops; `Make`/`Break` struct pin names carry GUID suffixes.

**Visual / engine settings**
- Pixel-art textures: LOD group 2D Pixels (UI art: UI group), compression `TC_EditorIcon`, and **Auto Exposure off** in the level's post-process, otherwise colours shift and the floor goes white under the default 10-lux light.
- Camera/coordinates: sprites face +Y; camera looks along +Y (spring arm yaw 90, pitch -35); screen-right is world -X; sprite component yaw 180. Camera component's own rotation must stay zero.
- Controller: gamepad works through DS4Windows (user-side).
- While the game is paused, Enhanced Input events don't fire (Common UI still works) and flipbook animation freezes.
- Widget designer "Fill Screen" preview stretches the root; switch to **Desired on Screen** to judge real size.

**Dead ends**
- Creating a Widget Blueprint with `BlueprintTools.create` fails (`WidgetBlueprint` class); duplicating an existing widget works but its tree can't be extended by tools.
- A first image-generation prompt for the portrait was blocked by the generator's content filter; the portrait is already imported, so no need to repeat.

---

## 3. Decisions made (moving)

- **AP learning (settled 2026-11-20):** pick one ability to learn per character; each battle's `APReward` goes only to the current learning target (one ability per fight, overflow lost, progress on other abilities kept). After a won battle every member of the **current party group** (active + bench) gets AP and XP; other groups get nothing until the story switches to them. Tier 2+ will unlock via Skill Wheel story points; the temporary rule is `Tier > 1 = Locked`.
- **Pause menu without a real pause:** do not use `Set Game Paused`; it freezes idle animations. Use `Set Ignore Move Input` on the controller (+ `Stop Movement Immediately`) and reverse it in `CloseMenu`.
- **Menu layout (from user mock):** party cards in a 2-column x 4-row grid on the left, command buttons on the right. Card shows portrait, name, level, `HP: cur/max`, `MP: cur/max` (no bars). Clicking Abilities moves focus to the party list; choosing a character shows that character's ability list in the right column. The menu works in three modes (Commands / Select character / View abilities) inside one `WBP_Menu`, because the party list must stay visible (stack pushes hide it). Back steps down one mode.
- **Stats are calculated on demand** through one shared function (see conventions). Cache only if stats become expensive, via a single `RecalculateStats` called from level-up / equip / respec / skill unlock.
- `GetEffectiveStats` repetition was left as is (works and readable).
- Characters stay soft refs, abilities hard refs.

## 4. Current state (moving)

**Finished and verified**
- AP learning system in `BP_PartyManager`: `GetCharacterState`, `GetAbilityStatus`, `GetAbilityProgress`, `AddAbilityProgress`, `LearnAbility`, `SetLearningTarget`, `PickNextLearnable`, `GrantAP`, `GrantExp`. Battle loadout reads `LearnedAbilityIDs`.
- Overworld: pawn `BP_PlayerOverwordPawn` walks in 8 directions (gamepad), idle/walk flipbooks for Turalyon, test level `KingsfieldCastleDungeon` with camera, sky and grey floor `MI_Floor_Grey`.
- `IA_Menu` -> `GM_Overworld.OpenMenu` creates `WBP_OverworldRoot` and pushes `WBP_Menu`; menu panel positioned top-right.
- `BFL_Stats.GetEffectiveStats` (verified wiring); `BP_StatsComponent.GetEffectiveStats` calls it.
- `DA_CharacterDefinition.Portrait` (Texture2D, instance editable) added; `DA_Character_Turalyon.Portrait` = `/Game/Data/Characters/Turalyon/Portraits/TuralyonPortrait` (1075x901, not square, LOD group UI).
- `BP_PartyManager.GetCurrentPartyMemberIDs` returns active + bench IDs (two sequential loops into a local `Characters`; verified).
- `WBP_PartyMemberCard` (`/Game/UI/Overworld/`, parent CommonButtonBase): layout built; `Setup` function verified correct.

**Half-done**
- `/Game/UI/Overworld/WBP_PartyMemberCard`:
  - Event Construct is empty: must call `Setup`.
  - Dispatcher is named `OnClicked` with no inputs: rename to `OnCardSelected` with a `CharacterID` input (clashes with the parent's `OnClicked`); fire it from the parent's On Clicked event.
  - Confirm `CharacterID` has Instance Editable + Expose on Spawn, then compile.
  - `ToText(Float)` for Max HP/MP: set MaximumFractionalDigits to 0.
  - Portrait: add Is Valid check (Finn and Michael have no portrait).
  - Background `Image_244` (T_UI_Panel, Box 0.2 margins) is the last child of `Overlay_148`: drag it to the first position so it draws behind. Box margin value is a guess; tune if the border looks wrong.
- `/Game/UI/Overworld/WBP_Menu`: no `PartyList` Uniform Grid yet; no `BuildPartyList`; Abilities and Resume buttons, Get Desired Focus Target (currently `ItemsBtn`), Get Desired Input Config and click handlers incomplete. Back handler should return **true** with the cast output wired into `CloseMenu`.
- `/Game/Blueprints/Overworld/GM_Overworld`: still uses `Set Game Paused` in `OpenMenu`/`CloseMenu` (see decisions).

**Known problems / unverified**
- **Two menus can be opened**; cause not confirmed (check the `IA_Menu` event uses the **Started** pin, not Triggered; check for a second pawn/Player Start). Guards in `OpenMenu` (`OverworldRoot` valid or `MenuOpen`) look correct.
- Pawn animation: index 8 out of range makes the sprite vanish at one stick angle. Fix: `( Round(angle / 45) + 8 ) % 8` with Round first, then integer `%` (current graph does float `%` then Round). Not confirmed fixed.
- `GM_Combat.BattleEndedHandler` payout (`APReward`/`XPReward` summed over defeated `BP_EnemyCombatUnit`, applied to current group `Members`) and the `GrantXP` index check: unverified.
- The party may not exist when the overworld loads: confirm `InitNewParty` / `AddCharacterToRoster` runs there, otherwise the party grid is empty.
- Leftovers: obsolete `MaxHPCap` / `MaxMPCap`, `ChooseAction` Cast Failed, `ContinueBtn` defeat branch, old `Idle/Flipbook` sprite folder to delete, level should move to `/Game/Levels/`.
- Uncommitted work: git shows many modified and untracked assets under `Content/`; commit only when the user asks.

## 5. Next steps (moving)

1. Card: call `Setup` from Construct; rename/fix the dispatcher; confirm Expose on Spawn; reorder the background image.
2. Menu: add `PartyList` (Uniform Grid, **Is Variable**, Min Desired Slot 560x140, padding ~6; the user adds it, Claude can then set the sizes); write `BuildPartyList` (Create Widget with `CharacterID` pin, Add Child to Uniform Grid, Row = index / 2, Column = index % 2, bind `OnCardSelected` to a custom `OnCharacterChosen`); call it from On Activated.
3. Replace `Set Game Paused` with `Set Ignore Move Input`; switch `IA_Menu` to Started; resolve the two-menus bug; apply the animation rounding fix.
4. Finish `WBP_Menu` (modes, focus target, input config, Abilities/Resume).
5. Abilities screen: `WBP_AbilityRow` (name, tier, status, progress, learning marker, click -> `SetLearningTarget`), then `WBP_AbilitiesPanel(CharacterID)` built from `AbilityPool`, shown in the right column.
6. Verify the battle payout in `GM_Combat` and `GrantXP`.
7. Later: battle Abilities menu, Skill Wheel tier unlock (replace `Tier > 1 = Locked`), overworld -> battle transition with field enemies, cleanup list above, commit.
