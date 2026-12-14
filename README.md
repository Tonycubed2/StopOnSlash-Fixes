# Stop On Slash (tonycubed2 build)

A rebuild of [Stop On Slash](https://www.nexusmods.com/skyrimspecialedition/mods/66155) by **dTry**, from the
open-source code at [doodlum/StopOnSlash](https://github.com/doodlum/StopOnSlash) (GPL-3.0, see `COPYING`).
All credit goes to dTry and doodlum; the history up to commit 295013d is theirs. Not an official release, and no
build is uploaded to Nexus (the mod's Nexus permissions ask for the author's permission first).

Changes, build setup only (no gameplay code changed):
* Built against CommonLibSSE-NG 16.2.0 (SE 1.5.97, AE 1.6.1170, 1.7.99, 1.7.104). Built with 6.7.0, the
  `IsDead()` check on melee hits called vtable slot 0x9A (`TESObjectREFR::CreateAnimNoteReceiver`) instead of
  0x99 (`Actor::IsDead`), checked against SkyrimSE.exe 1.5.97 and 1.6.1170 and the built DLL.
* `include/PCH.h` defines `SKSEAPI` (16.x no longer does).
* Plain CMake setup against a local CommonLibSSE-NG (no submodule), no post-build copy into the game folder.
  Build steps: `BUILD.txt`.

---

Original README:

# Stop on Slash
Hitstop mod for Skyrim featuring compatibility and customization.


https://www.nexusmods.com/skyrimspecialedition/mods/66155

<!-- gpl-notice -->
## License and copyright

Stop On Slash (tonycubed2 build) is a rebuild of Stop On Slash by dTry, from doodlum/StopOnSlash (GPL-3.0); the original code is Copyright (C) dTry and doodlum, changes Copyright (C) 2026 tonycubed2.

Stop On Slash (tonycubed2 build) is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

It is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details: `COPYING` in this repository, or https://www.gnu.org/licenses/gpl-3.0.html.

It is built with CommonLibSSE NG, which is licensed under GPL-3.0-or-later WITH the Modding Exception AND the GPL-3.0 Linking Exception (with Corresponding Source), so the plugin is distributed under GPL-3.0. Its complete source code is this repository: https://github.com/Tonycubed2/StopOnSlash-Fixes
