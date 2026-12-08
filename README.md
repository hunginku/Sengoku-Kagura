# Sengoku Kagura — Playtest Prototype v0.6

## Run locally
1. Extract the ZIP.
2. Open a terminal in the extracted folder.
3. Run `python -m http.server 8000`.
4. Open `http://localhost:8000` in your browser.

## v0.6 HP controls
- Select a military unit on the map to show its current HP and printed maximum.
- Use −1 / −5 and +1 / +5 controls to record damage or healing.
- **Restore maximum HP** returns the selected unit to its printed HP.
- HP is clamped between 0 and its printed maximum and is included in browser saves and JSON exports.
- Reaching 0 HP is only tracked; it does not automatically remove the unit or resolve defeat rules.

## v0.4 character-card updates
- Replaced Kaihime's heroine card and faction card with the two updated artworks supplied in `Sengoku Kagura.zip`.
- Added a dedicated **Character abilities** section at the top of the right panel.
- Heroine and faction cards are larger than unit cards, displayed with their ability text alongside them for quick reference.
- Kaihime's Advantages, Disadvantages, Burst, and faction-card abilities are transcribed from the supplied artwork.
- Click either character-card image or **View full card** to open a larger card view.
- Unit cards remain in a separate, smaller gallery below the character cards.

## Current prototype scope
- Local pass-and-play setup for 2–3 players.
- Faction and heroine selection.
- Clickable territory overlays embedded in `app.js` (no separate hex data fetch).
- Unit placement, selection, removal, and basic movement staging.
- Character-card ability panel, unit-card gallery and unit card detail view.
- Resource counters, turn/phase tracker, browser save/load, and JSON export.

## Important limitations
This is still a playtest interface, not a complete automated rules engine. Movement adjacency, combat resolution, damage application, recruitment costs, upkeep, settlement capture, and victory conditions are not enforced. HP and Attack values shown are the printed base values currently transcribed for each faction/unit combination; current HP is initialized to that unit's base HP. Combat does not yet change HP automatically; use the manual HP controls to record damage and healing during playtests.

For heroine/faction cards other than Kaihime, the artwork itself remains the source of the printed abilities in this build; the separate quick-reference text transcription is currently provided for Kaihime's two supplied updated cards.


## v0.8 — Combat controls
- Added manual attack and defend action logging against a selected opposing military unit.
- Added automatic attack damage using ATK + D3 modifier + manually entered bonus + vulnerability − damage reduction; damage floors at zero and target HP is clamped to 0..printed maximum.
- Added manual damage application as an override/recovery path. Existing direct HP adjustment controls remain available.
- Combat target selection, action records, and HP changes are part of the existing player snapshot and therefore included in save/export via unit state.
- Important limits: automatic combat does not enforce range, adjacency, line of sight, attack frequency, initiative, retreat, terrain effects, or card abilities. Enter applicable bonus/vulnerability/reduction values manually. Defend currently records the action only; it does not apply an invented defense effect.
