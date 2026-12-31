# Jobee's PS5 jailbreak, for system software 14.00 to 14.42

This is the page at https://jb.jobees.org. It jailbreaks a PS5 on 14.00, 14.10, 14.20, 14.22, 14.23,
14.40 or 14.42 and puts a tile on the home screen, so every
jailbreak after the first one needs no PC and no page.

**Tested by us:** 14.40, on one PS5 Pro. The other versions use ElNino's and kstuff's own support for them and are not
tested by us yet. Our expired-license patch is 14.40 only.

## First time

1. On the PS5: Settings > Network > Settings > Set Up Internet Connection > your connection > Advanced Settings.
   DNS Settings: Manual. Primary DNS `198.50.250.196`, Secondary DNS empty. (Our DNS: it opens this page from the User's
   Guide and refuses every Sony name, so the console can not update while it is set.)
2. Settings > User's Guide. It opens this page. Press Start.
3. Wait. It can take a few tries: when it says it stopped, restart the PS5 and open the User's Guide again.
4. When it is in, kstuff, ShadowMount+ and an FTP server go in by themselves, and the "Jobee's Jailbreak" tile appears
   on the home screen.

## After that

Restart the PS5, open the tile, wait. No PC, no DNS, no page. You can set the DNS back to automatic, or keep
ours to keep Sony away.

## Do not use rest mode while jailbroken

On 14.xx, waking from rest mode can crash a jailbroken PS5, and the next start can then ask for a storage repair. This is
a known problem with kstuff on these versions and no release of it fixes it fully yet. Close your game and turn the PS5
off instead (also turn off automatic rest mode under Settings > System > Power Saving), and keep a backup of your saves
on a USB drive. If the PS5 is stuck at "Please wait" when it starts, use Safe Mode > Clear Cache and Rebuild Database >
Clear System Software Cache.

## What is in it

Everything here is free software under the GPL-3.0 unless `SOURCES.txt` says otherwise. The exploit is
[ElNino](https://github.com/BreadJS/elnino) with its stability fixes; kstuff is Fenix46's with our patches; the rest is
listed, with every version and change, in `SOURCES.txt`. The sources are in `source/`.

Made by JVK3R. Questions and problems: [Discord](https://discord.gg/w5dtAMBVgZ).
