# Brawl3DS

An unofficial port of *Super Smash Bros. Brawl* to the New Nintendo 3DS.

All characters, stages and main game modes are included, along with all of The Subspace Emissary. Masterpieces and Wi-Fi play are not available.

> **Status:** in development. There is no public release yet, and this repository does not contain a download or source code at this time.

## Contents

- [Screenshots](#screenshots)
- [Performance](#performance)
- [Current state](#current-state)
- [Compatibility](#compatibility)
- [Scope and planned features](#scope-and-planned-features)
- [Stability and safety](#stability-and-safety)
- [Release plans](#release-plans)
- [Use of AI](#use-of-ai)
- [Credits](#credits)

## Screenshots

| | |
|:---:|:---:|
| ![Main menu](screenshots/main-menu.png) | ![Four fighters on Final Destination](screenshots/final-destination.png) |
| Main menu | Final Destination |
| ![Pikachu on Delfino Plaza](screenshots/delfino-plaza.png) | ![Ganondorf, Mr. Game & Watch and Marth on Pokémon Stadium 2](screenshots/pokemon-stadium-2.png) |
| Delfino Plaza | Pokémon Stadium 2 |
| ![Mario against Kirby in The Subspace Emissary](screenshots/subspace-emissary.png) | ![Zero Suit Samus on the Bridge of Eldin](screenshots/bridge-of-eldin.png) |
| The Subspace Emissary | Bridge of Eldin |

*Top screen at its native resolution (400 x 240), captured in the Azahar emulator.*

## Performance

On the New Nintendo 3DS, menus, cutscenes and 1v1 battles currently run at 50 to 60 fps. Four-player battles and heavy scenes run at 30 fps.

Match speed measured on a New Nintendo 3DS, where 100 % is the full speed of the original game:

| Match | Frame rate | Game speed |
|:---|:---:|:---:|
| 1v1, Battlefield | 60 fps | 100 % |
| 4 players, Battlefield | 30 fps | 96 % |
| 4 players, Battlefield, heavier fighters | 30 fps | 90 % |
| 4 players, Castle Siege | 30 fps | 83 % |
| 4 players, Mario Circuit | 30 fps | 79 % |
| 4 players, Delfino Plaza | 30 fps | 77 % |

The frame rate can dip to around 20 fps in the most demanding situations:

- Four-player matches with heavier characters, such as Ice Climbers and Olimar
- Four-player matches on heavy stages, such as Castle Siege and Delfino Plaza
- Subspace Emissary sections with many enemies on screen

## Current state

Most known crashes have been fixed. Features that are not compatible with the 3DS, such as Masterpieces, Wi-Fi play, and taking and saving pictures, no longer crash the game, and neither does creating the first save file.

There is still a lot of work to do. Optimization will continue: the port is getting close to the limits of the New Nintendo 3DS, but there should be room to make it more stable.

## Compatibility

| System | Status |
|:---|:---|
| New Nintendo 3DS | Supported, in development |
| Original Nintendo 3DS | Not supported. It may be possible, but it is not promised |

If the original 3DS turns out not to be possible, the project's title will be changed to reflect it.

## Scope and planned features

The goal of this project is to port the original game. Mods, cheats, hacks and Project+ are outside its scope.

There are no extra features at the moment, because optimizing the game itself comes first. Once it is in a good state, these are the only additions being considered:

- Graphics settings
- Stereoscopic 3D
- A bottom screen interface

## Stability and safety

One main concern with recent port releases is the stability and risks on the consoles running them, and this is why I never revealed this project until now. I have been playing the current build for a month now on real hardware, making sure it's safe to run before releasing anything. Most projects feel the urge to announce something before it's ready, and it ends up damaging not only the project itself but the whole homebrew scene. Right now we need to be more careful about what we install on our systems. That's why I made sure everything was stable before releasing or announcing anything.

## Release plans

Eventually, when the game is ready, I'll release it to the public and make the project open source so everyone can make their own versions (Project+?, if it's even possible lol) or further optimize it if they like. This will be my first and final input/release of the project, and after that I will be 100% done. I just want to play my favorite Smash game on my favorite console, and if I can release it safely for the public, then even better.

## Use of AI

AI helped throughout development by helping adapt the game for the handheld, optimize performance, and automate testing and debugging (testing thousands of scenarios in Azahar). Human testing and debugging on a real console are still an essential part of the development process and the main way to measure real advancements.

AI was not used in any art or design (partially because there is virtually none right now). Eventually, when a bottom screen interface is required (or any new visual feature), I would prefer it to be made with real game assets, by an artist, or by a member of the community.

If you don't approve of AI-developed ports, you have every right to never play this and ignore that it even exists. I understand the main concerns regarding this topic and the importance of human-made ports and games. My job now is to make this port as safe as possible for the ones who decide to try it. And eventually, when a human makes this port a reality without the use of AI, I'll be the first one to promote it and recommend it over this project.

## Credits

This port would not have been possible without the following people and their projects. Please visit them and support their work.

| Project | Author |
|:---|:---|
| [Brawl Recompiled](https://github.com/josiahg2502-glitch/BrawlRecompiled) | josiahg2502-glitch |
| [melee-3ds](https://github.com/2gifts/melee-3ds) | 2gifts |
| [smash64-3ds](https://github.com/2gifts/smash64-3ds) | 2gifts |
| [MarioKartWiiDS](https://github.com/ethanseagull/MarioKartWiiDS) | ethanseagull |
| [MarioKartWii-3DS-Redux](https://github.com/Epic0522/MarioKartWii-3DS-Redux) | Epic0522 |
| [Project-Nexus](https://git.8gramlabs.com/8gramlabs/Project-Nexus) | 8gramlabs |

## Disclaimer

Brawl3DS is an unofficial fan project. It is not affiliated with or endorsed by Nintendo. *Super Smash Bros. Brawl* and all related names, characters and images belong to their respective owners.
