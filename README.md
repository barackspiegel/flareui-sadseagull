# SadSeagull's UI
Details on my personal UI setup in World of Warcraft: Forever, built for maximum immersion and ease of use.
 
![Hero](screenshots/hero.png)
 
## Table of Contents
 
- [Requirements](#requirements)
- [Addon List](#addon-list)
- [Installation](#installation)
- [Blizzard UI Layout](#blizzard-ui-layout)
- [FlareUI Profile](#flareui-profile)
- [DynamicCam Profile](#dynamiccam-profile)
- [Screenshots](#screenshots)
- [Updating](#updating)
- [Credits](#credits)
- [License](#license)

## Immersion-First Design
 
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
 
Any element that can fade out can be seen immediately by **mousing over** it.
 
Elements that fade out and aren't directly related to combat do so gradually, fading out and back in smoothly instead of sharply popping in and out. They also have a short delay before the fadeout begins.
 
Together with [Spoken](https://www.curseforge.com/wow/addons/spoken) and [Dialogue UI](https://www.curseforge.com/wow/addons/dialogueui), these settings encourage a slower-paced, more traditional RPG way of playing WoW.

## Requirements
 
| Setting | Value |
| --- | --- |
| **Resolutions** | `3440 x 1440, `2560 x 1440`, and `1920 x 1080` |
| **Primary class** | Warrior |

> This UI is designed around the resolutions listed above and uses the `Pixel Perfect` UI scale setting in FlareUI. On other resolutions or aspect ratios, frame positions will likely need adjusting.
> **Class note:** This UI is primarily configured for the **Warrior** class. The cooldown manager will need to be configured for other classes.
 
## Addon List
 
| Addon | Purpose |
| --- | --- |
| [**FlareUI**](https://www.curseforge.com/wow/addons/flareui) | **Main UI addon** (profile must be named `Default`) |
| [Auctionator](https://www.curseforge.com/wow/addons/auctionator) | Auction house improvements and item price tracking |
| [CozyFire](https://www.curseforge.com/wow/addons/cozyfire) | Marks campfires on the map and adds tooltips for the buffs they give |
| [Forever World Map](https://www.curseforge.com/wow/addons/forever-simple-world-map) | Improved world map |
| [SharedMedia Additional Fonts](https://www.curseforge.com/wow/addons/shared-media-additional-fonts) | Adds additional fonts for use by other addons |
| [DynamicCam](https://www.curseforge.com/wow/addons/dynamiccam) | Dynamic camera settings and situations |
| [Dialogue UI](https://www.curseforge.com/wow/addons/dialogueui) | Quest and NPC dialogue window |
| [DungeonJournal](https://www.curseforge.com/wow/addons/dungeonjournal) | Dungeon quests, bosses, and loot reference |
| [Forever Leveling BiS](https://www.curseforge.com/wow/addons/forever-leveling-bis) | Best-in-slot gear suggestions while leveling |
| [Spoken](https://www.curseforge.com/wow/addons/spoken) | Voiced quest dialogue, gossip, zone lore, and books |
| [What's Training?](https://www.curseforge.com/wow/addons/whats-training) | Shows which abilities are available at your class trainer |
 
## Installation
 
1. **Install all addons** from the [Addon List](#addon-list) above. You can use an addon manager such as [WoWUp](https://wowup.io/), or install them manually into your `Interface/AddOns/` folder.
2. **Import the Blizzard Edit Mode layout** (see [Blizzard UI Layout](#blizzard-ui-layout)).
3. **Import the FlareUI profile** (see [FlareUI Profile](#flareui-profile)).

## Blizzard UI Layout

The Blizzard Edit Mode layout used by this setup is titled according to its resolution.
 
The layout strings are stored in this repository: 

- 3440 x 1440: [`blizzard-edit-mode-layout.txt`](blizzard-edit-mode-layout.txt).
- 2560 x 1440: [`blizzard-edit-mode-layout-2560x1440.txt`](blizzard-edit-mode-layout-2560x1440.txt).
- 1920 x 1080: [`blizzard-edit-mode-layout-1920x1080.txt`](blizzard-edit-mode-layout-1920x1080.txt).
 
To import it:
 
1. Open the file and copy its entire contents.
2. Open the game menu (`Esc`) and choose **Edit Mode**.
3. Open the layout dropdown and choose **Import**.
4. Paste the string and name the layout exactly according to your resolution (case sensitive):
- 3440 x 1440: `SadSeagull - 3440x1440`.
- 2560 x 1440: `SadSeagull - 2560x1440`.
- 1920 x 1080: `SadSeagull - 1920x1080`.

If you'd rather keep your existing layout, you can **rename it** to one of the above instead, but its frame positions won't match the screenshots.
 
## FlareUI Profile
 
[FlareUI](https://www.curseforge.com/wow/addons/flareui) is the main addon that drives this UI. The FlareUI profile used by this setup is titled **`Default`**.
 
The profile strings are stored in this repository for each resolution:

- 3440 x 1440: [`flareui-profile.txt`](flareui-profile.txt).
- 2560 x 1440: [`flareui-profile-2560.txt`](flareui-profile-2560.txt).
 
To import it:
 
1. Open the file for your resolution and copy its entire contents.
2. Open the FlareUI settings (`/fui`).
3. Go to the profiles section and click **Import**.
4. Paste the string and name the profile exactly `SadSeagull` (case sensitive).

If you already have a profile, you can **rename it to `SadSeagull`** instead, but your settings won't match this setup.
 
> If the profile name doesn't match, FlareUI may not load these settings and could fall back to its own defaults.

## DynamicCam Profile

To import my DynamicCam settings:

1. Download the [`DynamicCam.lua`](DynamicCam.lua) file from this repository.
2. Edit line 14 and replace `YOUR_CHARACTER_NAME` with the name of your character.
3. Save the changes and then place the file in the `World of Warcraft\_forever_\WTF\Account\<ACCOUNT NAME>\SavedVariables\` directory.

## Screenshots 

### (3440 x 1440)

### Out of Combat / Open World
 
![Open World](screenshots/open-world.png)
 
### Combat
 
![Combat](screenshots/combat.png)

### City Interior
 
![City Interior](screenshots/city-interior.png)

### Town / Rest Area
 
![Town](screenshots/town.png)

### Camping
 
![Camping](screenshots/camping.png)

### Dialogue
 
![Dialogue](screenshots/dialogue.png)

### Edit Mode
 
![Edit Mode](screenshots/edit-mode.png)

### (2560 x 1440)

### Out of Combat / Open World
 
![Town](screenshots/open-world-2560.png)

### Combat
 
![Combat](screenshots/combat-2560.png)

### Town / Rest Area
 
![Town](screenshots/town-2560.png)

### Edit Mode
 
![Edit Mode](screenshots/edit-mode-2560.png)
 
## Updating
 
When this repository is updated, re-import the latest Edit Mode layout and FlareUI profile strings from the text files in this repository. Importing over an existing profile will overwrite your changes, so export your current profiles first if you want to keep them.
 
## Credits
 
Thanks to the authors of the addons listed above.
 
## License
 
Released under the [MIT License](LICENSE).
 
---
 
*This repository is not affiliated with or endorsed by Blizzard Entertainment.*
