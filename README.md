Escape from Tarkov Trainer — Internal
<img width="1718" height="864" alt="161339807-3517e251-293b-4b44-8d47-b046cb35727c" src="https://github.com/user-attachments/assets/853d2122-1120-4e2a-95d0-e34ae83fdb77" />
<img width="1430" height="453" alt="222186879-a88a267e-16ba-4532-85ec-8cb385737947" src="https://github.com/user-attachments/assets/24a3cb99-dfc4-43aa-878d-6da4b6275a01" />

⚠️ Disclaimer: This is an internal trainer/cheat for Escape from Tarkov. Use at your own risk. The author is not responsible for bans, account loss, or any consequences of use. For educational/offline purposes only.

📖 About
A modular internal trainer for Escape from Tarkov (EFT) built in C# (98.4%), combining a full GUI with a fast console command layer. Every feature is driven by the game's command system, so settings can be toggled live — no restart, no reload.

⭐ 736 stars · 🍴 167 forks · 📜 MIT License

🧩 One-click automatic installation via the Universal Installer

🌍 English, French, Japanese, Chinese Simplified

✨ Features
🎯 Combat
Feature	Console	Description
Aimbot	aimbot	Distance, smoothness, silent aim (speed factor + shot delay), FOV radius, FOV circle
NoRecoil	norecoil	No recoil
NoSway	nosway	No sway
NoMalfunctions	nomal	No misfires, ejection/feed failures, jammed bolts or overheating
WallShoot	wallshoot	Shoot through walls/helmets/vests/materials with max penetration, minimal deviation
AutomaticGun	autogun	Force all guns (even bolt-action) into automatic mode with custom fire rate
QuickThrow	quickthrow	Quick-throw grenades
👁 Visuals & ESP
Players — Bear/Boss/Cultist/Scav/Usec through walls, configurable colors, charms, boxes, weapon & health info, skeletons, distance

LootItems — list all lootable items, track by name/rarity/wishlist (even inside containers and corpses)

LootableContainers — hidden stashes, buried barrels, ground caches, airdrops, corpses

ExfiltrationPoints — exfils with eligibility, status filter, distance, custom colors

Quests — take/place locations for active quest items only

Grenades — grenade outlines

Hits — hit markers (hit/armor/health, configurable colors)

HUD — compass, chamber/mag ammo, fire mode, coordinates

Radar / Map — 2D radar + full-screen map with radar ESP

Crosshair — custom size, color, thickness, auto-hide when aiming

🛡 Survival
Health — full health, damage prevention (even from falls), max energy & hydration

Stamina — unlimited

Ammunition — unlimited

Durability — max item durability

NoCollision — no physical collisions: immune to bullets, grenades, barbed wire

NoFlash — no persistent flash/eyeburn

Ghost — bots can't see you

NightVision / ThermalVision — night / thermal

NoVisor — hide face shield-visor

🏃 Movement & World
Speed — boost to pass through walls/objects or move faster (⚠️ can kill you)

FreeCamera — free cam with fast mode and teleportation

FovChanger — change FOV

Weather — clear weather

Train — summon train on Reserve/Lighthouse

AirDrop / Mortar — trigger at your location

WorldInteractiveObjects — unlock doors, keycard readers, cars

Interact — change loot/door interaction distance

🧠 Progression & Utility
Skills — all skills to Elite (51), all weapons to mastery 3

Examine — all items examined, instant search

Spawns — spawn [name], spawnbot [name]/*, spawnhi (hideout items), spawnqi (quest items)

Track — track roler red, track roler [1,1,1,0.5], trackr/tracksr for rare/super rare

⚙️ Configuration
All settings are loaded/saved via console or GUI to trainer.ini.

text
ammo on            # unlimited ammo
autogun on         # automatic gun mode
health on          # full health
ghost on           # bots can't see you
track roler red    # track item with color
spawnbot bossKilla # spawn a bot
status             # show status of all features
save               # save settings to trainer.ini
load               # load settings from trainer.ini
Command reference:

Command	Values	Default
ammo	on/off	off
autogun	on/off	off
crosshair	on/off	off
durability	on/off	off
examine	on/off	off
exfil	on/off	on
fovchanger	on/off	off
ghost	on/off	off
grenade	on/off	off
health	on/off	off
hits	on/off	off
hud	on/off	on
interact	on/off	off
loot	on/off	—
night	on/off	off
nocoll	on/off	off
noflash	on/off	off
nomal	on/off	off
norecoil	on/off	off
nosway	on/off	off
novisor	on/off	off
players	on/off	on
quest	on/off	off
radar	on/off	off
stamina	on/off	off
stash	on/off	off
thermal	on/off	off
wallshoot	on/off	on
Plus: list, listr, listsr, loadtl, savetl, tracklist, untrack, template, dump, status, save, load.

🚀 Installation
Download the Universal Installer 4.0 (latest release).

Unpack the archive and run setup.exe — installation is automatic.

Optional: select language, e.g. .\Installer -l zh-cn for Chinese Simplified.

Launch the game and open the menu with Right-Alt (or your custom key in trainer.ini).

🌐 Translations
Ships in English, with French, Japanese, and Chinese Simplified available. Custom languages can be added — see the project's language files.

🛠 Tech Stack
Language	Share
C#	98.4%
ShaderLab	1.4%
Shell	0.2%
📄 License
MIT License — see the repository for details.

