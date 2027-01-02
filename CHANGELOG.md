# Changelog

## Unreleased

## 0.5.3

### Fixed

- No more "Auras cannot be accessed" error from the quest tracker when you level up in combat or fight in a dungeon.

## 0.5.2

### Fixed

- The item button next to a tracked quest can be clicked again. Before, the clickable quest text covered it.

## 0.5.1

### Changed

- A quest you untrack stays untracked when you come back to its zone or log in again. Before, it came back as soon as you changed zone.

### Fixed

- A quest you focus from a map icon stays tracked while it is focused, also when it is in another zone. Before, it was untracked again right away and lost the focus.
- In a dungeon that has no map, the zone section no longer lists quests from the whole continent.

## 0.5.0

First release on CurseForge.

### Features

- Quests for the zone you're in are tracked automatically, and change as you travel.
- Tick a quest in the quest log to pin it. Pinned quests stay tracked in every zone and show where to go.
- Finished quests move to a **Ready to turn in** section. It hides when it's empty.
- Each section is sorted by distance, nearest first. The order changes at most every 15 seconds.
- Click anywhere on a tracked quest to open it in the quest log.
- Zone headers in the quest log show how many quests are grey, green, yellow, orange and red.
- Dungeons and raids count as a zone. When flying, the tracker waits until you land to switch zones.

### Fixed

- The tracker updates more reliably when quest progress changes.

## 0.4.0

First version shared.

- Quests for your zone are tracked automatically, in a section named after the zone.
- Tick a quest in the quest log to pin it. Pinned quests stay tracked in every zone.
- Pinned quests from other zones say where to go and where you got them.
- Dungeons and raids count as a zone.
- On a flight path or flying mount, the tracker waits until you land to switch zones.
