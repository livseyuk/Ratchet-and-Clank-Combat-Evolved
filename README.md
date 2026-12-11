# R&C Halo

Ratchet & Clank: Going Commando inside Halo: Combat Evolved. Play Halo's levels and maps as Ratchet (or as the Master Chief, Clank or Cortana), with Ratchet's moves and weapons, on an Xbox controller or keyboard and mouse.

This is a fan project. It is not made, approved or supported by the owners of Halo or of Ratchet & Clank.

**No game files are included.** Setup builds them on your PC from two games that you already have.

## What you need

- Windows 10 or 11, 64-bit
- **Halo: The Master Chief Collection**, installed, with Halo: Combat Evolved and its English sound
- A disc image of your own copy of **Ratchet & Clank: Going Commando**: the **USA version 2.00** (Greatest Hits, SCUS-97268), as a plain `.iso`. Other versions are not accepted.
- 9.1 GB of free space
- About an hour for the first build

## How to install

1. Open [the latest release](../../releases/latest) and download the file that starts with `RCHalo` and ends with `.zip`. You don't need the other files there: they are source code that some licences require us to offer.
2. Right-click the zip, choose **Properties**, tick **Unblock** if it is there, and press **OK**.
3. Extract it to a short folder such as `C:\Games`.
4. Run **R&C Halo.exe**, choose your disc image, and press **Build**.
5. When it says **Ready**, press **Play**.

Windows may say "Windows protected your PC", because the program is not signed. Choose **More info**, then **Run anyway**.

`README.txt` inside the zip has the full notes, including how to remove the game.

## Good to know

- It has only been tried on two PCs so far.
- To play co-op, everyone should use the same download.
- Please don't pass on your built game folder: it holds material made from your own copies of the two games.

## Credits

- The game program is built from [OpenCE](https://github.com/OpenCommunityEdition/OpenCE), an open-source port of Halo: Combat Evolved.
- Setup uses Invader, Wrench, Reclaimer, Python, numpy and Pillow; the game uses SDL. Their licences are in the download.
- Halo is by Bungie and Microsoft. Ratchet & Clank is by Insomniac Games. Neither made this.
