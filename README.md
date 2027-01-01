<p align="center">
  <img src="assets/banner.png" width="100%" alt="SULFVR: play SULFUR in VR with your own two hands. A gloved hand grips the wakizashi outside the snowy church.">
</p>

<p align="center">
  <a href="../../releases"><img src="assets/button-download.png" height="48" alt="Download the demo"></a>&nbsp;
  <a href="#install"><img src="assets/button-install.png" height="48" alt="How to install"></a>&nbsp;
  <a href="https://buymeacoffee.com/dingusbingus"><img src="assets/button-coffee.png" height="48" alt="Buy me a coffee"></a>
</p>

SULFVR is a free, unofficial VR mod for [SULFUR](https://store.steampowered.com/app/2124120/SULFUR/), made by Dingus. You hold every gun, pull every magazine and swing every blade yourself. This is a playtest demo of a PC VR mod: you need the game on Steam and a headset connected to your PC.

## Reload by hand

<img src="assets/reload.png" width="100%" alt="Reloading the Rokua .308: pull the old magazine out, push the new one in, work the bolt">

Take ammo from your left hip and load the gun the way it really works. Magazines, single shells, clips, revolver cylinders and break-open barrels all have their own moves. Small markers show you what to do next, and you can turn them off once you know your guns.

## 22 guns, built for your hands

<img src="assets/weapons.png" width="100%" alt="The 22 guns in the demo: P38 Dirk, Socom 9, Beck 8, Cavalier, Gravekeeper, Star and Witness, M11A2 Fisk, Terrier URB., Valet, Flock 76, Klein Bauer, Salamander, Chimera Rapid, M3 Termite, Arbiter 2, Blackwater, Mossman, Corpsemaker, 1889 Mario, Type 80 Typhoon, M182 Pierre-Fusil and Rokua .308">

Only these guns appear while you play with the mod. The rest of the game's guns do not work in VR yet, so the mod keeps them out.

## More than a camera in your headset

<table>
  <tr>
    <td width="50%"><img src="assets/photo-rifle.png" alt="Both hands on an M11A2 Fisk outside the church"></td>
    <td width="50%"><img src="assets/photo-pistols.png" alt="Star and Witness, one pistol in each hand"></td>
  </tr>
</table>

<sub>Pictures made from the mod's own models and grips, on scenes from the game.</sub>

- **Holsters on your body.** Guns sit on your shoulder and hip, and your backpack is behind your left shoulder.
- **Blades you swing.** The katana and the wakizashi cut where you cut.
- **Grenades you throw.** You can adjust how much the mod helps your throw.
- **Time to sort your bag.** The game pauses while it is open. You can switch that off in the VR settings.
- **The amulet on your chest.** Bring it to your face to talk to it.
- **Food you eat.** Hold it to your mouth for a moment to eat or drink.
- **Oils and attachments that count.** Reload speed oils change how long a gun takes to be ready, shown by a small pocket watch.
- **Comfort options.** Smooth walking or teleport, smooth or snap turning, a darker edge while moving, and eye height.
- **Easy to read.** Change the VR render resolution and the text size, and show the mod's texts in English or Russian.

## Install

You need SULFUR on Steam, Windows, and a PC VR headset with two controllers.

1. Download **BepInEx_win_x64_5.4.23.6.zip** from the [BepInEx 5 page](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6). BepInEx is the free mod loader that SULFVR runs on. Version 6 does not work.
2. Open the game folder. In Steam, right-click SULFUR, then choose **Manage** and **Browse local files**.
3. Extract the BepInEx zip into that folder. `winhttp.dll` must sit next to `Sulfur.exe`.
4. Download **SULFVR-1.0.2.zip** from the [releases page](../../releases) and extract it into the same folder. The "Source code" files there are not the mod.
5. Connect your headset to your PC and start SULFUR. The first time, a message on your desktop says that SULFVR is set up, and the game closes.
6. Start SULFUR again. You are in VR.

<details>
<summary><b>Play without VR, or remove the mod</b></summary>

- To play without VR for a while, add `--no-vr` to the game's launch options in Steam.
- To remove the mod, close the game and delete `BepInEx/plugins/SULFVR` and `BepInEx/patchers/SULFVR`. Then use **Verify integrity of game files** in Steam, which puts the game's own start settings back.

</details>

## Controls

The same list is in the main menu of the game. Button names are for Quest Touch controllers.

| Move | |
| --- | --- |
| Left stick | Walk, or aim a teleport |
| Right stick | Turn |
| Press left stick | Crouch |
| Press right stick | Jump |
| Left grip + trigger, empty hand | Sprint with the blade |

| Hands and body | |
| --- | --- |
| Grip | Grab |
| Hold trigger, then grip | Grab from afar |
| X | Use, open, talk |
| Hold Y or B, empty hand | Quick slots |
| Right grip at the shoulder or hip | Draw or holster a gun |
| Food held to your mouth | Eat or drink |
| Left grip at the left shoulder | Take out the bag |
| Bag brought back to the left shoulder | Put it away |
| Turn your wrist while placing an item | Turn it in the bag |
| Amulet to your face | Talk to it |
| Menu button | Pause and VR settings |
| Press both sticks | Recenter the view |

| Guns | |
| --- | --- |
| Trigger | Shoot |
| A, or X for a left pistol | Drop the magazine |
| B | Release the slide |
| Left grip at the left hip | Take ammo |

## Good to know

- This is a demo. Expect bugs, and keep a copy of any save you care about.
- It has been tested on one setup so far: Quest 2 with Virtual Desktop. Other headsets may work. Please tell me how it goes on yours.
- Steam achievements are off while the mod is installed, because the demo includes a cheats menu for testing.
- A game update can break the mod until I update it.

## Found a problem?

[Open an issue](../../issues) and say which headset you use, what you did, and what happened. Attach `BepInEx/LogOutput.log` from the game folder if you can. It can contain folder names from your PC, so look through it first.

## Support the mod

SULFVR is free. If you enjoy it and want to help, you can buy me a coffee.

<a href="https://buymeacoffee.com/dingusbingus"><img src="assets/button-coffee.png" height="48" alt="Buy me a coffee"></a>

## Credits

SULFVR by Dingus. SULFUR is made by Perfect Random and belongs to its owners. This is a fan project, not an official product, and it does not include the game. The mod runs on [BepInEx](https://github.com/BepInEx/BepInEx) and uses Unity's XR packages and the Khronos OpenXR loader. See [third-party notices](THIRD-PARTY-NOTICES.md).

## A note on AI

SULFVR was made with the help of AI. Dingus leads the project: the ideas, the design decisions, the direction and all the testing in the headset. AI helped with writing code. The original game, its art and its sounds were made by Perfect Random.
