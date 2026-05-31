# ReaperDeathKeep

RocketMod plugin for Unturned.

## What It Does

- Keeps a player's primary weapon inventory page on death when `KeepPrimary` is enabled.
- Keeps a player's secondary weapon inventory page on death when `KeepSecondary` is enabled.
- Removes those saved items from the death inventory immediately so they do not drop.
- Restores the saved items after the player revives.
- Optionally sends the player a chat message after restore.

Saved death items are kept in memory only. If the server or plugin restarts before the player revives, pending saved items are lost.

## Commands

None.

## Install

Drag the included `Plugins` folder into the server's `Rocket` folder.

```text
Rocket/
  Plugins/
    ReaperDeathKeep.dll
    ReaperDeathKeep/
      ReaperDeathKeep.configuration.xml
      ReaperDeathKeep.en.translation.xml
```

No extra `Libraries` DLLs are required beyond normal Rocket/Unturned server libraries.

## Current Server Config

- `KeepPrimary`: true
- `KeepSecondary`: true
- `RestoreDelaySeconds`: 1.5
- `NotifyPlayer`: true

