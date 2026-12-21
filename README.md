![Logo](logo-text.png)

![Hero: the UI at 3440 x 1440](/screenshots/3440x1440/hero-3440.png)

## Table of Contents

- [About the Design](#about-the-design)
- [Supported Resolutions](#supported-resolutions)
- [Addon List](#addon-list)
- [Installation](#installation)
    - [Set Interface Scale](#set-interface-scale)
    - [Blizzard UI Layout](#blizzard-ui-layout)
    - [FlareUI Profile](#flareui-profile)
    - [DynamicCam Profile](#dynamiccam-profile) (_Optional_)
- [Updating](#updating)
- [Screenshots](#screenshots)
    - [3440 x 1440](#ultrawide-1440p-3440-x-1440)
    - [2560 x 1440](#1440p-2560-x-1440)
- [FAQ](#faq)
- [Feedback](#feedback)
- [License](#license)

## About the Design

This UI is built for maximum immersion in Forever's world. It does this mainly by fading out most of the interface depending on the situation, so the screen stays clear unless you need something.

The minimap, micro menu, and buffs are **always visible**. Everything else fades out and returns when it's relevant:

| Element | Visible when |
| --- | --- |
| Action bars | In combat, or when you have an attackable target |
| Unit frames | In combat, when you have an attackable target, or when you're missing health |
| Chat | You have new messages, or you're in combat |
| Threat and damage meter (combined) | In combat, or when in an instance or battleground |
| Cooldown manager | In combat |
| Quest tracker and XP bar | You're not in a capital city |

Any element that can fade out can be seen immediately by **mousing over** it. Elements that fade out and aren't directly related to combat do so gradually, fading out and back in smoothly instead of sharply popping in and out. They also have a short delay before the fadeout begins.

Together with [Spoken](https://www.curseforge.com/wow/addons/spoken) and [Dialogue UI](https://www.curseforge.com/wow/addons/dialogueui), these settings encourage a slower-paced, more traditional RPG way of playing WoW.

## Supported Resolutions

| Resolution | Aspect ratio | Blizzard layout | Layout name | FlareUI profile |
| --- | --- | --- | --- | --- |
| 3440 x 1440 | 21:9 | [layout file](resolutions/3440x1440/blizzard-edit-mode-layout-3440x1440.txt) | `SadSeagull - 3440x1440` | [profile file](resolutions/3440x1440/flareui-profile-3440x1440.txt) |
| 2560 x 1440 | 16:9 | [layout file](resolutions/2560x1440/blizzard-edit-mode-layout-2560x1440.txt) | `SadSeagull - 2560x1440` | [profile file](resolutions/2560x1440/flareui-profile-2560x1440.txt) |
| 1920 x 1080 | 16:9 | [layout file](resolutions/1920x1080/blizzard-edit-mode-layout-1920x1080.txt) | `SadSeagull - 1920x1080` | [profile file](resolutions/1920x1080/flareui-profile-1920x1080.txt) |

**Settings used:** Field of view `75`, FlareUI interface scale `Pixel Perfect`.

**Other resolutions:** use the layout with the same aspect ratio (for example, 3840 x 2160 can use 2560 x 1440) and adjust frames in Edit Mode as needed.

**Classes:** I play **Warrior**, so the cooldown manager is configured for that class. You'll need to set it up for any other class.

## Addon List

| Addon | Purpose |
| --- | --- |
| [**FlareUI**](https://www.curseforge.com/wow/addons/flareui) | Main UI addon |
| [SharedMedia Additional Fonts](https://www.curseforge.com/wow/addons/shared-media-additional-fonts) | Extra fonts used by the UI |
| [DynamicCam](https://www.curseforge.com/wow/addons/dynamiccam) | Dynamic camera settings and situations |
| [Dialogue UI](https://www.curseforge.com/wow/addons/dialogueui) | Quest and NPC dialogue window |
| [Spoken](https://www.curseforge.com/wow/addons/spoken) | Voiced quest dialogue, gossip, zone lore, and books |
| [Auctionator](https://www.curseforge.com/wow/addons/auctionator) | Auction house improvements and price tracking |
| [CozyFire](https://www.curseforge.com/wow/addons/cozyfire) | Marks campfires on the map with buff tooltips |
| [Forever World Map](https://www.curseforge.com/wow/addons/forever-simple-world-map) | Improved world map |
| [DungeonJournal](https://www.curseforge.com/wow/addons/dungeonjournal) | Dungeon quests, bosses, and loot reference |
| [Forever Leveling BiS](https://www.curseforge.com/wow/addons/forever-leveling-bis) | Best-in-slot gear suggestions while leveling |
| [What's Training?](https://www.curseforge.com/wow/addons/whats-training) | Shows which abilities your class trainer offers |

## Installation

1. **Install the addons** from the [Addon List](#addon-list). Use an addon manager such as [WoWUp](https://wowup.io/), or copy them into your `Interface/AddOns/` folder. Make sure they're all enabled on the character select screen.
2. [**Set FlareUI's interface scale to `Pixel Perfect`**](#set-interface-scale). Do this first, because the layouts are built for it.
3. [**Import the Blizzard Edit Mode layout**](#blizzard-ui-layout) for your resolution.
4. [**Import the FlareUI profile**](#flareui-profile) for your resolution.
5. *(Optional)* [**Import my DynamicCam settings**](#dynamiccam-profile).

Find your resolution's files in the [Supported Resolutions](#supported-resolutions) table.

### Set Interface Scale

1. Type `/fui` to open FlareUI's settings.
2. Go to `General > Interface`.
3. Change `UI Scale` to `Pixel Perfect`.

### Blizzard UI Layout

1. Open the layout file for your resolution and copy its entire contents.
2. Open the game menu (`Esc`) and choose **Edit Mode**.
3. Open the layout dropdown and choose **Import**.
4. Paste the string and name the layout exactly as shown in the table, for example `SadSeagull - 3440x1440` (case sensitive).

Importing creates a new layout and leaves your existing layouts untouched.

### FlareUI Profile

1. Open the profile file for your resolution and copy its entire contents.
2. Open the FlareUI settings (`/fui`).
3. Go to the profiles section and click **Import**.
4. Paste the string and name the profile exactly `SadSeagull` (case sensitive).

> If the profile name doesn't match, FlareUI may not load these settings and could fall back to its own defaults.

### DynamicCam Profile

This step is optional.

1. **Close the game completely.** WoW overwrites saved variables when you log out.
2. Download [`DynamicCam.lua`](DynamicCam.lua) from this repository.
3. Open it in a text editor, search for `YOUR_CHARACTER_NAME`, and replace it with your character's name. <!-- confirm whether the realm is also needed -->
4. Back up any existing `DynamicCam.lua` in `World of Warcraft\_forever_\WTF\Account\<ACCOUNT NAME>\SavedVariables\`, where `<ACCOUNT NAME>` is your account's folder inside `WTF\Account\`.
5. Place the edited file in that folder and start the game.

## Updating

To update, re-import the layout and profile for your resolution, and replace `DynamicCam.lua` if you use it. Importing over an existing profile overwrites your changes, so export your current Edit Mode layout and FlareUI profile first if you want to keep them.

## Screenshots 

### Ultrawide 1440p (3440 x 1440)

### Open World

![Open World](/screenshots/3440x1440/open-world-3440.png)

### Combat

![Combat](/screenshots/3440x1440/combat-3440.png)

### Rest Area Interior

![City Interior](/screenshots/3440x1440/city-interior-3440.png)

### Town

![Town](/screenshots/3440x1440/town-3440.png)

### Camping

![Camping](/screenshots/3440x1440/camping-3440.png)

### Dialogue

![Dialogue](/screenshots/3440x1440/dialogue-3440.png)

### Edit Mode

![Edit Mode](/screenshots/3440x1440/edit-mode-3440.png)

### 1440p (2560 x 1440)

### Open World

![Town](/screenshots/2560x1440/open-world-2560.png)

### Combat

![Combat](/screenshots/2560x1440/combat-2560.png)

### Town

![Town](/screenshots/2560x1440/town-2560.png)

### Edit Mode

![Edit Mode](/screenshots/2560x1440/edit-mode-2560.png)

## FAQ

**Where did my action bars go?** They fade out by design. Enter combat, target something attackable, or mouse over the spot. See [About the Design](#about-the-design).

**How do I see everything at once?** Open Edit Mode. See the Edit Mode screenshots.

**The import failed, or the layout looks wrong.** Check that all addons are enabled, the scale is `Pixel Perfect`, you copied the whole string, and you picked the file for your resolution.

**The cooldown manager is empty on my class.** I've only configured it for Warrior, so you'll need to set it up for your class.

## Feedback

Found a problem? [Open an issue](../../issues).

## License

Released under the [MIT License](LICENSE). This covers the configuration files in this repository only. The addons aren't included and have their own licenses.
