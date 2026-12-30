# Gloomy Bar Guild Companion

**Windows · WoW Forever 1.60.1 · Private prototype**

Gloomy Bar helps members of our Russian-speaking guild, Мрачный Бар, check their World of Warcraft addons before group activities. A single addon can install several folders. The companion shows which folders have a known source and which need a closer look before anyone replaces files.

This is a non-commercial C# project in closed testing on one PC. This repository contains the project overview and screenshots. The source and test builds remain private.

## What works today

The Windows app reads local `.toc` files for interface `16001`. It shows the folder name, installed version, CurseForge project ID and review status. Scanning works offline. Double-clicking a row opens the project, a known release or a search page in the browser.

On our test PC, the scan found **47 folders and 14 distinct CurseForge project IDs**. The Russian interface below shows Auctionator 361 and several Bagnon modules. A blank ID means the player needs to verify the source.

![Local scan showing Auctionator and the separate Bagnon folders](auctionator.png)

### Reviewing an update

The prototype includes two fixed release references for Auctionator and Questie. The highlighted row shows Questie 12.21.0 installed and 12.23.0 as a candidate. This example comes from the built-in reference. It does not reflect a live API response.

![Questie selected with a built-in stable release suggestion and related folders below](questie.png)

For supported single-folder updates, the player closes WoW, selects a trusted ZIP and confirms the change. The app checks the package structure and version, then moves the old folder to `Interface\MB-Backups` before replacement. Restoring a backup is manual. Multi-folder packages require individual review.

## Planned CurseForge integration

**API access requested.** The experimental lookup has been tested with sample data. Live checks and downloads still need end-to-end testing.

1. The player starts a check. The app requests file listings for recognized project IDs and looks for stable releases compatible with WoW Forever 1.60.1.
2. The player reviews one addon at a time. We plan to show author credits and link to each project's CurseForge page for release notes, feedback and creator support.
3. Direct downloads will require author permission, an eligible API download link and player confirmation. If a download is unavailable, the player can visit CurseForge. We will not mirror or redistribute addon archives from this repository.

## Local verification

Local tests passed for ZIP staging, rejection of unsafe archive paths, backup creation, version comparison and selection of a stable release over a newer beta in sample data.

Gloomy Bar is an independent guild project with no planned monetization. It is not affiliated with Blizzard Entertainment, Overwolf or CurseForge.
