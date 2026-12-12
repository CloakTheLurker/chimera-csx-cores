# Chimera CSX cores

The core packages for Chimera CSX, one folder per release:

* `1.0.0Cores` - the newest nightly each official core had published on or
  before 2026-10-27, when Chimera CSX 1.0.0 was cut: 55 packages.
* `1.2.0Cores` - the latest nightly each core had on 2026-11-14, less the one
  Chimera CSX 1.2.0 refuses: 62 packages.
* `1.4.0Cores` - the 1.2.0 set plus Mesen, whose single file is in
  `1.4.0Cores`: 63 packages, the 60 unchanged files read from `1.2.0Cores`.
* `1.4.1Cores` - the 1.4.0 set plus the nine cores added on 2026-11-15 and 16:
  72 packages, the nine new files in `1.4.1Cores` and the rest read from the
  earlier folders.
* `1.5.0Cores` - the 1.5.0 roster's cores, each at the latest nightly
  published before 2026-11-20: 74 packages, the 48 files this set adds or
  refreshes in `1.5.0Cores` and the 26 unchanged read from the earlier
  folders.
* `1.5.3Cores` - the 1.4.1 packages plus the three cores added on 2026-11-21 -
  OpenGMK, XaviXEmu and OpenSurge - and Supermodel's new package, which adds
  Sega Model 2 and Model 1: 77 packages, the four changed files in
  `1.5.3Cores` and the rest read from the earlier folders. It is for release
  1.5.3, whose roster names the three cores and Supermodel's three boards.
* `1.7.1Cores` - the 1.5.3 set with two packages at the newest nightly published
  on 2026-12-06: 77 packages, the two changed files in `1.7.1Cores` and the
  rest read from the earlier folders. It is for release 1.7.1, the first that
  reads ares' new Mega CD BIOS entry.
* `1.8.2Cores` - each of the 82 roster cores at its latest nightly on
  2026-12-12: 82 packages, the 78 files this set adds or refreshes in
  `1.8.2Cores`, ruffle and DSDA-Doom read from `1.2.0Cores`, and Cemu and
  ScummVM in the 1.8.2Cores-oversize release. It is for release 1.8.2, whose
  roster names qemu, uzdoom, odin, mgba and codenameengine.

Every folder here holds the `.chimeraCore` files the cores' own repositories
published, unmodified. Nothing here is rebuilt, renamed or repacked, so a
file's SHA-256 is the digest GitHub recorded for that release asset.

## Using them

Copy the `.chimeraCore` files from the folder for your Chimera CSX version
into its `Cores` folder, beside the executable. **File > Core Manager** shows
where that folder is and lists what it found.

Use `1.0.0Cores` with Chimera CSX 1.0.0 and 1.1.0, `1.2.0Cores` with 1.2.0
and 1.3.x, `1.4.0Cores` with 1.4.0, `1.4.1Cores` with 1.4.1 to 1.4.3,
`1.5.0Cores` with 1.5.0 to 1.5.2, `1.5.3Cores` with 1.5.3 to 1.7.0,
`1.5.3Cores` together with `1.7.1Cores` with 1.7.1, and `1.8.2Cores` with
1.8.2 and later. 1.5.0
is the first release whose roster names fheroes2 and TheXTech, and 1.5.3 the
first whose roster names OpenGMK, XaviXEmu and OpenSurge and Supermodel's
Model 2 and Model 1; 1.4.3 opens the three new packages as it opens any other.
The newer packages name their settings by key and carry the words in
`languages/en.json`; 1.2.0 reads them, and an older build would show the keys
themselves. Mesen's package writes its labels as an array, which 1.4.0 reads and
1.2.0 refuses, so use Mesen with 1.4.0 or newer.

Any number of builds can sit side by side: a project runs the build it pins
when that build is in the folder, and otherwise the one last opened with
**File > Open Core**, failing that the newest.

Every package here is for x86_64, which is what Chimera CSX runs: the 1.0.0 set
was published before a file name named a CPU, and of the 1.2.0 set only the
x86_64 package is kept.

## 1.0.0Cores

55 packages, 795 MiB together. The nightly named is the one published on that
date; the commit inside each package is the version it stamps. Its index is
[cores.json](cores.json).

| Core | Systems | Nightly | Package |
|---|---|---|---|
| [AppleWin](https://github.com/ToolAssisted-run/chimera-core-applewin) | AppleII | 2026-10-11 | <sub>[applewin-449dcc6b06076f13feacc0574f81f24273018a9d.chimeraCore](1.0.0Cores/applewin-449dcc6b06076f13feacc0574f81f24273018a9d.chimeraCore)</sub> |
| [ares](https://github.com/ToolAssisted-run/chimera-core-ares) | N64, N64DD, NES, GEN, SMS, GG, SG, A26, MYV, GB, GBC, WS, WSC, ZXS, GBA, CV, MSX, PS1, A52, NGP, NGPC, NG, SFC, 32X, MSX2, MCD, PCE, SGX, MCD32X, PCECD | 2026-10-22 | <sub>[ares-2ab01b5a8a71487453caa677d2b0137d2feddf94.chimeraCore](1.0.0Cores/ares-2ab01b5a8a71487453caa677d2b0137d2feddf94.chimeraCore)</sub> |
| [Azahar](https://github.com/ToolAssisted-run/chimera-core-azahar) | 3DS | 2026-10-24 | <sub>[azahar-a8ba29aedfc450e1d39466dcd74fdde74c882ef2.chimeraCore](1.0.0Cores/azahar-a8ba29aedfc450e1d39466dcd74fdde74c882ef2.chimeraCore)</sub> |
| [Cadmium](https://github.com/ToolAssisted-run/chimera-core-cadmium) | CHIP8 | 2026-10-13 | <sub>[cadmium-23000d99da8062e8b8ee05e1daaf4fe5889c488b.chimeraCore](1.0.0Cores/cadmium-23000d99da8062e8b8ee05e1daaf4fe5889c488b.chimeraCore)</sub> |
| [Dolphin](https://github.com/ToolAssisted-run/chimera-core-dolphin) | GC, Wii, Triforce | 2026-10-24 | <sub>[dolphin-1cb28ff26db34753b3efa1a35c1770f24cda6d71.chimeraCore](1.0.0Cores/dolphin-1cb28ff26db34753b3efa1a35c1770f24cda6d71.chimeraCore)</sub> |
| [DOSBox-X](https://github.com/ToolAssisted-run/chimera-core-dosbox-x) | DOS | 2026-10-22 | <sub>[dosbox-x-5ceb0851a603f6c9ca3f55727290ea56b4643db8.chimeraCore](1.0.0Cores/dosbox-x-5ceb0851a603f6c9ca3f55727290ea56b4643db8.chimeraCore)</sub> |
| [DSDA-Doom](https://github.com/ToolAssisted-run/chimera-core-dsda) | Doom | 2026-10-11 | <sub>[dsda-9a0fed48469f4322fa8c2ebd90e8ed7407b78687.chimeraCore](1.0.0Cores/dsda-9a0fed48469f4322fa8c2ebd90e8ed7407b78687.chimeraCore)</sub> |
| [DuckStation](https://github.com/ToolAssisted-run/chimera-core-duckstation) | PS1, NAMCOS11, KONAMIGQ | 2026-10-24 | <sub>[duckstation-d6921e542cec3d1f5102a57085f1fb55f28f1f51.chimeraCore](1.0.0Cores/duckstation-d6921e542cec3d1f5102a57085f1fb55f28f1f51.chimeraCore)</sub> |
| [EKA2L1](https://github.com/ToolAssisted-run/chimera-core-eka2l1) | SYMBIAN | 2026-10-20 | <sub>[eka2l1-b6e158f61a4f187941d05c94d3a74cf65b284e05.chimeraCore](1.0.0Cores/eka2l1-b6e158f61a4f187941d05c94d3a74cf65b284e05.chimeraCore)</sub> |
| [FBNeo](https://github.com/ToolAssisted-run/chimera-core-fbneo) | CPS1, CPS2, CPS3, NEOGEO, SYS16, NEOCD | 2026-10-22 | <sub>[fbneo-5d6c350cfd94652ef7f4870003bcbcb7017e6b45.chimeraCore](1.0.0Cores/fbneo-5d6c350cfd94652ef7f4870003bcbcb7017e6b45.chimeraCore)</sub> |
| [Flycast](https://github.com/ToolAssisted-run/chimera-core-flycast) | DC, NAOMI, NAOMI2, AW | 2026-10-24 | <sub>[flycast-9fba0493b230847af431bd195080201b216ad3d4.chimeraCore](1.0.0Cores/flycast-9fba0493b230847af431bd195080201b216ad3d4.chimeraCore)</sub> |
| [FreeJ2ME-Plus](https://github.com/ToolAssisted-run/chimera-core-freej2me) | J2ME | 2026-10-20 | <sub>[freej2me-80db8b0935cfe2a6a6c13657a1e1784d7ba26bdc.chimeraCore](1.0.0Cores/freej2me-80db8b0935cfe2a6a6c13657a1e1784d7ba26bdc.chimeraCore)</sub> |
| [Fuse](https://github.com/ToolAssisted-run/chimera-core-fuse) | ZXS | 2026-10-13 | <sub>[fuse-3e9981e5cbb1a3a6e5a8477d36cfa7ea82f6dcdd.chimeraCore](1.0.0Cores/fuse-3e9981e5cbb1a3a6e5a8477d36cfa7ea82f6dcdd.chimeraCore)</sub> |
| [Gambatte](https://github.com/ToolAssisted-run/chimera-core-gambatte) | GB, GBC, SGB, GBL | 2026-10-22 | <sub>[gambatte-fc6a0787aba96c77b3c345558b4ec993788ef825.chimeraCore](1.0.0Cores/gambatte-fc6a0787aba96c77b3c345558b4ec993788ef825.chimeraCore)</sub> |
| [Godot 4.4](https://github.com/ToolAssisted-run/chimera-core-godot44) | Godot | 2026-10-22 | <sub>[godot44-312de87697ca91f261ba9a795896cf8499cf1238.chimeraCore](1.0.0Cores/godot44-312de87697ca91f261ba9a795896cf8499cf1238.chimeraCore)</sub> |
| [Godot 4.5](https://github.com/ToolAssisted-run/chimera-core-godot45) | Godot | 2026-10-22 | <sub>[godot45-fb299788709b1179db346a74a8a855e60a80b42b.chimeraCore](1.0.0Cores/godot45-fb299788709b1179db346a74a8a855e60a80b42b.chimeraCore)</sub> |
| [Godot 4.6](https://github.com/ToolAssisted-run/chimera-core-godot46) | Godot | 2026-10-22 | <sub>[godot46-1cf008dc8fb9f83f8200a56b22ab7a2e30e33357.chimeraCore](1.0.0Cores/godot46-1cf008dc8fb9f83f8200a56b22ab7a2e30e33357.chimeraCore)</sub> |
| [Godot 4.7](https://github.com/ToolAssisted-run/chimera-core-godot47) | Godot | 2026-10-22 | <sub>[godot-8f2fa218b43498a2d580f122cf1e6e491dfc43e4.chimeraCore](1.0.0Cores/godot-8f2fa218b43498a2d580f122cf1e6e491dfc43e4.chimeraCore)</sub> |
| [Genesis Plus GX](https://github.com/ToolAssisted-run/chimera-core-gpgx) | GEN, SMS, GG, SG, PICO | 2026-10-22 | <sub>[gpgx-e1b55209d8abe7044379215957db03e52b2b42b4.chimeraCore](1.0.0Cores/gpgx-e1b55209d8abe7044379215957db03e52b2b42b4.chimeraCore)</sub> |
| [Ikemen GO](https://github.com/ToolAssisted-run/chimera-core-ikemen) | IkemenGO | 2026-10-22 | <sub>[ikemen-44f0e26f6cbf0b30ce238df8aca9d554938f5164.chimeraCore](1.0.0Cores/ikemen-44f0e26f6cbf0b30ce238df8aca9d554938f5164.chimeraCore)</sub> |
| [MAME](https://github.com/ToolAssisted-run/chimera-core-mame) | ARCADE | 2026-10-22 | <sub>[mame-8f0ccbced89029602bb96a18b5b63a816eeaffe7.chimeraCore](1.0.0Cores/mame-8f0ccbced89029602bb96a18b5b63a816eeaffe7.chimeraCore)</sub> |
| [MAME Home Systems](https://github.com/ToolAssisted-run/chimera-core-mamehome) | A78, INTV, VEC, O2, ChannelF, AmstradCPC, TI83, BBC | 2026-10-24 | <sub>[mamehome-a5597b480a16b1107d680d50efbd3c8f4e44bfcc.chimeraCore](1.0.0Cores/mamehome-a5597b480a16b1107d680d50efbd3c8f4e44bfcc.chimeraCore)</sub> |
| [Mednafen](https://github.com/ToolAssisted-run/chimera-core-mednafen) | SAT, VB, PCFX, LYNX, STV | 2026-10-22 | <sub>[mednafen-0a9526d2bf76515c49c074ceea821e7ea7301e89.chimeraCore](1.0.0Cores/mednafen-0a9526d2bf76515c49c074ceea821e7ea7301e89.chimeraCore)</sub> |
| [melonDS](https://github.com/ToolAssisted-run/chimera-core-melonds) | NDS, DSI | 2026-10-22 | <sub>[melonds-bdbf89cf4883c6d588523dd72cbbf640935413e4.chimeraCore](1.0.0Cores/melonds-bdbf89cf4883c6d588523dd72cbbf640935413e4.chimeraCore)</sub> |
| [Open4DBoxing](https://github.com/ToolAssisted-run/chimera-core-open4dboxing) | 4DSportsBoxing | 2026-10-25 | <sub>[open4dboxing-d0e69f6ee7d3ffe8939278922791c95165575b9b.chimeraCore](1.0.0Cores/open4dboxing-d0e69f6ee7d3ffe8939278922791c95165575b9b.chimeraCore)</sub> |
| [OpenBOR](https://github.com/ToolAssisted-run/chimera-core-openbor) | OpenBOR | 2026-10-22 | <sub>[openbor-45b2d535018494a2cdf7ec5e83b46a62ffc9550d.chimeraCore](1.0.0Cores/openbor-45b2d535018494a2cdf7ec5e83b46a62ffc9550d.chimeraCore)</sub> |
| [OpenSamurai](https://github.com/ToolAssisted-run/chimera-core-opensamurai) | SwordOfTheSamurai | 2026-10-22 | <sub>[opensamurai-4fc5442686e10e3fa63c00a8702bfaca32b74488.chimeraCore](1.0.0Cores/opensamurai-4fc5442686e10e3fa63c00a8702bfaca32b74488.chimeraCore)</sub> |
| [Opera](https://github.com/ToolAssisted-run/chimera-core-opera) | 3DO | 2026-10-22 | <sub>[opera-2dbe1a01756653e2280f124d1b20efdbe2184266.chimeraCore](1.0.0Cores/opera-2dbe1a01756653e2280f124d1b20efdbe2184266.chimeraCore)</sub> |
| [PCem](https://github.com/ToolAssisted-run/chimera-core-pcem) | PC | 2026-10-15 | <sub>[pcem-d888c407871a9cfb045953e8ed9f9ba33e8ed157.chimeraCore](1.0.0Cores/pcem-d888c407871a9cfb045953e8ed9f9ba33e8ed157.chimeraCore)</sub> |
| [PCSX2](https://github.com/ToolAssisted-run/chimera-core-pcsx2) | PS2, NAMCO246, NAMCO256, NAMCOSUPER256 | 2026-10-25 | <sub>[pcsx2-45e1ad01b0d6491cf299763f20b3d17ffff52731.chimeraCore](1.0.0Cores/pcsx2-45e1ad01b0d6491cf299763f20b3d17ffff52731.chimeraCore)</sub> |
| [PPSSPP](https://github.com/ToolAssisted-run/chimera-core-ppsspp) | PSP | 2026-10-22 | <sub>[ppsspp-386f14ca4ecfb33319c748e4d1530b574e9d925c.chimeraCore](1.0.0Cores/ppsspp-386f14ca4ecfb33319c748e4d1530b574e9d925c.chimeraCore)</sub> |
| [PUAE](https://github.com/ToolAssisted-run/chimera-core-puae) | AMIGA, CD32, CDTV | 2026-10-15 | <sub>[puae-89120b1e8c9c8c510d27242630031c9b37e61167.chimeraCore](1.0.0Cores/puae-89120b1e8c9c8c510d27242630031c9b37e61167.chimeraCore)</sub> |
| [quickerNES](https://github.com/ToolAssisted-run/chimera-core-quickernes) | NES | 2026-10-22 | <sub>[quickernes-abfaccdd3c9ff70213791f6417a54fea6af43f3f.chimeraCore](1.0.0Cores/quickernes-abfaccdd3c9ff70213791f6417a54fea6af43f3f.chimeraCore)</sub> |
| [QuickerNesHawk](https://github.com/ToolAssisted-run/chimera-core-neshawk) | NES | 2026-10-22 | <sub>[quickerneshawk-a6d99c646015b28305070f6afe0b20c0bd8f7b8d.chimeraCore](1.0.0Cores/quickerneshawk-a6d99c646015b28305070f6afe0b20c0bd8f7b8d.chimeraCore)</sub> |
| [rawgl](https://github.com/ToolAssisted-run/chimera-core-rawgl) | AnotherWorld | 2026-10-22 | <sub>[rawgl-a005bac32c3674041ba82c7517275e085f66d5ef.chimeraCore](1.0.0Cores/rawgl-a005bac32c3674041ba82c7517275e085f66d5ef.chimeraCore)</sub> |
| [RPCS3](https://github.com/ToolAssisted-run/chimera-core-rpcs3) | PS3 | 2026-10-25 | <sub>[rpcs3-a6fca7eedc700e51074d52e43ff26d7ea2ef5bf4.chimeraCore](1.0.0Cores/rpcs3-a6fca7eedc700e51074d52e43ff26d7ea2ef5bf4.chimeraCore)</sub> |
| [RSDKv3](https://github.com/ToolAssisted-run/chimera-core-rsdkv3) | SonicCD | 2026-10-22 | <sub>[rsdkv3-2d1ba8ca6ea776d8e004624b6790519864dd536d.chimeraCore](1.0.0Cores/rsdkv3-2d1ba8ca6ea776d8e004624b6790519864dd536d.chimeraCore)</sub> |
| [RSDKv4](https://github.com/ToolAssisted-run/chimera-core-rsdkv4) | Sonic1, Sonic2 | 2026-10-22 | <sub>[rsdkv4-f46f84d0d8f935fa53d8299e69a8d2a2cebc82d9.chimeraCore](1.0.0Cores/rsdkv4-f46f84d0d8f935fa53d8299e69a8d2a2cebc82d9.chimeraCore)</sub> |
| [RSDKv5](https://github.com/ToolAssisted-run/chimera-core-rsdkv5) | SonicMania | 2026-10-22 | <sub>[rsdkv5-3848e7c7bd0bcc3824381bc21598789fb5c71ed5.chimeraCore](1.0.0Cores/rsdkv5-3848e7c7bd0bcc3824381bc21598789fb5c71ed5.chimeraCore)</sub> |
| [Ruffle](https://github.com/ToolAssisted-run/chimera-core-ruffle) | Flash | 2026-10-24 | <sub>[ruffle-aa50bf87f24da42176c00e6a1deadc3c1ab925b3.chimeraCore](1.0.0Cores/ruffle-aa50bf87f24da42176c00e6a1deadc3c1ab925b3.chimeraCore)</sub> |
| [SDLPoP](https://github.com/ToolAssisted-run/chimera-core-sdlpop) | PrinceOfPersia | 2026-10-22 | <sub>[sdlpop-c9e1e62f16a9040ec02ef03246dc51be7df0efa9.chimeraCore](1.0.0Cores/sdlpop-c9e1e62f16a9040ec02ef03246dc51be7df0efa9.chimeraCore)</sub> |
| [SDLPoP2](https://github.com/ToolAssisted-run/chimera-core-sdlpop2) | PrinceOfPersia2 | 2026-10-22 | <sub>[sdlpop2-fbd1a5c94c9eb636eb98a4a80f4ad7fa2e5e6c24.chimeraCore](1.0.0Cores/sdlpop2-fbd1a5c94c9eb636eb98a4a80f4ad7fa2e5e6c24.chimeraCore)</sub> |
| [Snes9x](https://github.com/ToolAssisted-run/chimera-core-snes9x) | SNES | 2026-10-22 | <sub>[snes9x-79e0f35a9214c0009cfdf9241f96730c53322d81.chimeraCore](1.0.0Cores/snes9x-79e0f35a9214c0009cfdf9241f96730c53322d81.chimeraCore)</sub> |
| [Stella](https://github.com/ToolAssisted-run/chimera-core-stella) | A26 | 2026-10-22 | <sub>[stella-3c47bccbf9f481d1b1d34de22bc3c5ab267fc2d0.chimeraCore](1.0.0Cores/stella-3c47bccbf9f481d1b1d34de22bc3c5ab267fc2d0.chimeraCore)</sub> |
| [SyndicatFX](https://github.com/ToolAssisted-run/chimera-core-syndicatfx) | Syndicate | 2026-10-11 | <sub>[syndicatfx-d77a1dc595840596671f49d15cdfd1b7892eb0ba.chimeraCore](1.0.0Cores/syndicatfx-d77a1dc595840596671f49d15cdfd1b7892eb0ba.chimeraCore)</sub> |
| [TIC-80](https://github.com/ToolAssisted-run/chimera-core-tic80) | TIC80 | 2026-10-22 | <sub>[tic80-8a650b63bb63a9dd44f025171cc71ee0cd765f28.chimeraCore](1.0.0Cores/tic80-8a650b63bb63a9dd44f025171cc71ee0cd765f28.chimeraCore)</sub> |
| [touchHLE](https://github.com/ToolAssisted-run/chimera-core-touchhle) | iOS | 2026-10-11 | <sub>[touchhle-52b4984695c8e6367fc4c47d46ac5df67848daf5.chimeraCore](1.0.0Cores/touchhle-52b4984695c8e6367fc4c47d46ac5df67848daf5.chimeraCore)</sub> |
| [Uzem](https://github.com/ToolAssisted-run/chimera-core-uzem) | UZE | 2026-10-22 | <sub>[uzem-94f0c84999e4b6344f9a925fbae80771bfd2ecfb.chimeraCore](1.0.0Cores/uzem-94f0c84999e4b6344f9a925fbae80771bfd2ecfb.chimeraCore)</sub> |
| [VICE](https://github.com/ToolAssisted-run/chimera-core-vice) | C64 | 2026-10-22 | <sub>[vice-b2865403b2469a7ead969286a9dd1cb74c4581ad.chimeraCore](1.0.0Cores/vice-b2865403b2469a7ead969286a9dd1cb74c4581ad.chimeraCore)</sub> |
| [Virtual Jaguar](https://github.com/ToolAssisted-run/chimera-core-virtualjaguar) | JAG, JAGCD | 2026-10-22 | <sub>[virtualjaguar-a8e4e48bacb28a3cc5b181354e2be777672d7e72.chimeraCore](1.0.0Cores/virtualjaguar-a8e4e48bacb28a3cc5b181354e2be777672d7e72.chimeraCore)</sub> |
| [Vita3K](https://github.com/ToolAssisted-run/chimera-core-vita3k) | PSV | 2026-10-24 | <sub>[vita3k-8e3051686a29452d25626528e9050117970a6b73.chimeraCore](1.0.0Cores/vita3k-8e3051686a29452d25626528e9050117970a6b73.chimeraCore)</sub> |
| [MAME X68000](https://github.com/ToolAssisted-run/chimera-core-x68k) | X68000 | 2026-10-24 | <sub>[x68k-d2b1f731f7c666d5019c86839da374551fe9d119.chimeraCore](1.0.0Cores/x68k-d2b1f731f7c666d5019c86839da374551fe9d119.chimeraCore)</sub> |
| [xemu](https://github.com/ToolAssisted-run/chimera-core-xemu) | XBOX | 2026-10-24 | <sub>[xemu-77cb1dde1121a03fe5ebf17f0dae8c18ae208e34.chimeraCore](1.0.0Cores/xemu-77cb1dde1121a03fe5ebf17f0dae8c18ae208e34.chimeraCore)</sub> |
| [Xenia](https://github.com/ToolAssisted-run/chimera-core-xenia) | X360 | 2026-10-22 | <sub>[xenia-eb4282e3e4d700443bfaa284c1a7954eb265bc3b.chimeraCore](1.0.0Cores/xenia-eb4282e3e4d700443bfaa284c1a7954eb265bc3b.chimeraCore)</sub> |
| [Zeebx](https://github.com/ToolAssisted-run/chimera-core-zeebx) | ZEEBO | 2026-10-22 | <sub>[zeebx-eaace3e2b60f9220a432a85a07aa1635f3d3cba8.chimeraCore](1.0.0Cores/zeebx-eaace3e2b60f9220a432a85a07aa1635f3d3cba8.chimeraCore)</sub> |

## 1.2.0Cores

62 packages, 1075 MiB together. Every core's latest nightly on 2026-11-14 except
Mesen: Chimera CSX 1.2.0 refuses its package because it declares
`settings[].optionLabels` as an array, where the frontend reads a map from
value to label. The core itself runs in Chimera's Qt window, without those
labels. The file is named in [cores-1.2.0.json](cores-1.2.0.json) so it can be
added when a frontend reads it.

60 packages are in the folder. The other 2 - Cemu and ScummVM - are
each above GitHub's 100 MB limit for a repository file, so they are attached to
[the 1.2.0Cores-oversize release](https://github.com/CloakTheLurker/chimera-csx-cores/releases/tag/1.2.0Cores-oversize);
the links in the table below download them, and they belong in `Cores` beside
the rest.

bsnes v115 is here although Chimera's roster does not list it: upstream added
the core after the cut, and Chimera CSX opens it like any other package.

| Core | Systems | Nightly | Package |
|---|---|---|---|
| [86Box](https://github.com/ToolAssisted-run/chimera-core-86box) | PC | 2026-11-08 | <sub>[86box-0266464125b3315c4168d13f30c2f20981a8dc4b-x86_64.chimeraCore](1.2.0Cores/86box-0266464125b3315c4168d13f30c2f20981a8dc4b-x86_64.chimeraCore)</sub> |
| [AppleWin](https://github.com/ToolAssisted-run/chimera-core-applewin) | AppleII | 2026-11-07 | <sub>[applewin-89c936a996eca7422aaf73c8d994db8414e74d43-x86_64.chimeraCore](1.2.0Cores/applewin-89c936a996eca7422aaf73c8d994db8414e74d43-x86_64.chimeraCore)</sub> |
| [ares](https://github.com/ToolAssisted-run/chimera-core-ares) | N64, N64DD, NES, GEN, SMS, GG, SG, A26, MYV, GB, GBC, WS, WSC, ZXS, GBA, CV, MSX, PS1, A52, NGP, NGPC, NG, SFC, 32X, MSX2, MCD, PCE, SGX, MCD32X, PCECD | 2026-11-13 | <sub>[ares-544a670db182394cd8a22ab574c90c4d6ff1559a-x86_64.chimeraCore](1.2.0Cores/ares-544a670db182394cd8a22ab574c90c4d6ff1559a-x86_64.chimeraCore)</sub> |
| [Azahar](https://github.com/ToolAssisted-run/chimera-core-azahar) | 3DS | 2026-11-13 | <sub>[azahar-a3ac8efb14ce9f16402ab1538c31c055225c15bd-x86_64.chimeraCore](1.2.0Cores/azahar-a3ac8efb14ce9f16402ab1538c31c055225c15bd-x86_64.chimeraCore)</sub> |
| [bsnes v115](https://github.com/ToolAssisted-run/chimera-core-bsnes115) | SNES | 2026-11-12 | <sub>[bsnes115-f24ce1cf73cb7b039d898cb67a2503b5c6d5ba60-x86_64.chimeraCore](1.2.0Cores/bsnes115-f24ce1cf73cb7b039d898cb67a2503b5c6d5ba60-x86_64.chimeraCore)</sub> |
| [Cadmium](https://github.com/ToolAssisted-run/chimera-core-cadmium) | CHIP8 | 2026-11-07 | <sub>[cadmium-0f7c85dfdffc01648a2275d8ddd8aa60837170a0-x86_64.chimeraCore](1.2.0Cores/cadmium-0f7c85dfdffc01648a2275d8ddd8aa60837170a0-x86_64.chimeraCore)</sub> |
| [Cemu](https://github.com/ToolAssisted-run/chimera-core-cemu) | WIIU | 2026-11-13 | <sub>[cemu-8213f49f20835f4c343be1f5f51e5f66ce609e31-x86_64.chimeraCore](https://github.com/CloakTheLurker/chimera-csx-cores/releases/download/1.2.0Cores-oversize/cemu-8213f49f20835f4c343be1f5f51e5f66ce609e31-x86_64.chimeraCore)</sub> |
| [Dolphin](https://github.com/ToolAssisted-run/chimera-core-dolphin) | GC, Wii, Triforce | 2026-11-13 | <sub>[dolphin-05934d488a17b9c1e6a6e2b1235cbc6e959dbf67-x86_64.chimeraCore](1.2.0Cores/dolphin-05934d488a17b9c1e6a6e2b1235cbc6e959dbf67-x86_64.chimeraCore)</sub> |
| [DOSBox-X](https://github.com/ToolAssisted-run/chimera-core-dosbox-x) | DOS | 2026-11-09 | <sub>[dosbox-x-8e99b5bf369a366fa6e4bac0f6b24ae8b2598826-x86_64.chimeraCore](1.2.0Cores/dosbox-x-8e99b5bf369a366fa6e4bac0f6b24ae8b2598826-x86_64.chimeraCore)</sub> |
| [DSDA-Doom](https://github.com/ToolAssisted-run/chimera-core-dsda) | Doom | 2026-11-07 | <sub>[dsda-d2360d2e6dee1f6234b1cbff121624a032026de2-x86_64.chimeraCore](1.2.0Cores/dsda-d2360d2e6dee1f6234b1cbff121624a032026de2-x86_64.chimeraCore)</sub> |
| [DuckStation](https://github.com/ToolAssisted-run/chimera-core-duckstation) | PS1, NAMCOS11, KONAMIGQ | 2026-11-13 | <sub>[duckstation-22652846fc013d3de8d79cb8b3eb5ff1eb744d46-x86_64.chimeraCore](1.2.0Cores/duckstation-22652846fc013d3de8d79cb8b3eb5ff1eb744d46-x86_64.chimeraCore)</sub> |
| [EKA2L1](https://github.com/ToolAssisted-run/chimera-core-eka2l1) | SYMBIAN | 2026-11-13 | <sub>[eka2l1-c7554c94517b1decf407af9709a3b903bdd9a3fc-x86_64.chimeraCore](1.2.0Cores/eka2l1-c7554c94517b1decf407af9709a3b903bdd9a3fc-x86_64.chimeraCore)</sub> |
| [FBNeo](https://github.com/ToolAssisted-run/chimera-core-fbneo) | CPS1, CPS2, CPS3, NEOGEO, SYS16, NEOCD | 2026-11-08 | <sub>[fbneo-e54f1691bac57c016883e06d6d39e81777fb58af-x86_64.chimeraCore](1.2.0Cores/fbneo-e54f1691bac57c016883e06d6d39e81777fb58af-x86_64.chimeraCore)</sub> |
| [Flycast](https://github.com/ToolAssisted-run/chimera-core-flycast) | DC, NAOMI, NAOMI2, AW | 2026-11-13 | <sub>[flycast-a4c8c31759f45b18cf1866d0c394096330d5d9c9-x86_64.chimeraCore](1.2.0Cores/flycast-a4c8c31759f45b18cf1866d0c394096330d5d9c9-x86_64.chimeraCore)</sub> |
| [FreeJ2ME-Plus](https://github.com/ToolAssisted-run/chimera-core-freej2me) | J2ME | 2026-11-07 | <sub>[freej2me-3f5a1d36d2ea3d4c58ece231fd3d59461d002d2a-x86_64.chimeraCore](1.2.0Cores/freej2me-3f5a1d36d2ea3d4c58ece231fd3d59461d002d2a-x86_64.chimeraCore)</sub> |
| [Fuse](https://github.com/ToolAssisted-run/chimera-core-fuse) | ZXS | 2026-11-07 | <sub>[fuse-94a7374ff38133662d0a90842c7cd6e1fba5a827-x86_64.chimeraCore](1.2.0Cores/fuse-94a7374ff38133662d0a90842c7cd6e1fba5a827-x86_64.chimeraCore)</sub> |
| [Gambatte](https://github.com/ToolAssisted-run/chimera-core-gambatte) | GB, GBC, SGB, GBL | 2026-11-07 | <sub>[gambatte-19ab19745b2a9b19cca65c9efafcc3dec4052a8b-x86_64.chimeraCore](1.2.0Cores/gambatte-19ab19745b2a9b19cca65c9efafcc3dec4052a8b-x86_64.chimeraCore)</sub> |
| [Godot 4.4](https://github.com/ToolAssisted-run/chimera-core-godot44) | Godot | 2026-11-13 | <sub>[godot44-b523903be4bcb694bbd27561137ea2bdec1a745a-x86_64.chimeraCore](1.2.0Cores/godot44-b523903be4bcb694bbd27561137ea2bdec1a745a-x86_64.chimeraCore)</sub> |
| [Godot 4.5](https://github.com/ToolAssisted-run/chimera-core-godot45) | Godot | 2026-11-13 | <sub>[godot45-95c179a9bfb9432ba5a14f10305b4293ab9c3f46-x86_64.chimeraCore](1.2.0Cores/godot45-95c179a9bfb9432ba5a14f10305b4293ab9c3f46-x86_64.chimeraCore)</sub> |
| [Godot 4.6](https://github.com/ToolAssisted-run/chimera-core-godot46) | Godot | 2026-11-13 | <sub>[godot46-1e101bf2b9b0c193135857845457d679a6938039-x86_64.chimeraCore](1.2.0Cores/godot46-1e101bf2b9b0c193135857845457d679a6938039-x86_64.chimeraCore)</sub> |
| [Godot 4.7](https://github.com/ToolAssisted-run/chimera-core-godot47) | Godot | 2026-11-13 | <sub>[godot47-526677833d8e7290cc8e94ed59fe1b1114e9e5ab-x86_64.chimeraCore](1.2.0Cores/godot47-526677833d8e7290cc8e94ed59fe1b1114e9e5ab-x86_64.chimeraCore)</sub> |
| [Genesis Plus GX](https://github.com/ToolAssisted-run/chimera-core-gpgx) | GEN, SMS, GG, SG, PICO | 2026-11-07 | <sub>[gpgx-5f1e922a78ee7af3461ce42e8d89ac59a81da71d-x86_64.chimeraCore](1.2.0Cores/gpgx-5f1e922a78ee7af3461ce42e8d89ac59a81da71d-x86_64.chimeraCore)</sub> |
| [Ikemen GO](https://github.com/ToolAssisted-run/chimera-core-ikemen) | IkemenGO | 2026-11-13 | <sub>[ikemen-de65622f7288b975ff22500c3679d77f985730bb-x86_64.chimeraCore](1.2.0Cores/ikemen-de65622f7288b975ff22500c3679d77f985730bb-x86_64.chimeraCore)</sub> |
| [MAME](https://github.com/ToolAssisted-run/chimera-core-mame) | ARCADE | 2026-11-13 | <sub>[mame-b2d440a3cd4d7f718b8a28f6bc96cb3b55d99f03-x86_64.chimeraCore](1.2.0Cores/mame-b2d440a3cd4d7f718b8a28f6bc96cb3b55d99f03-x86_64.chimeraCore)</sub> |
| [MAME Home Systems](https://github.com/ToolAssisted-run/chimera-core-mamehome) | A78, INTV, VEC, O2, ChannelF, AmstradCPC, TI83, BBC | 2026-11-13 | <sub>[mamehome-7f90fb5a3f1bf44526131be0c1c5c37c3bbce20b-x86_64.chimeraCore](1.2.0Cores/mamehome-7f90fb5a3f1bf44526131be0c1c5c37c3bbce20b-x86_64.chimeraCore)</sub> |
| [Mednafen](https://github.com/ToolAssisted-run/chimera-core-mednafen) | SAT, VB, PCFX, LYNX, STV | 2026-11-08 | <sub>[mednafen-6657fcaf012e679d59a6e8d29fdf680787535b9f-x86_64.chimeraCore](1.2.0Cores/mednafen-6657fcaf012e679d59a6e8d29fdf680787535b9f-x86_64.chimeraCore)</sub> |
| [melonDS](https://github.com/ToolAssisted-run/chimera-core-melonds) | NDS, DSI | 2026-11-13 | <sub>[melonds-8764e4cc8bec1115b069bd8c94b042c14ddb6b47-x86_64.chimeraCore](1.2.0Cores/melonds-8764e4cc8bec1115b069bd8c94b042c14ddb6b47-x86_64.chimeraCore)</sub> |
| [Open4DBoxing](https://github.com/ToolAssisted-run/chimera-core-open4dboxing) | 4DSportsBoxing | 2026-11-06 | <sub>[open4dboxing-2558ee5fb4fa51d3cb708a509c52a7078bcc3576-x86_64.chimeraCore](1.2.0Cores/open4dboxing-2558ee5fb4fa51d3cb708a509c52a7078bcc3576-x86_64.chimeraCore)</sub> |
| [OpenBOR](https://github.com/ToolAssisted-run/chimera-core-openbor) | OpenBOR | 2026-11-07 | <sub>[openbor-b3682d815d95509eb7e227c5380c2c2a9119f7c5-x86_64.chimeraCore](1.2.0Cores/openbor-b3682d815d95509eb7e227c5380c2c2a9119f7c5-x86_64.chimeraCore)</sub> |
| [OpenSamurai](https://github.com/ToolAssisted-run/chimera-core-opensamurai) | SwordOfTheSamurai | 2026-11-13 | <sub>[opensamurai-16b1c9a9762d4767da093fce9978d1efd418b793-x86_64.chimeraCore](1.2.0Cores/opensamurai-16b1c9a9762d4767da093fce9978d1efd418b793-x86_64.chimeraCore)</sub> |
| [Opera](https://github.com/ToolAssisted-run/chimera-core-opera) | 3DO | 2026-11-07 | <sub>[opera-0e5c58ba19177d5da3b9a802a454e38cf824a3ae-x86_64.chimeraCore](1.2.0Cores/opera-0e5c58ba19177d5da3b9a802a454e38cf824a3ae-x86_64.chimeraCore)</sub> |
| [PCem](https://github.com/ToolAssisted-run/chimera-core-pcem) | PC | 2026-11-13 | <sub>[pcem-4ba9a26298e768875001977a133244b2176bb200-x86_64.chimeraCore](1.2.0Cores/pcem-4ba9a26298e768875001977a133244b2176bb200-x86_64.chimeraCore)</sub> |
| [PCSX2](https://github.com/ToolAssisted-run/chimera-core-pcsx2) | PS2, NAMCO246, NAMCO256, NAMCOSUPER256 | 2026-11-13 | <sub>[pcsx2-4e8141adebc56fd787374419ed31d64b26b6a693-x86_64.chimeraCore](1.2.0Cores/pcsx2-4e8141adebc56fd787374419ed31d64b26b6a693-x86_64.chimeraCore)</sub> |
| [PPSSPP](https://github.com/ToolAssisted-run/chimera-core-ppsspp) | PSP | 2026-11-13 | <sub>[ppsspp-f23eb8bbe2629d43a1c036f67c2e0f88bca73a19-x86_64.chimeraCore](1.2.0Cores/ppsspp-f23eb8bbe2629d43a1c036f67c2e0f88bca73a19-x86_64.chimeraCore)</sub> |
| [PUAE](https://github.com/ToolAssisted-run/chimera-core-puae) | AMIGA, CD32, CDTV | 2026-11-07 | <sub>[puae-9702a190b538d4adabd5b4dee8c80f854136e3e9-x86_64.chimeraCore](1.2.0Cores/puae-9702a190b538d4adabd5b4dee8c80f854136e3e9-x86_64.chimeraCore)</sub> |
| [quickerNES](https://github.com/ToolAssisted-run/chimera-core-quickernes) | NES | 2026-11-08 | <sub>[quickernes-34b7f0475b659f2137a3b17a716d5e9a1cea747f-x86_64.chimeraCore](1.2.0Cores/quickernes-34b7f0475b659f2137a3b17a716d5e9a1cea747f-x86_64.chimeraCore)</sub> |
| [QuickerNesHawk](https://github.com/ToolAssisted-run/chimera-core-neshawk) | NES | 2026-11-07 | <sub>[quickerneshawk-096d94fa7f52ea33dcd0a581883d0afbee0184cd-x86_64.chimeraCore](1.2.0Cores/quickerneshawk-096d94fa7f52ea33dcd0a581883d0afbee0184cd-x86_64.chimeraCore)</sub> |
| [rawgl](https://github.com/ToolAssisted-run/chimera-core-rawgl) | AnotherWorld | 2026-11-13 | <sub>[rawgl-24bc5d7cc2a6a20e4c77ad10bdee3f351c5e5dd6-x86_64.chimeraCore](1.2.0Cores/rawgl-24bc5d7cc2a6a20e4c77ad10bdee3f351c5e5dd6-x86_64.chimeraCore)</sub> |
| [RPCS3](https://github.com/ToolAssisted-run/chimera-core-rpcs3) | PS3 | 2026-11-13 | <sub>[rpcs3-8a65e4e858ff90acc5e809cee8a902adaaaeef3a-x86_64.chimeraCore](1.2.0Cores/rpcs3-8a65e4e858ff90acc5e809cee8a902adaaaeef3a-x86_64.chimeraCore)</sub> |
| [RSDKv3](https://github.com/ToolAssisted-run/chimera-core-rsdkv3) | SonicCD | 2026-11-07 | <sub>[rsdkv3-bb5d3f83a1d497e91cc4c823314c8b40bc0f110f-x86_64.chimeraCore](1.2.0Cores/rsdkv3-bb5d3f83a1d497e91cc4c823314c8b40bc0f110f-x86_64.chimeraCore)</sub> |
| [RSDKv4](https://github.com/ToolAssisted-run/chimera-core-rsdkv4) | Sonic1, Sonic2 | 2026-11-13 | <sub>[rsdkv4-cf33c9548ecf10aac609c7e54139ca0a8ddabfcb-x86_64.chimeraCore](1.2.0Cores/rsdkv4-cf33c9548ecf10aac609c7e54139ca0a8ddabfcb-x86_64.chimeraCore)</sub> |
| [RSDKv5](https://github.com/ToolAssisted-run/chimera-core-rsdkv5) | SonicMania | 2026-11-07 | <sub>[rsdkv5-aae935ba493c4dc109065f51b4d11cee5711ec25-x86_64.chimeraCore](1.2.0Cores/rsdkv5-aae935ba493c4dc109065f51b4d11cee5711ec25-x86_64.chimeraCore)</sub> |
| [RSDKv5U](https://github.com/ToolAssisted-run/chimera-core-rsdkv5u) | SonicOrigins | 2026-11-07 | <sub>[rsdkv5u-952541654b54af00da92e7ec4f18f2a4cd3897b2-x86_64.chimeraCore](1.2.0Cores/rsdkv5u-952541654b54af00da92e7ec4f18f2a4cd3897b2-x86_64.chimeraCore)</sub> |
| [Ruffle](https://github.com/ToolAssisted-run/chimera-core-ruffle) | Flash | 2026-11-13 | <sub>[ruffle-61d5d5888772526f0a4c8a5faca102d3c828a67c-x86_64.chimeraCore](1.2.0Cores/ruffle-61d5d5888772526f0a4c8a5faca102d3c828a67c-x86_64.chimeraCore)</sub> |
| [ScummVM](https://github.com/ToolAssisted-run/chimera-core-scummvm) | ScummVM | 2026-11-13 | <sub>[scummvm-d001bcd8b860c6630d9e82913291004c4bf9bee7-x86_64.chimeraCore](https://github.com/CloakTheLurker/chimera-csx-cores/releases/download/1.2.0Cores-oversize/scummvm-d001bcd8b860c6630d9e82913291004c4bf9bee7-x86_64.chimeraCore)</sub> |
| [SDLPoP](https://github.com/ToolAssisted-run/chimera-core-sdlpop) | PrinceOfPersia | 2026-11-13 | <sub>[sdlpop-f3c09396453409e3ee2a86b58fd51f3c9cde6255-x86_64.chimeraCore](1.2.0Cores/sdlpop-f3c09396453409e3ee2a86b58fd51f3c9cde6255-x86_64.chimeraCore)</sub> |
| [SDLPoP2](https://github.com/ToolAssisted-run/chimera-core-sdlpop2) | PrinceOfPersia2 | 2026-11-13 | <sub>[sdlpop2-e3e6615dcad806e8c305ac4024e2864d23b901af-x86_64.chimeraCore](1.2.0Cores/sdlpop2-e3e6615dcad806e8c305ac4024e2864d23b901af-x86_64.chimeraCore)</sub> |
| [Snes9x](https://github.com/ToolAssisted-run/chimera-core-snes9x) | SNES | 2026-11-08 | <sub>[snes9x-b1df21ac87c0cf351bf76810c73e51c405ba350a-x86_64.chimeraCore](1.2.0Cores/snes9x-b1df21ac87c0cf351bf76810c73e51c405ba350a-x86_64.chimeraCore)</sub> |
| [Stella](https://github.com/ToolAssisted-run/chimera-core-stella) | A26 | 2026-11-08 | <sub>[stella-bb69c2cc2b3e36f0d57654bc884964a2098f9493-x86_64.chimeraCore](1.2.0Cores/stella-bb69c2cc2b3e36f0d57654bc884964a2098f9493-x86_64.chimeraCore)</sub> |
| [Supermodel](https://github.com/ToolAssisted-run/chimera-core-supermodel) | Model3 | 2026-11-13 | <sub>[supermodel-cb1ad4a799b22559b936f20eb59299c0a5fb78b0-x86_64.chimeraCore](1.2.0Cores/supermodel-cb1ad4a799b22559b936f20eb59299c0a5fb78b0-x86_64.chimeraCore)</sub> |
| [SyndicatFX](https://github.com/ToolAssisted-run/chimera-core-syndicatfx) | Syndicate | 2026-11-13 | <sub>[syndicatfx-777d3b396e17337ac102eb26c416bba4062e50ee-x86_64.chimeraCore](1.2.0Cores/syndicatfx-777d3b396e17337ac102eb26c416bba4062e50ee-x86_64.chimeraCore)</sub> |
| [TIC-80](https://github.com/ToolAssisted-run/chimera-core-tic80) | TIC80 | 2026-11-07 | <sub>[tic80-c637a363e85b6c0e238021af404000c240948ad0-x86_64.chimeraCore](1.2.0Cores/tic80-c637a363e85b6c0e238021af404000c240948ad0-x86_64.chimeraCore)</sub> |
| [touchHLE](https://github.com/ToolAssisted-run/chimera-core-touchhle) | iOS | 2026-11-13 | <sub>[touchhle-63769570d241279e5c9941a936c91b94030d5b53-x86_64.chimeraCore](1.2.0Cores/touchhle-63769570d241279e5c9941a936c91b94030d5b53-x86_64.chimeraCore)</sub> |
| [Uzem](https://github.com/ToolAssisted-run/chimera-core-uzem) | UZE | 2026-11-07 | <sub>[uzem-9f5a31d220bcb5674a7903740d18ac79cf46a7c1-x86_64.chimeraCore](1.2.0Cores/uzem-9f5a31d220bcb5674a7903740d18ac79cf46a7c1-x86_64.chimeraCore)</sub> |
| [VICE](https://github.com/ToolAssisted-run/chimera-core-vice) | C64 | 2026-11-07 | <sub>[vice-243799b1eddf83e278ac2a028370195c574f8294-x86_64.chimeraCore](1.2.0Cores/vice-243799b1eddf83e278ac2a028370195c574f8294-x86_64.chimeraCore)</sub> |
| [Virtual Jaguar](https://github.com/ToolAssisted-run/chimera-core-virtualjaguar) | JAG, JAGCD | 2026-11-07 | <sub>[virtualjaguar-246b34ca629884a378d3c0b665b1cbc88dccd02f-x86_64.chimeraCore](1.2.0Cores/virtualjaguar-246b34ca629884a378d3c0b665b1cbc88dccd02f-x86_64.chimeraCore)</sub> |
| [Vita3K](https://github.com/ToolAssisted-run/chimera-core-vita3k) | PSV | 2026-11-13 | <sub>[vita3k-7bfe3b343bfbf59b6e281a40c0cf9e58e7cc3c68-x86_64.chimeraCore](1.2.0Cores/vita3k-7bfe3b343bfbf59b6e281a40c0cf9e58e7cc3c68-x86_64.chimeraCore)</sub> |
| [MAME X68000](https://github.com/ToolAssisted-run/chimera-core-x68k) | X68000 | 2026-11-13 | <sub>[x68k-68357c9e3c24b5b1446cac3c09ff9532a56b5e69-x86_64.chimeraCore](1.2.0Cores/x68k-68357c9e3c24b5b1446cac3c09ff9532a56b5e69-x86_64.chimeraCore)</sub> |
| [xemu](https://github.com/ToolAssisted-run/chimera-core-xemu) | XBOX | 2026-11-13 | <sub>[xemu-aae93b10e5da3ff455290db8cf841fcf044cda01-x86_64.chimeraCore](1.2.0Cores/xemu-aae93b10e5da3ff455290db8cf841fcf044cda01-x86_64.chimeraCore)</sub> |
| [Xenia](https://github.com/ToolAssisted-run/chimera-core-xenia) | X360 | 2026-11-13 | <sub>[xenia-cb45a542ec546947533aed0b78a134e8f0b75bca-x86_64.chimeraCore](1.2.0Cores/xenia-cb45a542ec546947533aed0b78a134e8f0b75bca-x86_64.chimeraCore)</sub> |
| [Zeebx](https://github.com/ToolAssisted-run/chimera-core-zeebx) | ZEEBO | 2026-11-13 | <sub>[zeebx-8209ffb0a97ee827fe599d53df5904bd27316ca0-x86_64.chimeraCore](1.2.0Cores/zeebx-8209ffb0a97ee827fe599d53df5904bd27316ca0-x86_64.chimeraCore)</sub> |
| [ZEsarUX](https://github.com/ToolAssisted-run/chimera-core-zesarux) | ZXN | 2026-11-07 | <sub>[zesarux-148b939238796bc06d4258f4f6da17981e382625-x86_64.chimeraCore](1.2.0Cores/zesarux-148b939238796bc06d4258f4f6da17981e382625-x86_64.chimeraCore)</sub> |

## 1.4.0Cores

63 packages. The 1.2.0 set is here unchanged, plus Mesen, so a project that
runs on 1.2.0 or 1.3.x runs on it too. Its index is
[cores-1.4.0.json](cores-1.4.0.json).

The 60 packages that were in the 1.2.0 folder stay in `1.2.0Cores/`; their
links in the 1.2.0 table above are the ones to use. The only file in
`1.4.0Cores/` is Mesen. Cemu and ScummVM are the same two files as before and
stay in
[the 1.2.0Cores-oversize release](https://github.com/CloakTheLurker/chimera-csx-cores/releases/tag/1.2.0Cores-oversize).
Copy the 60 from `1.2.0Cores`, Mesen from `1.4.0Cores`, and the two oversized
files into `Cores` together.

| Core | Systems | Nightly | Package |
|---|---|---|---|
| [Mesen](https://github.com/ToolAssisted-run/chimera-core-mesen) | NES, SNES, SGB, GB, GBC, GBA, PCE, SGX, PCECD, SMS, GG, SG, CV, WS, WSC, PCV2 | 2026-11-08 | <sub>[mesen-f979dd38e0c20285a4556eecc1d41b7574a59905-x86_64.chimeraCore](1.4.0Cores/mesen-f979dd38e0c20285a4556eecc1d41b7574a59905-x86_64.chimeraCore)</sub> |

Mesen's package declares `settings[].optionLabels` as an array in the order of
its options. Chimera CSX 1.2.0 refused that; 1.4.0 pairs the two and reads it.

## 1.4.1Cores

72 packages. The 1.4.0 set is here unchanged, plus the nine cores upstream
added on 2026-11-15 and 16: Gearboy, Gearsystem, Gearcoleco, Geargrafx,
Gearlynx, Pokket, Geartowns, blueMSX and Sonic 3 A.I.R. Its index is
[cores-1.4.1.json](cores-1.4.1.json).

The 60 packages in `1.2.0Cores/` and Mesen in `1.4.0Cores/` are the ones the
earlier tables link; the nine new files are in `1.4.1Cores/`. Cemu and ScummVM
are the same two files and stay in
[the 1.2.0Cores-oversize release](https://github.com/CloakTheLurker/chimera-csx-cores/releases/tag/1.2.0Cores-oversize).
Copy all of them into `Cores` together.

The nine bring the link-cable systems the earlier sets did not have - Game Gear
Link, Mark III Link and Atari Lynx Link - and the Coleco ADAM, the Sony
PocketStation, the FM Towns, and the MSX2+ and turbo R; Geargrafx adds another
PC Engine CD core and Gearboy another Game Boy family core, beside Sonic 3 A.I.R.
as a game core. Each package declares the firmware it
needs - boot ROMs, a System Card, MSX and PocketStation BIOSes, FM Towns ROMs or
the free TOWNSROM set, and the Sonic & Knuckles + Sonic 3 ROM - and the wizard
asks for it. Gearsystem's FM sound chip and Sonic 3 A.I.R. are non-commercial,
as Chimera's README says.

| Core | Systems | Nightly | Package |
|---|---|---|---|
| [Gearboy](https://github.com/ToolAssisted-run/chimera-core-gearboy) | GB, GBC, SGB, GBL | 2026-11-15 | <sub>[gearboy-7aaf5a77db9ca53e81243ede71b458bcb6eb7954-x86_64.chimeraCore](1.4.1Cores/gearboy-7aaf5a77db9ca53e81243ede71b458bcb6eb7954-x86_64.chimeraCore)</sub> |
| [Gearsystem](https://github.com/ToolAssisted-run/chimera-core-gearsystem) | SMS, GG, SG, GGL, M3L | 2026-11-15 | <sub>[gearsystem-fbd5a45f9737955bfceb209f56d8d33408698a18-x86_64.chimeraCore](1.4.1Cores/gearsystem-fbd5a45f9737955bfceb209f56d8d33408698a18-x86_64.chimeraCore)</sub> |
| [Gearcoleco](https://github.com/ToolAssisted-run/chimera-core-gearcoleco) | CV, ADAM | 2026-11-16 | <sub>[gearcoleco-a61de165d4454540af308c676e09e97bc269e0bf-x86_64.chimeraCore](1.4.1Cores/gearcoleco-a61de165d4454540af308c676e09e97bc269e0bf-x86_64.chimeraCore)</sub> |
| [Geargrafx](https://github.com/ToolAssisted-run/chimera-core-geargrafx) | PCE, SGX, PCECD | 2026-11-15 | <sub>[geargrafx-040d754715ae20c81b796fafeeeaea94b30e5432-x86_64.chimeraCore](1.4.1Cores/geargrafx-040d754715ae20c81b796fafeeeaea94b30e5432-x86_64.chimeraCore)</sub> |
| [Gearlynx](https://github.com/ToolAssisted-run/chimera-core-gearlynx) | LYNX, LYNXLINK | 2026-11-15 | <sub>[gearlynx-0c7ad05d7029e0bb209aa776367288696e0e854e-x86_64.chimeraCore](1.4.1Cores/gearlynx-0c7ad05d7029e0bb209aa776367288696e0e854e-x86_64.chimeraCore)</sub> |
| [Pokket](https://github.com/ToolAssisted-run/chimera-core-pokket) | POCKETSTATION | 2026-11-15 | <sub>[pokket-d1d441361feabed164db613eb2f63c63a85540d3-x86_64.chimeraCore](1.4.1Cores/pokket-d1d441361feabed164db613eb2f63c63a85540d3-x86_64.chimeraCore)</sub> |
| [Geartowns](https://github.com/ToolAssisted-run/chimera-core-geartowns) | FMTowns | 2026-11-15 | <sub>[geartowns-ce6070948052cbece44004766e4897babea50772-x86_64.chimeraCore](1.4.1Cores/geartowns-ce6070948052cbece44004766e4897babea50772-x86_64.chimeraCore)</sub> |
| [blueMSX](https://github.com/ToolAssisted-run/chimera-core-bluemsx) | MSX, MSX2, MSX2P, MSXTR | 2026-11-15 | <sub>[bluemsx-72c20df7437551d13837ca44488b581b515b1637-x86_64.chimeraCore](1.4.1Cores/bluemsx-72c20df7437551d13837ca44488b581b515b1637-x86_64.chimeraCore)</sub> |
| [Sonic 3 A.I.R.](https://github.com/ToolAssisted-run/chimera-core-sonic3air) | S3AIR | 2026-11-15 | <sub>[sonic3air-24e19755bac1d1aaac79c3c19450903c587145bf-x86_64.chimeraCore](1.4.1Cores/sonic3air-24e19755bac1d1aaac79c3c19450903c587145bf-x86_64.chimeraCore)</sub> |

## 1.5.0Cores

74 packages: each core's latest nightly published before 2026-11-20, when
Chimera CSX 1.5.0 shipped. Its index is [cores-1.5.0.json](cores-1.5.0.json).

The 48 files in `1.5.0Cores/` are the 46 packages that changed since the
1.2.0, 1.4.0 and 1.4.1 sets, plus fheroes2 and TheXTech, whose files were
already here. The other 26 packages did not change and stay in `1.2.0Cores/`,
`1.4.0Cores/` and `1.4.1Cores/`, where the earlier tables link them. Copy
every file the index names into `Cores` together.

Cemu and ScummVM are each above GitHub's 100 MB limit for a repository file,
so they are attached to
[the 1.5.0Cores-oversize release](https://github.com/CloakTheLurker/chimera-csx-cores/releases/tag/1.5.0Cores-oversize);
the table's links download them.

The three cores upstream added on 2026-11-21 - OpenGMK, XaviXEmu and OpenSurge -
are not in this set: their first releases came after it, and they belong to
`1.5.3Cores`.

| Core | Systems | Nightly | Package |
|---|---|---|---|
| [AppleWin](https://github.com/ToolAssisted-run/chimera-core-applewin) | AppleII | 2026-11-19 | <sub>[applewin-d9cac33789f41f91b8f4f451e40661e2d3b86349-x86_64.chimeraCore](1.5.0Cores/applewin-d9cac33789f41f91b8f4f451e40661e2d3b86349-x86_64.chimeraCore)</sub> |
| [Azahar](https://github.com/ToolAssisted-run/chimera-core-azahar) | 3DS | 2026-11-19 | <sub>[azahar-ead88c151a8db1375863ca65dde9318655369877-x86_64.chimeraCore](1.5.0Cores/azahar-ead88c151a8db1375863ca65dde9318655369877-x86_64.chimeraCore)</sub> |
| [blueMSX](https://github.com/ToolAssisted-run/chimera-core-bluemsx) | MSX, MSX2, MSX2P, MSXTR | 2026-11-19 | <sub>[bluemsx-ff54dd12492260673f8a9328994c7c6a39036417-x86_64.chimeraCore](1.5.0Cores/bluemsx-ff54dd12492260673f8a9328994c7c6a39036417-x86_64.chimeraCore)</sub> |
| [Cemu](https://github.com/ToolAssisted-run/chimera-core-cemu) | WIIU | 2026-11-19 | <sub>[cemu-6a3d4c495a8bdec05846d7f5900fa09b03dff1c8-x86_64.chimeraCore](https://github.com/CloakTheLurker/chimera-csx-cores/releases/download/1.5.0Cores-oversize/cemu-6a3d4c495a8bdec05846d7f5900fa09b03dff1c8-x86_64.chimeraCore)</sub> |
| [Dolphin](https://github.com/ToolAssisted-run/chimera-core-dolphin) | GC, Wii, Triforce | 2026-11-19 | <sub>[dolphin-4c1e12d8af96487c9cdd2a286bb946f0c15ad6bf-x86_64.chimeraCore](1.5.0Cores/dolphin-4c1e12d8af96487c9cdd2a286bb946f0c15ad6bf-x86_64.chimeraCore)</sub> |
| [DOSBox-X](https://github.com/ToolAssisted-run/chimera-core-dosbox-x) | DOS | 2026-11-19 | <sub>[dosbox-x-96d0c535bec61bccd97bbd7a2f82ff8969923a6e-x86_64.chimeraCore](1.5.0Cores/dosbox-x-96d0c535bec61bccd97bbd7a2f82ff8969923a6e-x86_64.chimeraCore)</sub> |
| [FBNeo](https://github.com/ToolAssisted-run/chimera-core-fbneo) | CPS1, CPS2, CPS3, NEOGEO, SYS16, NEOCD | 2026-11-19 | <sub>[fbneo-081712dac1f5762aecbec0b3475a2594fec4485f-x86_64.chimeraCore](1.5.0Cores/fbneo-081712dac1f5762aecbec0b3475a2594fec4485f-x86_64.chimeraCore)</sub> |
| [fheroes2](https://github.com/ToolAssisted-run/chimera-core-fheroes2) | HoMM2 | 2026-11-19 | <sub>[fheroes2-0645d3273b3354a9b66b441bf8f68ae90d04905b-x86_64.chimeraCore](1.5.0Cores/fheroes2-0645d3273b3354a9b66b441bf8f68ae90d04905b-x86_64.chimeraCore)</sub> |
| [FreeJ2ME-Plus](https://github.com/ToolAssisted-run/chimera-core-freej2me) | J2ME | 2026-11-19 | <sub>[freej2me-7ba06ab8f48cf1a9cbc51f52cbf6af90a3d896e9-x86_64.chimeraCore](1.5.0Cores/freej2me-7ba06ab8f48cf1a9cbc51f52cbf6af90a3d896e9-x86_64.chimeraCore)</sub> |
| [Gambatte](https://github.com/ToolAssisted-run/chimera-core-gambatte) | GB, GBC, SGB, GBL | 2026-11-19 | <sub>[gambatte-2758e2f722b42f5b698ad10577f0a80c9aee199f-x86_64.chimeraCore](1.5.0Cores/gambatte-2758e2f722b42f5b698ad10577f0a80c9aee199f-x86_64.chimeraCore)</sub> |
| [Gearboy](https://github.com/ToolAssisted-run/chimera-core-gearboy) | GB, GBC, SGB, GBL | 2026-11-19 | <sub>[gearboy-630c2205643f2d5ae150ffdc2cdd597fbe226a76-x86_64.chimeraCore](1.5.0Cores/gearboy-630c2205643f2d5ae150ffdc2cdd597fbe226a76-x86_64.chimeraCore)</sub> |
| [Gearcoleco](https://github.com/ToolAssisted-run/chimera-core-gearcoleco) | CV, ADAM | 2026-11-19 | <sub>[gearcoleco-06fb975a4526abfb792a66440b4d082c2a838126-x86_64.chimeraCore](1.5.0Cores/gearcoleco-06fb975a4526abfb792a66440b4d082c2a838126-x86_64.chimeraCore)</sub> |
| [Gearlynx](https://github.com/ToolAssisted-run/chimera-core-gearlynx) | LYNX, LYNXLINK | 2026-11-19 | <sub>[gearlynx-f049003513ab9416a35f004059e92820a5358877-x86_64.chimeraCore](1.5.0Cores/gearlynx-f049003513ab9416a35f004059e92820a5358877-x86_64.chimeraCore)</sub> |
| [Geartowns](https://github.com/ToolAssisted-run/chimera-core-geartowns) | FMTowns | 2026-11-19 | <sub>[geartowns-3c5d1c1bdd59b17bc4370e89b19d63b166ef3020-x86_64.chimeraCore](1.5.0Cores/geartowns-3c5d1c1bdd59b17bc4370e89b19d63b166ef3020-x86_64.chimeraCore)</sub> |
| [Godot 4.4](https://github.com/ToolAssisted-run/chimera-core-godot44) | Godot | 2026-11-19 | <sub>[godot44-7f2b470d6025ef0ffdf0ef6df260a4ae24d1819d-x86_64.chimeraCore](1.5.0Cores/godot44-7f2b470d6025ef0ffdf0ef6df260a4ae24d1819d-x86_64.chimeraCore)</sub> |
| [Godot 4.5](https://github.com/ToolAssisted-run/chimera-core-godot45) | Godot | 2026-11-19 | <sub>[godot45-85aa309780d5de8b023fe85f201f251f81f1270c-x86_64.chimeraCore](1.5.0Cores/godot45-85aa309780d5de8b023fe85f201f251f81f1270c-x86_64.chimeraCore)</sub> |
| [Godot 4.6](https://github.com/ToolAssisted-run/chimera-core-godot46) | Godot | 2026-11-19 | <sub>[godot46-839e767231fbe40a5a1f7d8a5d66eedff304b7fe-x86_64.chimeraCore](1.5.0Cores/godot46-839e767231fbe40a5a1f7d8a5d66eedff304b7fe-x86_64.chimeraCore)</sub> |
| [Godot 4.7](https://github.com/ToolAssisted-run/chimera-core-godot47) | Godot | 2026-11-19 | <sub>[godot47-e85c6747b97d97507620ce0d7463e686df646c7b-x86_64.chimeraCore](1.5.0Cores/godot47-e85c6747b97d97507620ce0d7463e686df646c7b-x86_64.chimeraCore)</sub> |
| [Genesis Plus GX](https://github.com/ToolAssisted-run/chimera-core-gpgx) | GEN, SMS, GG, SG, PICO | 2026-11-19 | <sub>[gpgx-8ff655825842107367178bbeda2ea8323ba8f8d5-x86_64.chimeraCore](1.5.0Cores/gpgx-8ff655825842107367178bbeda2ea8323ba8f8d5-x86_64.chimeraCore)</sub> |
| [Ikemen GO](https://github.com/ToolAssisted-run/chimera-core-ikemen) | IkemenGO | 2026-11-19 | <sub>[ikemen-db84066e5546b944a2dfe72927b8287b9e1ce1a7-x86_64.chimeraCore](1.5.0Cores/ikemen-db84066e5546b944a2dfe72927b8287b9e1ce1a7-x86_64.chimeraCore)</sub> |
| [MAME](https://github.com/ToolAssisted-run/chimera-core-mame) | ARCADE | 2026-11-19 | <sub>[mame-30d9071d41fe8aaa2aeeb4b3e2bcbbf4191f4ff4-x86_64.chimeraCore](1.5.0Cores/mame-30d9071d41fe8aaa2aeeb4b3e2bcbbf4191f4ff4-x86_64.chimeraCore)</sub> |
| [MAME Home Systems](https://github.com/ToolAssisted-run/chimera-core-mamehome) | A78, INTV, VEC, O2, ChannelF, AmstradCPC, TI83, BBC | 2026-11-19 | <sub>[mamehome-70d5ae1caeb014b38771bee6668ffc48d0706f70-x86_64.chimeraCore](1.5.0Cores/mamehome-70d5ae1caeb014b38771bee6668ffc48d0706f70-x86_64.chimeraCore)</sub> |
| [Mednafen](https://github.com/ToolAssisted-run/chimera-core-mednafen) | SAT, VB, PCFX, LYNX, STV | 2026-11-19 | <sub>[mednafen-e7064dd6833f264b176ab9cb55c84e219d46211f-x86_64.chimeraCore](1.5.0Cores/mednafen-e7064dd6833f264b176ab9cb55c84e219d46211f-x86_64.chimeraCore)</sub> |
| [melonDS](https://github.com/ToolAssisted-run/chimera-core-melonds) | NDS, DSI | 2026-11-19 | <sub>[melonds-1218d4e852e8b7024bab3f166d06f69a997bf990-x86_64.chimeraCore](1.5.0Cores/melonds-1218d4e852e8b7024bab3f166d06f69a997bf990-x86_64.chimeraCore)</sub> |
| [Mesen](https://github.com/ToolAssisted-run/chimera-core-mesen) | NES, SNES, SGB, GB, GBC, GBA, PCE, SGX, PCECD, SMS, GG, SG, CV, WS, WSC, PCV2 | 2026-11-19 | <sub>[mesen-b8882a66b1848f248ee4374d2ca4730f692273f4-x86_64.chimeraCore](1.5.0Cores/mesen-b8882a66b1848f248ee4374d2ca4730f692273f4-x86_64.chimeraCore)</sub> |
| [OpenBOR](https://github.com/ToolAssisted-run/chimera-core-openbor) | OpenBOR | 2026-11-19 | <sub>[openbor-d883925c8d3856d8294c7e03629becef1037d5c3-x86_64.chimeraCore](1.5.0Cores/openbor-d883925c8d3856d8294c7e03629becef1037d5c3-x86_64.chimeraCore)</sub> |
| [Opera](https://github.com/ToolAssisted-run/chimera-core-opera) | 3DO | 2026-11-19 | <sub>[opera-daf74fac3adb637a45eee06e102a4b6249eafb80-x86_64.chimeraCore](1.5.0Cores/opera-daf74fac3adb637a45eee06e102a4b6249eafb80-x86_64.chimeraCore)</sub> |
| [Pokket](https://github.com/ToolAssisted-run/chimera-core-pokket) | POCKETSTATION | 2026-11-19 | <sub>[pokket-ff08a346da3a0023c8cd23a8a230000f9bad9459-x86_64.chimeraCore](1.5.0Cores/pokket-ff08a346da3a0023c8cd23a8a230000f9bad9459-x86_64.chimeraCore)</sub> |
| [PPSSPP](https://github.com/ToolAssisted-run/chimera-core-ppsspp) | PSP | 2026-11-19 | <sub>[ppsspp-eeb25ce97d3e8a3b9a841b902ea438c4d072d79b-x86_64.chimeraCore](1.5.0Cores/ppsspp-eeb25ce97d3e8a3b9a841b902ea438c4d072d79b-x86_64.chimeraCore)</sub> |
| [PUAE](https://github.com/ToolAssisted-run/chimera-core-puae) | AMIGA, CD32, CDTV | 2026-11-19 | <sub>[puae-96159e6b906c24456912e19867d265fb6a9e0fc2-x86_64.chimeraCore](1.5.0Cores/puae-96159e6b906c24456912e19867d265fb6a9e0fc2-x86_64.chimeraCore)</sub> |
| [quickerNES](https://github.com/ToolAssisted-run/chimera-core-quickernes) | NES | 2026-11-19 | <sub>[quickernes-f2774248c7d818a0c14f92359c64bfecfb3db833-x86_64.chimeraCore](1.5.0Cores/quickernes-f2774248c7d818a0c14f92359c64bfecfb3db833-x86_64.chimeraCore)</sub> |
| [RPCS3](https://github.com/ToolAssisted-run/chimera-core-rpcs3) | PS3 | 2026-11-19 | <sub>[rpcs3-70d2a5378bce25e6e3e585dfe09ce2df61542929-x86_64.chimeraCore](1.5.0Cores/rpcs3-70d2a5378bce25e6e3e585dfe09ce2df61542929-x86_64.chimeraCore)</sub> |
| [RSDKv3](https://github.com/ToolAssisted-run/chimera-core-rsdkv3) | SonicCD | 2026-11-19 | <sub>[rsdkv3-5d140dda68f1aad8e781df0a66abb05009952e04-x86_64.chimeraCore](1.5.0Cores/rsdkv3-5d140dda68f1aad8e781df0a66abb05009952e04-x86_64.chimeraCore)</sub> |
| [RSDKv4](https://github.com/ToolAssisted-run/chimera-core-rsdkv4) | Sonic1, Sonic2 | 2026-11-19 | <sub>[rsdkv4-fb4642475c8c650ae204d4d7e527a3a1a832a71a-x86_64.chimeraCore](1.5.0Cores/rsdkv4-fb4642475c8c650ae204d4d7e527a3a1a832a71a-x86_64.chimeraCore)</sub> |
| [RSDKv5](https://github.com/ToolAssisted-run/chimera-core-rsdkv5) | SonicMania | 2026-11-16 | <sub>[rsdkv5-93bc4119f52e1490b6d824616579631da6e8dda5-x86_64.chimeraCore](1.5.0Cores/rsdkv5-93bc4119f52e1490b6d824616579631da6e8dda5-x86_64.chimeraCore)</sub> |
| [RSDKv5U](https://github.com/ToolAssisted-run/chimera-core-rsdkv5u) | SonicOrigins | 2026-11-19 | <sub>[rsdkv5u-e564d84d59763e050bbe71d6d0d4e9ad2f05b584-x86_64.chimeraCore](1.5.0Cores/rsdkv5u-e564d84d59763e050bbe71d6d0d4e9ad2f05b584-x86_64.chimeraCore)</sub> |
| [ScummVM](https://github.com/ToolAssisted-run/chimera-core-scummvm) | ScummVM | 2026-11-19 | <sub>[scummvm-fd4df78147b8fe137c0685ac1ba057143e6b611c-x86_64.chimeraCore](https://github.com/CloakTheLurker/chimera-csx-cores/releases/download/1.5.0Cores-oversize/scummvm-fd4df78147b8fe137c0685ac1ba057143e6b611c-x86_64.chimeraCore)</sub> |
| [Snes9x](https://github.com/ToolAssisted-run/chimera-core-snes9x) | SNES | 2026-11-19 | <sub>[snes9x-754c477dfa75446b59ff1d774e8252cf16bebf3c-x86_64.chimeraCore](1.5.0Cores/snes9x-754c477dfa75446b59ff1d774e8252cf16bebf3c-x86_64.chimeraCore)</sub> |
| [Supermodel](https://github.com/ToolAssisted-run/chimera-core-supermodel) | Model3 | 2026-11-19 | <sub>[supermodel-e57377d747cf227a5ce953f7f5841266fba31758-x86_64.chimeraCore](1.5.0Cores/supermodel-e57377d747cf227a5ce953f7f5841266fba31758-x86_64.chimeraCore)</sub> |
| [TheXTech](https://github.com/ToolAssisted-run/chimera-core-thextech) | SMBX | 2026-11-19 | <sub>[thextech-5372b92b739802278e9deed9edceec55ec0a62cd-x86_64.chimeraCore](1.5.0Cores/thextech-5372b92b739802278e9deed9edceec55ec0a62cd-x86_64.chimeraCore)</sub> |
| [TIC-80](https://github.com/ToolAssisted-run/chimera-core-tic80) | TIC80 | 2026-11-19 | <sub>[tic80-45d415345af91bc5fd137027a93936f95875a302-x86_64.chimeraCore](1.5.0Cores/tic80-45d415345af91bc5fd137027a93936f95875a302-x86_64.chimeraCore)</sub> |
| [touchHLE](https://github.com/ToolAssisted-run/chimera-core-touchhle) | iOS | 2026-11-19 | <sub>[touchhle-9654a6c6985322ac0d8a2e2efb0d38cae226e030-x86_64.chimeraCore](1.5.0Cores/touchhle-9654a6c6985322ac0d8a2e2efb0d38cae226e030-x86_64.chimeraCore)</sub> |
| [Uzem](https://github.com/ToolAssisted-run/chimera-core-uzem) | UZE | 2026-11-19 | <sub>[uzem-d4af81ef241af077bed2ae306fc53d85b6d243ef-x86_64.chimeraCore](1.5.0Cores/uzem-d4af81ef241af077bed2ae306fc53d85b6d243ef-x86_64.chimeraCore)</sub> |
| [VICE](https://github.com/ToolAssisted-run/chimera-core-vice) | C64 | 2026-11-19 | <sub>[vice-3a65385cf4857f32c994acf7b400853f3e4273f6-x86_64.chimeraCore](1.5.0Cores/vice-3a65385cf4857f32c994acf7b400853f3e4273f6-x86_64.chimeraCore)</sub> |
| [Virtual Jaguar](https://github.com/ToolAssisted-run/chimera-core-virtualjaguar) | JAG, JAGCD | 2026-11-19 | <sub>[virtualjaguar-1db11fbbd2143f57a1f545dc04ee45de42a2eaf7-x86_64.chimeraCore](1.5.0Cores/virtualjaguar-1db11fbbd2143f57a1f545dc04ee45de42a2eaf7-x86_64.chimeraCore)</sub> |
| [Vita3K](https://github.com/ToolAssisted-run/chimera-core-vita3k) | PSV | 2026-11-19 | <sub>[vita3k-b6656eda3cc071cacd02fccb85c707824727fc5b-x86_64.chimeraCore](1.5.0Cores/vita3k-b6656eda3cc071cacd02fccb85c707824727fc5b-x86_64.chimeraCore)</sub> |
| [MAME X68000](https://github.com/ToolAssisted-run/chimera-core-x68k) | X68000 | 2026-11-19 | <sub>[x68k-ded2ba370b71fad6aabc4e9ca434d7e0fa94428b-x86_64.chimeraCore](1.5.0Cores/x68k-ded2ba370b71fad6aabc4e9ca434d7e0fa94428b-x86_64.chimeraCore)</sub> |
| [xemu](https://github.com/ToolAssisted-run/chimera-core-xemu) | XBOX | 2026-11-19 | <sub>[xemu-57f06270b0db0b98e7cebe1245ee53f784a6f0cc-x86_64.chimeraCore](1.5.0Cores/xemu-57f06270b0db0b98e7cebe1245ee53f784a6f0cc-x86_64.chimeraCore)</sub> |
| [Xenia](https://github.com/ToolAssisted-run/chimera-core-xenia) | X360 | 2026-11-19 | <sub>[xenia-8c542a5f86fcad827e83214877025695d6b9ce9e-x86_64.chimeraCore](1.5.0Cores/xenia-8c542a5f86fcad827e83214877025695d6b9ce9e-x86_64.chimeraCore)</sub> |
| [Zeebx](https://github.com/ToolAssisted-run/chimera-core-zeebx) | ZEEBO | 2026-11-19 | <sub>[zeebx-bc20bc1e04531689661b330ff67ffea91b811a41-x86_64.chimeraCore](1.5.0Cores/zeebx-bc20bc1e04531689661b330ff67ffea91b811a41-x86_64.chimeraCore)</sub> |

## 1.5.3Cores

77 packages: the 1.4.1 packages, the three cores added on 2026-11-21 -
OpenGMK, for GameMaker 8 games; XaviXEmu, for XaviX games with plain controls;
and OpenSurge, the Open Surge Engine - and Supermodel's new package, which adds
Sega Model 2 and Model 1 to Model 3. Its index is
[cores-1.5.3.json](cores-1.5.3.json).

The 60 packages in `1.2.0Cores/`, Mesen in `1.4.0Cores/`, the nine in
`1.4.1Cores/`, fheroes2 and TheXTech in `1.5.0Cores/` are the files this set
was checked with; the four files it adds or replaces are in `1.5.3Cores/`. The
Supermodel package it replaces stays in `1.2.0Cores/`. Copy the 75 files the
index names into `Cores` together. Cemu and
ScummVM are the same two files as before and stay in
[the 1.2.0Cores-oversize release](https://github.com/CloakTheLurker/chimera-csx-cores/releases/tag/1.2.0Cores-oversize).

OpenGMK and OpenSurge are game cores: the first runs the person's own GameMaker
8.0 or 8.1 game from its `.exe`, and the second ships Surge the Rabbit and
takes another game made with the engine as a zip. XaviXEmu runs the
plug-and-play sets whose controls are plain buttons - Excite Boxing plays, MX
Dirt Rebel and IDATEN Jump are accepted but were not tried - and refuses the
rest with a reason. Their terms are GPL-2.0-only, GPL-3.0 and BSD-3-Clause;
none is non-commercial. Supermodel needs the Model 2 and Model 1 ROM sets for
the boards it now offers, and only the core's own test programs have been run
on them, not a real game. Each package also carries a Save Data window of its
own design; the WinForms window does not show a package's windows, and its own
Export Save Data does the same job.

| Core | Systems | Nightly | Package |
|---|---|---|---|
| [OpenGMK](https://github.com/ToolAssisted-run/chimera-core-opengmk) | GameMaker 8 | 2026-11-21 | <sub>[opengmk-e8f34d3c7c7760ba50ecab1ecf13e1dab06fa55a-x86_64.chimeraCore](1.5.3Cores/opengmk-e8f34d3c7c7760ba50ecab1ecf13e1dab06fa55a-x86_64.chimeraCore)</sub> |
| [XaviXEmu](https://github.com/ToolAssisted-run/chimera-core-xavixemu) | XaviX | 2026-11-21 | <sub>[xavixemu-cac105e3d04596e4db2087028fae13eac5c839d3-x86_64.chimeraCore](1.5.3Cores/xavixemu-cac105e3d04596e4db2087028fae13eac5c839d3-x86_64.chimeraCore)</sub> |
| [OpenSurge](https://github.com/ToolAssisted-run/chimera-core-opensurge) | Open Surge Engine | 2026-11-21 | <sub>[opensurge-2f0e2e70aee5fcb3dcfea25ac0053cdc5a37febb-x86_64.chimeraCore](1.5.3Cores/opensurge-2f0e2e70aee5fcb3dcfea25ac0053cdc5a37febb-x86_64.chimeraCore)</sub> |
| [Supermodel](https://github.com/ToolAssisted-run/chimera-core-supermodel) | Model3, Model2, Model1 | 2026-11-21 | <sub>[supermodel-87c384079e5f9d54d2ef1cf80b525600a95f3c9f-x86_64.chimeraCore](1.5.3Cores/supermodel-87c384079e5f9d54d2ef1cf80b525600a95f3c9f-x86_64.chimeraCore)</sub> |

## 1.7.1Cores

77 packages: the 1.5.3 set with two packages at the newest nightly published on
2026-12-06. ares is refreshed because its Mega CD BIOS entry changed: the
package now takes any dump of the size that BIOS has, and names the dumps it
knows instead of refusing one it does not recognise. Chimera CSX 1.7.1 is the
first release that reads that entry, so 1.7.0 and earlier refuse this package.
MAME Home Systems adds the Super A'Can. Its index is
[cores-1.7.1.json](cores-1.7.1.json).

The 75 packages the index names in `1.2.0Cores/`, `1.4.0Cores/`, `1.4.1Cores/`,
`1.5.0Cores/` and `1.5.3Cores/` are the files this set was checked with; the two
files it replaces are in `1.7.1Cores/`. Copy the 75 files the index names into
`Cores` together. Cemu and ScummVM are the same two files as before and stay in
[the 1.2.0Cores-oversize release](https://github.com/CloakTheLurker/chimera-csx-cores/releases/tag/1.2.0Cores-oversize).

| Core | Systems | Nightly | Package |
|---|---|---|---|
| [ares](https://github.com/ToolAssisted-run/chimera-core-ares) | N64, N64DD, NES, GEN, SMS, GG, SG, A26, MYV, GB, GBC, WS, WSC, ZXS, GBA, CV, MSX, PS1, A52, NGP, NGPC, NG, SFC, 32X, MSX2, MCD, PCE, SGX, MCD32X, PCECD | 2026-12-06 | <sub>[ares-c32898e2ffb77db2ef41013eae8f1efc03728a5f-x86_64.chimeraCore](1.7.1Cores/ares-c32898e2ffb77db2ef41013eae8f1efc03728a5f-x86_64.chimeraCore)</sub> |
| [MAME Home Systems](https://github.com/ToolAssisted-run/chimera-core-mamehome) | A78, INTV, VEC, O2, ChannelF, AmstradCPC, TI83, BBC, SuperACan | 2026-12-06 | <sub>[mamehome-ed391499d44fbed307997c91bdb04e706a087445-x86_64.chimeraCore](1.7.1Cores/mamehome-ed391499d44fbed307997c91bdb04e706a087445-x86_64.chimeraCore)</sub> |

## 1.8.2Cores

82 packages, 1344 MiB together: every core in the roster at the latest nightly
published on 2026-12-12. Its index is [cores-1.8.2.json](cores-1.8.2.json).

The 78 files in `1.8.2Cores/` are the packages that changed since the 1.7.1
set, plus qemu, uzdoom, odin, mgba and codenameengine, which join the roster.
Ruffle and DSDA-Doom did not change and stay in `1.2.0Cores/`, where the 1.2.0
table links them. Copy every file the index names into `Cores` together.

Cemu and ScummVM are each above GitHub's 100 MB limit for a repository file,
so they are attached to
[the 1.8.2Cores-oversize release](https://github.com/CloakTheLurker/chimera-csx-cores/releases/tag/1.8.2Cores-oversize);
the table's links download them.

QEMU is another PC core, beside PCem and 86Box. UZDoom is a game core for
GZDoom games. Odin is the Hikaru arcade board. mGBA is another Game Boy
Advance and Game Boy core, beside Gambatte. The Codename Engine is a game
core for games made with it. Each package declares what it runs on, and the
wizard asks for the files a core needs.

| Core | Systems | Nightly | Package |
|---|---|---|---|
| [86Box](https://github.com/ToolAssisted-run/chimera-core-86box) | PC | 2026-12-11 | <sub>[86box-d1aaedd33bf81ebc54d6f4ba4e4a94ca19249390-x86_64.chimeraCore](1.8.2Cores/86box-d1aaedd33bf81ebc54d6f4ba4e4a94ca19249390-x86_64.chimeraCore)</sub> |
| [AppleWin](https://github.com/ToolAssisted-run/chimera-core-applewin) | AppleII | 2026-12-11 | <sub>[applewin-d9a829e9413af9fb43e9826c7a51d32c29145440-x86_64.chimeraCore](1.8.2Cores/applewin-d9a829e9413af9fb43e9826c7a51d32c29145440-x86_64.chimeraCore)</sub> |
| [ares](https://github.com/ToolAssisted-run/chimera-core-ares) | N64, N64DD, NES, GEN, SMS, GG, SG, A26, MYV, GB, GBC, WS, WSC, ZXS, GBA, CV, MSX, PS1, A52, NGP, NGPC, NG, SFC, 32X, MSX2, MCD, PCE, SGX, MCD32X, PCECD | 2026-12-11 | <sub>[ares-ac9ca3b1c59be9de78fe568e637dceaf9ed7eb39-x86_64.chimeraCore](1.8.2Cores/ares-ac9ca3b1c59be9de78fe568e637dceaf9ed7eb39-x86_64.chimeraCore)</sub> |
| [Azahar](https://github.com/ToolAssisted-run/chimera-core-azahar) | 3DS | 2026-12-04 | <sub>[azahar-fe0672e9b22c810743d7db14494a6ea1d208f006-x86_64.chimeraCore](1.8.2Cores/azahar-fe0672e9b22c810743d7db14494a6ea1d208f006-x86_64.chimeraCore)</sub> |
| [blueMSX](https://github.com/ToolAssisted-run/chimera-core-bluemsx) | MSX, MSX2, MSX2P, MSXTR | 2026-12-11 | <sub>[bluemsx-fd3d17b7f9d3511b1959b4ca891f09ace35d04bf-x86_64.chimeraCore](1.8.2Cores/bluemsx-fd3d17b7f9d3511b1959b4ca891f09ace35d04bf-x86_64.chimeraCore)</sub> |
| [bsnes v115](https://github.com/ToolAssisted-run/chimera-core-bsnes115) | SNES | 2026-12-11 | <sub>[bsnes115-46b6d283480183fee8708556bc2449f0955d0e2f-x86_64.chimeraCore](1.8.2Cores/bsnes115-46b6d283480183fee8708556bc2449f0955d0e2f-x86_64.chimeraCore)</sub> |
| [Cadmium](https://github.com/ToolAssisted-run/chimera-core-cadmium) | CHIP8 | 2026-12-11 | <sub>[cadmium-c6bc50298a0423bdf02f18c8c4389f5a2e28ce1e-x86_64.chimeraCore](1.8.2Cores/cadmium-c6bc50298a0423bdf02f18c8c4389f5a2e28ce1e-x86_64.chimeraCore)</sub> |
| [Cemu](https://github.com/ToolAssisted-run/chimera-core-cemu) | WIIU | 2026-12-04 | <sub>[cemu-4fad6aabde5535ef72bbdc1dad971bc1bcdaed9c-x86_64.chimeraCore](https://github.com/CloakTheLurker/chimera-csx-cores/releases/download/1.8.2Cores-oversize/cemu-4fad6aabde5535ef72bbdc1dad971bc1bcdaed9c-x86_64.chimeraCore)</sub> |
| [Codename Engine](https://github.com/ToolAssisted-run/chimera-core-codenameengine) | CodenameEngine | 2026-12-12 | <sub>[codenameengine-e9017fc262bd64e65793798d4bb99b887feea0ca-x86_64.chimeraCore](1.8.2Cores/codenameengine-e9017fc262bd64e65793798d4bb99b887feea0ca-x86_64.chimeraCore)</sub> |
| [Dolphin](https://github.com/ToolAssisted-run/chimera-core-dolphin) | GC, Wii, Triforce | 2026-11-30 | <sub>[dolphin-da838f57f874ed115c21fd0636d845d7e7269eef-x86_64.chimeraCore](1.8.2Cores/dolphin-da838f57f874ed115c21fd0636d845d7e7269eef-x86_64.chimeraCore)</sub> |
| [DOSBox-X](https://github.com/ToolAssisted-run/chimera-core-dosbox-x) | DOS | 2026-12-09 | <sub>[dosbox-x-83f4813a49d164e34660adcad8f18c34787359c5-x86_64.chimeraCore](1.8.2Cores/dosbox-x-83f4813a49d164e34660adcad8f18c34787359c5-x86_64.chimeraCore)</sub> |
| [DuckStation](https://github.com/ToolAssisted-run/chimera-core-duckstation) | PS1, NAMCOS11, KONAMIGQ | 2026-12-11 | <sub>[duckstation-ab9e9001c0a5a627ee62e82c11d89d8e15c081a1-x86_64.chimeraCore](1.8.2Cores/duckstation-ab9e9001c0a5a627ee62e82c11d89d8e15c081a1-x86_64.chimeraCore)</sub> |
| [EKA2L1](https://github.com/ToolAssisted-run/chimera-core-eka2l1) | SYMBIAN | 2026-12-11 | <sub>[eka2l1-114fb2f942d812a853d302b9cec7c31981a54962-x86_64.chimeraCore](1.8.2Cores/eka2l1-114fb2f942d812a853d302b9cec7c31981a54962-x86_64.chimeraCore)</sub> |
| [FBNeo](https://github.com/ToolAssisted-run/chimera-core-fbneo) | CPS1, CPS2, CPS3, NEOGEO, SYS16, NEOCD | 2026-12-11 | <sub>[fbneo-da2250a1a6a9f97c8975f1f4d744df0c79bd7aa0-x86_64.chimeraCore](1.8.2Cores/fbneo-da2250a1a6a9f97c8975f1f4d744df0c79bd7aa0-x86_64.chimeraCore)</sub> |
| [fheroes2](https://github.com/ToolAssisted-run/chimera-core-fheroes2) | HoMM2 | 2026-12-11 | <sub>[fheroes2-18e987902bbf5edd5b58f421e0fd26f727bcd76c-x86_64.chimeraCore](1.8.2Cores/fheroes2-18e987902bbf5edd5b58f421e0fd26f727bcd76c-x86_64.chimeraCore)</sub> |
| [Flycast](https://github.com/ToolAssisted-run/chimera-core-flycast) | DC, NAOMI, NAOMI2, AW | 2026-11-28 | <sub>[flycast-4a96b28800d9eca64dbba7a45b34c4b4d999916a-x86_64.chimeraCore](1.8.2Cores/flycast-4a96b28800d9eca64dbba7a45b34c4b4d999916a-x86_64.chimeraCore)</sub> |
| [FreeJ2ME-Plus](https://github.com/ToolAssisted-run/chimera-core-freej2me) | J2ME | 2026-12-12 | <sub>[freej2me-205c41b1a1562d1053dc56d5cea1a502aa618419-x86_64.chimeraCore](1.8.2Cores/freej2me-205c41b1a1562d1053dc56d5cea1a502aa618419-x86_64.chimeraCore)</sub> |
| [Fuse](https://github.com/ToolAssisted-run/chimera-core-fuse) | ZXS | 2026-12-11 | <sub>[fuse-28d9f01f63ff3abfe290b42c0b9e46d2b775bc6a-x86_64.chimeraCore](1.8.2Cores/fuse-28d9f01f63ff3abfe290b42c0b9e46d2b775bc6a-x86_64.chimeraCore)</sub> |
| [Gambatte](https://github.com/ToolAssisted-run/chimera-core-gambatte) | GB, GBC, SGB, GBL | 2026-12-12 | <sub>[gambatte-b6bec8dc5e73bbd790a3d3c4b038eb60cb520d8b-x86_64.chimeraCore](1.8.2Cores/gambatte-b6bec8dc5e73bbd790a3d3c4b038eb60cb520d8b-x86_64.chimeraCore)</sub> |
| [Gearboy](https://github.com/ToolAssisted-run/chimera-core-gearboy) | GB, GBC, SGB, GBL | 2026-12-11 | <sub>[gearboy-d21ca9e9b2e4123e3404a3693356c9b631216c71-x86_64.chimeraCore](1.8.2Cores/gearboy-d21ca9e9b2e4123e3404a3693356c9b631216c71-x86_64.chimeraCore)</sub> |
| [Gearcoleco](https://github.com/ToolAssisted-run/chimera-core-gearcoleco) | CV, ADAM | 2026-12-11 | <sub>[gearcoleco-f37b7928b7a722f953e9deba75e886f9dd5fcec5-x86_64.chimeraCore](1.8.2Cores/gearcoleco-f37b7928b7a722f953e9deba75e886f9dd5fcec5-x86_64.chimeraCore)</sub> |
| [Geargrafx](https://github.com/ToolAssisted-run/chimera-core-geargrafx) | PCE, SGX, PCECD | 2026-12-11 | <sub>[geargrafx-8617edec8674d612a864e37a4853141a556d27a1-x86_64.chimeraCore](1.8.2Cores/geargrafx-8617edec8674d612a864e37a4853141a556d27a1-x86_64.chimeraCore)</sub> |
| [Gearlynx](https://github.com/ToolAssisted-run/chimera-core-gearlynx) | LYNX, LYNXLINK | 2026-12-12 | <sub>[gearlynx-8fbc73f0d5982c08c0c40fa23ace161e4b157fbc-x86_64.chimeraCore](1.8.2Cores/gearlynx-8fbc73f0d5982c08c0c40fa23ace161e4b157fbc-x86_64.chimeraCore)</sub> |
| [Gearsystem](https://github.com/ToolAssisted-run/chimera-core-gearsystem) | SMS, GG, SG, GGL, M3L | 2026-12-11 | <sub>[gearsystem-f0f03cc520e0e3cdf0cbb9136c1e50d561b29791-x86_64.chimeraCore](1.8.2Cores/gearsystem-f0f03cc520e0e3cdf0cbb9136c1e50d561b29791-x86_64.chimeraCore)</sub> |
| [Geartowns](https://github.com/ToolAssisted-run/chimera-core-geartowns) | FMTowns | 2026-12-11 | <sub>[geartowns-8b5bb7316c5d6f996edc5363ec3351d300f272c0-x86_64.chimeraCore](1.8.2Cores/geartowns-8b5bb7316c5d6f996edc5363ec3351d300f272c0-x86_64.chimeraCore)</sub> |
| [Godot 4.4](https://github.com/ToolAssisted-run/chimera-core-godot44) | Godot | 2026-11-28 | <sub>[godot44-5a98afd29b985363af79ca6203f28180ec52519b-x86_64.chimeraCore](1.8.2Cores/godot44-5a98afd29b985363af79ca6203f28180ec52519b-x86_64.chimeraCore)</sub> |
| [Godot 4.5](https://github.com/ToolAssisted-run/chimera-core-godot45) | Godot | 2026-11-28 | <sub>[godot45-d1656d437d707810bac206367e59add45ff7e2be-x86_64.chimeraCore](1.8.2Cores/godot45-d1656d437d707810bac206367e59add45ff7e2be-x86_64.chimeraCore)</sub> |
| [Godot 4.6](https://github.com/ToolAssisted-run/chimera-core-godot46) | Godot | 2026-11-28 | <sub>[godot46-12f4519df432c332a7a5874708a1465e2dfcd511-x86_64.chimeraCore](1.8.2Cores/godot46-12f4519df432c332a7a5874708a1465e2dfcd511-x86_64.chimeraCore)</sub> |
| [Godot 4.7](https://github.com/ToolAssisted-run/chimera-core-godot47) | Godot | 2026-11-28 | <sub>[godot47-25dd29ef0cb452ddca10131232b960008486dfe3-x86_64.chimeraCore](1.8.2Cores/godot47-25dd29ef0cb452ddca10131232b960008486dfe3-x86_64.chimeraCore)</sub> |
| [Genesis Plus GX](https://github.com/ToolAssisted-run/chimera-core-gpgx) | GEN, SMS, GG, SG, PICO | 2026-12-11 | <sub>[gpgx-482553bd319093bbbf2ac26e3c74363529e3b6fa-x86_64.chimeraCore](1.8.2Cores/gpgx-482553bd319093bbbf2ac26e3c74363529e3b6fa-x86_64.chimeraCore)</sub> |
| [Ikemen GO](https://github.com/ToolAssisted-run/chimera-core-ikemen) | IkemenGO | 2026-11-28 | <sub>[ikemen-d05b7bce0674e5189411b4e19f89645e4f6f03c8-x86_64.chimeraCore](1.8.2Cores/ikemen-d05b7bce0674e5189411b4e19f89645e4f6f03c8-x86_64.chimeraCore)</sub> |
| [MAME](https://github.com/ToolAssisted-run/chimera-core-mame) | ARCADE | 2026-12-11 | <sub>[mame-9528242dd6e40d16fdc1d4d6805782c66d301c13-x86_64.chimeraCore](1.8.2Cores/mame-9528242dd6e40d16fdc1d4d6805782c66d301c13-x86_64.chimeraCore)</sub> |
| [MAME Home Systems](https://github.com/ToolAssisted-run/chimera-core-mamehome) | A78, INTV, VEC, O2, ChannelF, AmstradCPC, TI83, BBC, SuperACan | 2026-12-12 | <sub>[mamehome-ca39e4eb9c8074c6b5bb48ad542dca4f6a7a341b-x86_64.chimeraCore](1.8.2Cores/mamehome-ca39e4eb9c8074c6b5bb48ad542dca4f6a7a341b-x86_64.chimeraCore)</sub> |
| [Mednafen](https://github.com/ToolAssisted-run/chimera-core-mednafen) | SAT, VB, PCFX, LYNX, STV | 2026-12-11 | <sub>[mednafen-807cc5f9c6498b91d58ef5e627edb5dd2751d1f7-x86_64.chimeraCore](1.8.2Cores/mednafen-807cc5f9c6498b91d58ef5e627edb5dd2751d1f7-x86_64.chimeraCore)</sub> |
| [melonDS](https://github.com/ToolAssisted-run/chimera-core-melonds) | NDS, DSI | 2026-12-11 | <sub>[melonds-33e57a4de385d51ccf423e99fa0a317c75859ade-x86_64.chimeraCore](1.8.2Cores/melonds-33e57a4de385d51ccf423e99fa0a317c75859ade-x86_64.chimeraCore)</sub> |
| [Mesen](https://github.com/ToolAssisted-run/chimera-core-mesen) | NES, SNES, SGB, GB, GBC, GBA, PCE, SGX, PCECD, SMS, GG, SG, CV, WS, WSC, PCV2 | 2026-12-11 | <sub>[mesen-db02af668a57c55990db97edd6469c5fea04bf23-x86_64.chimeraCore](1.8.2Cores/mesen-db02af668a57c55990db97edd6469c5fea04bf23-x86_64.chimeraCore)</sub> |
| [mGBA](https://github.com/ToolAssisted-run/chimera-core-mgba) | GBA, GB, GBC, SGB | 2026-12-11 | <sub>[mgba-d3fd148f8b20e3dd78a2f67a2684e74d3b76bcc0-x86_64.chimeraCore](1.8.2Cores/mgba-d3fd148f8b20e3dd78a2f67a2684e74d3b76bcc0-x86_64.chimeraCore)</sub> |
| [Odin](https://github.com/ToolAssisted-run/chimera-core-odin) | HIKARU | 2026-12-08 | <sub>[odin-8b226652f49da93b8d497a82e7cfff19972b6cb9-x86_64.chimeraCore](1.8.2Cores/odin-8b226652f49da93b8d497a82e7cfff19972b6cb9-x86_64.chimeraCore)</sub> |
| [Open4DBoxing](https://github.com/ToolAssisted-run/chimera-core-open4dboxing) | 4DSportsBoxing | 2026-12-11 | <sub>[open4dboxing-1d99593e73c2de6205e42e820cce27602c31bfa2-x86_64.chimeraCore](1.8.2Cores/open4dboxing-1d99593e73c2de6205e42e820cce27602c31bfa2-x86_64.chimeraCore)</sub> |
| [OpenBOR](https://github.com/ToolAssisted-run/chimera-core-openbor) | OpenBOR | 2026-11-28 | <sub>[openbor-aaf934a5a9fafedc82e235e8d6569238718a9ae0-x86_64.chimeraCore](1.8.2Cores/openbor-aaf934a5a9fafedc82e235e8d6569238718a9ae0-x86_64.chimeraCore)</sub> |
| [OpenGMK](https://github.com/ToolAssisted-run/chimera-core-opengmk) | GameMaker8 | 2026-12-11 | <sub>[opengmk-5dd02e9641eb00bd8d0b5c006ad5e558625c33ac-x86_64.chimeraCore](1.8.2Cores/opengmk-5dd02e9641eb00bd8d0b5c006ad5e558625c33ac-x86_64.chimeraCore)</sub> |
| [OpenSamurai](https://github.com/ToolAssisted-run/chimera-core-opensamurai) | SwordOfTheSamurai | 2026-12-11 | <sub>[opensamurai-d92e0b0a86cd34bf353f7b0c848b22827fbc2782-x86_64.chimeraCore](1.8.2Cores/opensamurai-d92e0b0a86cd34bf353f7b0c848b22827fbc2782-x86_64.chimeraCore)</sub> |
| [OpenSurge](https://github.com/ToolAssisted-run/chimera-core-opensurge) | OpenSurge | 2026-12-01 | <sub>[opensurge-eafb380691aea98b6dd2a471cbfa7a9d274c33ca-x86_64.chimeraCore](1.8.2Cores/opensurge-eafb380691aea98b6dd2a471cbfa7a9d274c33ca-x86_64.chimeraCore)</sub> |
| [Opera](https://github.com/ToolAssisted-run/chimera-core-opera) | 3DO | 2026-11-28 | <sub>[opera-d466371d294580c6e956cd29f37ea00e8daf1f12-x86_64.chimeraCore](1.8.2Cores/opera-d466371d294580c6e956cd29f37ea00e8daf1f12-x86_64.chimeraCore)</sub> |
| [PCem](https://github.com/ToolAssisted-run/chimera-core-pcem) | PC | 2026-12-11 | <sub>[pcem-4b7e34b1699db00ceac17fc21a55893ca4dc8ba2-x86_64.chimeraCore](1.8.2Cores/pcem-4b7e34b1699db00ceac17fc21a55893ca4dc8ba2-x86_64.chimeraCore)</sub> |
| [PCSX2](https://github.com/ToolAssisted-run/chimera-core-pcsx2) | PS2, NAMCO246, NAMCO256, NAMCOSUPER256 | 2026-12-09 | <sub>[pcsx2-eaa200b389fbc0438c42db3de90a30e8a4c0f84d-x86_64.chimeraCore](1.8.2Cores/pcsx2-eaa200b389fbc0438c42db3de90a30e8a4c0f84d-x86_64.chimeraCore)</sub> |
| [Pokket](https://github.com/ToolAssisted-run/chimera-core-pokket) | POCKETSTATION | 2026-12-11 | <sub>[pokket-d8a75d1afe0d829c81134735484f0d31f79f8e3b-x86_64.chimeraCore](1.8.2Cores/pokket-d8a75d1afe0d829c81134735484f0d31f79f8e3b-x86_64.chimeraCore)</sub> |
| [PPSSPP](https://github.com/ToolAssisted-run/chimera-core-ppsspp) | PSP | 2026-12-11 | <sub>[ppsspp-7fede86cf41c72eed46200195b72abd8e09c0805-x86_64.chimeraCore](1.8.2Cores/ppsspp-7fede86cf41c72eed46200195b72abd8e09c0805-x86_64.chimeraCore)</sub> |
| [PUAE](https://github.com/ToolAssisted-run/chimera-core-puae) | AMIGA, CD32, CDTV | 2026-12-11 | <sub>[puae-9ff7cb2f11423066f48abfb2595c6e51be0fd6e9-x86_64.chimeraCore](1.8.2Cores/puae-9ff7cb2f11423066f48abfb2595c6e51be0fd6e9-x86_64.chimeraCore)</sub> |
| [QEMU](https://github.com/ToolAssisted-run/chimera-core-qemu) | PC | 2026-12-11 | <sub>[qemu-5f3f2e55fbb7377ad08ea79ae0a8fdcf3495c72f-x86_64.chimeraCore](1.8.2Cores/qemu-5f3f2e55fbb7377ad08ea79ae0a8fdcf3495c72f-x86_64.chimeraCore)</sub> |
| [quickerNES](https://github.com/ToolAssisted-run/chimera-core-quickernes) | NES | 2026-12-11 | <sub>[quickernes-c797e738b396b9c3f961ed76345d288dea5261d4-x86_64.chimeraCore](1.8.2Cores/quickernes-c797e738b396b9c3f961ed76345d288dea5261d4-x86_64.chimeraCore)</sub> |
| [QuickerNesHawk](https://github.com/ToolAssisted-run/chimera-core-neshawk) | NES | 2026-12-11 | <sub>[quickerneshawk-caa08140ebd2d82b57664bb2946fdf9416f7e3a6-x86_64.chimeraCore](1.8.2Cores/quickerneshawk-caa08140ebd2d82b57664bb2946fdf9416f7e3a6-x86_64.chimeraCore)</sub> |
| [rawgl](https://github.com/ToolAssisted-run/chimera-core-rawgl) | AnotherWorld | 2026-12-11 | <sub>[rawgl-342f34a6919971607364a1aab471c56cb029f19d-x86_64.chimeraCore](1.8.2Cores/rawgl-342f34a6919971607364a1aab471c56cb029f19d-x86_64.chimeraCore)</sub> |
| [RPCS3](https://github.com/ToolAssisted-run/chimera-core-rpcs3) | PS3 | 2026-11-28 | <sub>[rpcs3-8c3951282a51eaa76487360102a434e2013fdb42-x86_64.chimeraCore](1.8.2Cores/rpcs3-8c3951282a51eaa76487360102a434e2013fdb42-x86_64.chimeraCore)</sub> |
| [RSDKv3](https://github.com/ToolAssisted-run/chimera-core-rsdkv3) | SonicCD | 2026-12-11 | <sub>[rsdkv3-9b2d409b6331c1ff4b943b8816c5cdbaef86bc7c-x86_64.chimeraCore](1.8.2Cores/rsdkv3-9b2d409b6331c1ff4b943b8816c5cdbaef86bc7c-x86_64.chimeraCore)</sub> |
| [RSDKv4](https://github.com/ToolAssisted-run/chimera-core-rsdkv4) | Sonic1, Sonic2 | 2026-12-11 | <sub>[rsdkv4-f7cee586a334f60a5d8a5c75c93b62ef23954c2b-x86_64.chimeraCore](1.8.2Cores/rsdkv4-f7cee586a334f60a5d8a5c75c93b62ef23954c2b-x86_64.chimeraCore)</sub> |
| [RSDKv5](https://github.com/ToolAssisted-run/chimera-core-rsdkv5) | SonicMania | 2026-12-11 | <sub>[rsdkv5-540434fce2a4dc18bc6b8fbe44f9721eae85596f-x86_64.chimeraCore](1.8.2Cores/rsdkv5-540434fce2a4dc18bc6b8fbe44f9721eae85596f-x86_64.chimeraCore)</sub> |
| [RSDKv5U](https://github.com/ToolAssisted-run/chimera-core-rsdkv5u) | SonicOrigins | 2026-12-11 | <sub>[rsdkv5u-a25747c77df5095fb50171093d9520664634149a-x86_64.chimeraCore](1.8.2Cores/rsdkv5u-a25747c77df5095fb50171093d9520664634149a-x86_64.chimeraCore)</sub> |
| [ScummVM](https://github.com/ToolAssisted-run/chimera-core-scummvm) | ScummVM | 2026-12-10 | <sub>[scummvm-e07584d09b067827e6077a84dd35521a2bf2f97d-x86_64.chimeraCore](https://github.com/CloakTheLurker/chimera-csx-cores/releases/download/1.8.2Cores-oversize/scummvm-e07584d09b067827e6077a84dd35521a2bf2f97d-x86_64.chimeraCore)</sub> |
| [SDLPoP](https://github.com/ToolAssisted-run/chimera-core-sdlpop) | PrinceOfPersia | 2026-12-11 | <sub>[sdlpop-d0a67129bca0a256877a350b73a5b8257694ccef-x86_64.chimeraCore](1.8.2Cores/sdlpop-d0a67129bca0a256877a350b73a5b8257694ccef-x86_64.chimeraCore)</sub> |
| [SDLPoP2](https://github.com/ToolAssisted-run/chimera-core-sdlpop2) | PrinceOfPersia2 | 2026-12-11 | <sub>[sdlpop2-81b38ea890eefb4d0863736ea77da8786d5b8e4f-x86_64.chimeraCore](1.8.2Cores/sdlpop2-81b38ea890eefb4d0863736ea77da8786d5b8e4f-x86_64.chimeraCore)</sub> |
| [Snes9x](https://github.com/ToolAssisted-run/chimera-core-snes9x) | SNES | 2026-12-11 | <sub>[snes9x-0b4ce2c8c2b77880d386d3d7dd2a0b4aa5034c83-x86_64.chimeraCore](1.8.2Cores/snes9x-0b4ce2c8c2b77880d386d3d7dd2a0b4aa5034c83-x86_64.chimeraCore)</sub> |
| [Sonic 3 A.I.R.](https://github.com/ToolAssisted-run/chimera-core-sonic3air) | S3AIR | 2026-12-11 | <sub>[sonic3air-564eacb8b9984caea9a86b7d505087a8878d1fe8-x86_64.chimeraCore](1.8.2Cores/sonic3air-564eacb8b9984caea9a86b7d505087a8878d1fe8-x86_64.chimeraCore)</sub> |
| [Stella](https://github.com/ToolAssisted-run/chimera-core-stella) | A26 | 2026-12-11 | <sub>[stella-3f3948898ac7b9111dc73819066c8e6a840886dd-x86_64.chimeraCore](1.8.2Cores/stella-3f3948898ac7b9111dc73819066c8e6a840886dd-x86_64.chimeraCore)</sub> |
| [Supermodel](https://github.com/ToolAssisted-run/chimera-core-supermodel) | Model3, Model2, Model1 | 2026-11-28 | <sub>[supermodel-9bc9dac9a8469c8ab6a4ba079357a98a0e282433-x86_64.chimeraCore](1.8.2Cores/supermodel-9bc9dac9a8469c8ab6a4ba079357a98a0e282433-x86_64.chimeraCore)</sub> |
| [SyndicatFX](https://github.com/ToolAssisted-run/chimera-core-syndicatfx) | Syndicate | 2026-12-11 | <sub>[syndicatfx-102e872ea7d5d00386c5ee1e081eccdb3a4b544c-x86_64.chimeraCore](1.8.2Cores/syndicatfx-102e872ea7d5d00386c5ee1e081eccdb3a4b544c-x86_64.chimeraCore)</sub> |
| [TheXTech](https://github.com/ToolAssisted-run/chimera-core-thextech) | SMBX | 2026-12-11 | <sub>[thextech-7091d8b827310d169a52eb912db7c535ecbf985e-x86_64.chimeraCore](1.8.2Cores/thextech-7091d8b827310d169a52eb912db7c535ecbf985e-x86_64.chimeraCore)</sub> |
| [TIC-80](https://github.com/ToolAssisted-run/chimera-core-tic80) | TIC80 | 2026-12-11 | <sub>[tic80-756aa9156afd287d6fd9d79d3f3faf0dffd08b4e-x86_64.chimeraCore](1.8.2Cores/tic80-756aa9156afd287d6fd9d79d3f3faf0dffd08b4e-x86_64.chimeraCore)</sub> |
| [touchHLE](https://github.com/ToolAssisted-run/chimera-core-touchhle) | iOS | 2026-12-11 | <sub>[touchhle-1c858e15d36d983ffbf130a675f6be42398e66df-x86_64.chimeraCore](1.8.2Cores/touchhle-1c858e15d36d983ffbf130a675f6be42398e66df-x86_64.chimeraCore)</sub> |
| [UZDoom](https://github.com/ToolAssisted-run/chimera-core-uzdoom) | UZDOOM | 2026-12-12 | <sub>[uzdoom-0a916a0a94408b38f7a1937d051e34ca4c985b7f-x86_64.chimeraCore](1.8.2Cores/uzdoom-0a916a0a94408b38f7a1937d051e34ca4c985b7f-x86_64.chimeraCore)</sub> |
| [Uzem](https://github.com/ToolAssisted-run/chimera-core-uzem) | UZE | 2026-12-11 | <sub>[uzem-4843c087ba178d113f72dfad5abf295b8a2612cf-x86_64.chimeraCore](1.8.2Cores/uzem-4843c087ba178d113f72dfad5abf295b8a2612cf-x86_64.chimeraCore)</sub> |
| [VICE](https://github.com/ToolAssisted-run/chimera-core-vice) | C64 | 2026-12-12 | <sub>[vice-9879d5e486377290849725f7636a4730a6370e9a-x86_64.chimeraCore](1.8.2Cores/vice-9879d5e486377290849725f7636a4730a6370e9a-x86_64.chimeraCore)</sub> |
| [Virtual Jaguar](https://github.com/ToolAssisted-run/chimera-core-virtualjaguar) | JAG, JAGCD | 2026-12-11 | <sub>[virtualjaguar-cbb77329751297b347766afa190ade6cea6b55b4-x86_64.chimeraCore](1.8.2Cores/virtualjaguar-cbb77329751297b347766afa190ade6cea6b55b4-x86_64.chimeraCore)</sub> |
| [Vita3K](https://github.com/ToolAssisted-run/chimera-core-vita3k) | PSV | 2026-12-03 | <sub>[vita3k-fb59cbc63e9de4b52d2de9347d4c643ecf59364f-x86_64.chimeraCore](1.8.2Cores/vita3k-fb59cbc63e9de4b52d2de9347d4c643ecf59364f-x86_64.chimeraCore)</sub> |
| [MAME X68000](https://github.com/ToolAssisted-run/chimera-core-x68k) | X68000 | 2026-12-11 | <sub>[x68k-58643f993dda1ac74e40e59c8519f5bede31bfad-x86_64.chimeraCore](1.8.2Cores/x68k-58643f993dda1ac74e40e59c8519f5bede31bfad-x86_64.chimeraCore)</sub> |
| [XaviXEmu](https://github.com/ToolAssisted-run/chimera-core-xavixemu) | XAVIX | 2026-12-11 | <sub>[xavixemu-b56740afe8e8d8f273df767f4023b30a29327f6d-x86_64.chimeraCore](1.8.2Cores/xavixemu-b56740afe8e8d8f273df767f4023b30a29327f6d-x86_64.chimeraCore)</sub> |
| [xemu](https://github.com/ToolAssisted-run/chimera-core-xemu) | XBOX | 2026-12-09 | <sub>[xemu-e3b466bc2c60756fea2a23daae520493a7a62621-x86_64.chimeraCore](1.8.2Cores/xemu-e3b466bc2c60756fea2a23daae520493a7a62621-x86_64.chimeraCore)</sub> |
| [Xenia](https://github.com/ToolAssisted-run/chimera-core-xenia) | X360 | 2026-12-02 | <sub>[xenia-cd1f953db2d4a5694879ad7fba217a4af172a5f7-x86_64.chimeraCore](1.8.2Cores/xenia-cd1f953db2d4a5694879ad7fba217a4af172a5f7-x86_64.chimeraCore)</sub> |
| [Zeebx](https://github.com/ToolAssisted-run/chimera-core-zeebx) | ZEEBO | 2026-12-11 | <sub>[zeebx-2014f606a276a6677bd60c76ddd4ac77d07156fb-x86_64.chimeraCore](1.8.2Cores/zeebx-2014f606a276a6677bd60c76ddd4ac77d07156fb-x86_64.chimeraCore)</sub> |
| [ZEsarUX](https://github.com/ToolAssisted-run/chimera-core-zesarux) | ZXN | 2026-12-11 | <sub>[zesarux-58e748d31b6a58260e706b25679285ada8d44bee-x86_64.chimeraCore](1.8.2Cores/zesarux-58e748d31b6a58260e706b25679285ada8d44bee-x86_64.chimeraCore)</sub> |

## Checked

Every file's SHA-256 equals the digest GitHub recorded for its release asset.
Against the Chimera CSX 1.2.0 release, the package contract tests (26) pass on
all 55 packages of `1.0.0Cores`; in `1.2.0Cores` every package is read and
becomes a factory, and the only candidate the tests refuse is Mesen, which is
not in the set.

Against Chimera CSX 1.4.0, the 36 package and roster contract tests pass on the
61 files in `1.4.0Cores`, including Mesen's package, its factory and the
roster's system names. The two oversized packages are the same files that were
checked with `1.2.0Cores`.

Against Chimera CSX 1.4.1, on 2026-11-16, the 36 package and roster contract
tests pass on the 70 files present here: the 60 in `1.2.0Cores`, Mesen, and the
nine in `1.4.1Cores`. The two oversized packages are the same files checked
with `1.2.0Cores`, and the roster names all 72.

Against Chimera CSX 1.4.3 with the 74-row roster of the next release, on
2026-11-19, the package, roster, mnemonic, language-table and theme contract
tests pass 39 of 39 on the 72 files in the four folders, with none failed and
none skipped. Cemu and ScummVM are not part of that check: they are the files
checked with `1.2.0Cores` and stay out of it.

Against Chimera CSX 1.5.3 with the 77-row roster, on 2026-11-21, the four
contract classes pass 36 of 36 on the 75 files the index names, with none
failed and none skipped. Cemu and ScummVM are not part of that check either:
they are the same files checked with `1.2.0Cores`.

Against the Chimera CSX 1.5.0 release, on 2026-11-23, the package contract
tests pass 26 of 26 on the 74 packages published before 2026-11-20. The code
under test was the release's own `dll` folder and natives; the test program
came from the working tree, and no game was run.

Against the Chimera CSX 1.7.0 working tree with the change from issue 725 - a
package may take any BIOS of its size and name its dumps - on 2026-12-07, the
package and mnemonic contract tests pass 28 of 28 on the two files in
`1.7.1Cores`, with none failed and none skipped: both are read, both become a
factory, ares names its 30 systems and MAME Home Systems its nine, and every
BIOS dump a package declares is legible. The 75 files in the earlier folders
were not checked again, and neither were Cemu and ScummVM, the same files
checked with `1.2.0Cores`.

Against the Chimera CSX 1.8.1 release - the latest shipped when this set was
made - on 2026-12-12, the package and mnemonic contract tests pass 28 of 28
on all 82 packages, with none failed and none skipped. The code under test
was the release's own `dll` folder and natives; the test program came from
the working tree, and no game was run.

## Licenses

Each core is its own project under its own license and copyright. Every
package carries its licenses inside, under `licenses/` in the zip, including
the license of the emulator it builds and of the Chimera integration. This
repository only stores those published packages as they are.
