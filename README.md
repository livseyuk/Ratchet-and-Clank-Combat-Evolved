# Ratchet & Clank: Combat Evolved

**What if the Master Chief's war on the Covenant had a Lombax in it?**

This is Halo: Combat Evolved's campaign (its worlds, its Covenant, its Flood, its vehicles) played as Ratchet, with Clank on his back and Going Commando's moves, weapons and bolts. Same ring, very different attitude.

This is a fan project. It is not made, approved or supported by Microsoft (Halo), Sony Interactive Entertainment (Ratchet & Clank) or the OpenCE project. Halo is a trademark of Microsoft. Ratchet & Clank is a trademark of Sony Interactive Entertainment.

## What you get

- **Ratchet's body and moves**, at Going Commando's own speeds and jump heights, with Clank riding along (thruster pack or heli pack, your choice).
- **A Quick Select wheel** of Going Commando's weapons and Halo's own guns. Weapons earn experience as you use them and grow into their upgraded versions.
- **Bolts, crates and vendors** (with Cortana as the host), armour sets, mods, and 40 Platinum Bolts hidden in the levels.
- **Nanotech health** that grows with experience, Going Commando's way of dying (ragdoll, black screen, back at the continue point) and its controller layout.
- **Four heroes**: Ratchet, the Master Chief, Clank or Cortana, all playing by Ratchet's rules.
- **After the campaign**: Challenge Mode (New Game+, with your arsenal kept and tougher enemies), the Battle Arena, and time trials.
- **Co-op for up to 16 players**, on your own network or over the internet.

On an Xbox controller or keyboard and mouse.

## You bring the games

**No game data is included**: no levels, models, textures, sounds or discs of either game. You own Going Commando and Halo; setup reads them and builds the rest on your PC while you go and make a cup of tea (or several: it takes an hour or more). Please don't post or ask for game files or disc images here. The game program itself does hold some menu text and pictures: see "What the download does hold" below.

## What you need

- Windows 11, 64-bit (Windows 10 has not been tried)
- A 64-bit processor with SSE4.2 (about 2009 or newer) and graphics with OpenGL 4.5
- Microsoft's Visual C++ x64 runtime
- **Halo: The Master Chief Collection**, installed, with Halo: Combat Evolved and its English sound. It has been tried with the Xbox app's copy only; a Steam copy may give a warning.
- A disc image of your own copy of **Ratchet & Clank: Going Commando**: the USA release SCUS-97268, **version 2.00** (the Greatest Hits release), as a plain `.iso`. Setup checks the image's size and checksum and tells you if it is not this one. Other versions are not accepted.
- 9.1 GB of free space where you unzip it, and about 2 GB more under your Windows user folder once the game has started

## How to install

1. Open [the latest release](https://github.com/livseyuk/Ratchet-and-Clank-Combat-Evolved/releases/latest) and download the zip named like `RCHalo-0.39-cbcbd4a3.zip` (about 92 MB; Windows shows about 87 MB). It is the biggest file under Assets. Not "Source code (zip)", and you don't need the other files: they are source code that some licences ask us to offer.
2. Right-click the zip, choose **Properties**, tick **Unblock** if it is there, and press **OK**.
3. Extract it to a short folder such as `C:\Games`.
4. Run **R&C Halo.exe** (inside the download everything still goes by that older name), choose your disc image, and press **Build**.
5. When it says **Ready**, press **Play**.

Windows may say "Windows protected your PC", because the program is not signed. Choose **More info**, then **Run anyway**.

`README.txt` inside the zip has the full notes, including how to remove the game again.

## What the download does hold

The game program is built from OpenCE, an open-source port of Halo made from a decompilation of the game. It carries some interface pictures, menu layouts and menu text that came with that engine. Nobody has cleared those with Halo's owners, so they could ask for this download to be taken down. The logo is drawn after the Ratchet & Clank logo and the Halo wordmark. `README.txt` lists what the download holds, and `licenses\README.txt` lists every part and its licence. The setup tools and `R&C Halo.exe` are free software (GPL, version 3 or later), with their source in the zip.

## Good to know

- It has only been tried on two PCs so far.
- Co-op between two separately built copies has not been tried yet. If you try it, both PCs should show the same version and maps fingerprint on the last screen of setup.
- Internet play is on by default: the game opens a network port when it starts (Windows may ask about the firewall), adds two entries to your user registry, and contacts public servers when you host or join a game. `README.txt` says how to switch it off and how to remove everything.
- Please don't pass on your built game folder: it holds material made from your own copies of the two games.

## Credits

- The game program is built from [OpenCE](https://github.com/OpenCommunityEdition/OpenCE), an open-source port of Halo: Combat Evolved.
- Setup uses Invader, Wrench, Reclaimer, Python, numpy and Pillow; the game uses SDL. Their licences are in the download.
- Halo is by Bungie and Microsoft. Ratchet & Clank is by Insomniac Games. Neither made this.
