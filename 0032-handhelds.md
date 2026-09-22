# Handhelds - Portable-consoles
Портативки на Android и Linux-arm/aarch64 с эмуляторно cоcтавляющей
* GBAtemp: [Anbernic RG40XX H GBAtemp review](https://gbatemp.net/review/anbernic-rg40xx-h.2527/)
* 4PDA: 
  * [TG5040] [TrimUI Smart Pro](https://4pda.to/forum/index.php?showtopic=1080050)
  * [TG5050] [TrimUI Smart Pro S](https://4pda.to/forum/index.php?showtopic=1116247)
  * [H700] [Anbernic RG 28xx/34xx/35xx Plus/40xx/CubeXX](https://4pda.to/forum/index.php?showtopic=1079913)
* Grip&Play: 
  * [Гайд по Anbernic на Unisoc T820: RG476H, RG556, RG Cube, RG Slide, RG406H и RG406V](https://gripplay.ru/guides/gajd-anbernic-t820-2025-rg556-cube-slide-406h-406v/)
  * [Trimui Smart Pro: полный гайд по настройке](https://gripplay.ru/guides/trimui-smart-pro-guide-ultimate/)
* Retro Game Corps: 
  * [Anbernic RG35XX Family Starter Guide](https://retrogamecorps.com/2024/06/07/anbernic-rg35xx-family-starter-guide/)
  * [Pico-8 on Retro Handheld Devices](https://retrogamecorps.com/2020/11/12/guide-pico-8-on-retro-handhelds/)
  * [PortMaster Starter Guide](https://retrogamecorps.com/2024/07/12/portmaster-starter-guide/)
  * [Shovel Knight: Treasure Trove on Retro Handheld Devices](https://retrogamecorps.com/2021/05/09/shovel-knight-treasure-trove-on-retro-handheld-devices/)
* microSD:
  * [Руководство по классам скорости для карт памяти SD и microSD](https://www.kingston.com/ru/blog/personal-storage/memory-card-speed-classes)
  * [Классы скорости карт памяти — как разобраться и что брать](https://club.dns-shop.ru/blog/t-127-kartyi-pamyati/59683-klassyi-skorosti-kart-pamyati-kak-razobratsya-i-chto-brat/)
  * [Как определить поддельную Micro SD карту?](https://www.tp-link.com/kz/support/faq/2592/)
  * [Samsung Pro Plus VS Pro Ultimate – The Results SHOCKED Me! 😱🔥](https://www.youtube.com/watch?v=a_EH0SMUmsQ) at [STH - Ready For Tech](https://www.youtube.com/@STHReadyForTech)

## PortMaster
* [Ports Collection for Onion](https://github.com/OnionUI/Ports-Collection)


## Handhelds/Trimui-notes

Knulli TrimUI Brick - [ZramSwap doesn't activate: zram kernel module missing on Knulli TrimUI Brick (a133 build)](https://github.com/knulli-cfw/distribution/issues/410)
> * The TrimUI BSP kernel doesn't have zramswap enabled. If you can convince TrimUI to release their kernel sources, this could be fixed, but otherwise it's unfixable.

[Portmaster on Crossmix](https://github.com/cizia64/CrossMix-OS/wiki/PortMaster#portmaster-on-crossmix-user-guide)
> * Ports running on 32bit that are incompatible are automatically filtered out.

[SoR Remake on the TSP?](https://www.reddit.com/r/trimui/comments/1lrtdcs/sor_remake_on_the_tsp/)
> * SoRR is NOT compatible with Trimui Devices

[32bit support for Portmaster?](https://www.reddit.com/r/trimui/comments/1h7jn6f/will_crossmix_os_ever_get_32bit_support_for/)
> * aarch32 GPU driver blobs have not been released by AllWinner for the A133

[no trim ui warning for dead cells](https://github.com/PortsMaster/PortMaster-New/commit/4fa87bda990e3f512805f1b990ffc93bd048dadc)
> * `# Block unsupported operating systems`
> * `This Operating System is not supported by PortMaster.  Please install either Knulli or muOS.`


## PortMaster

[add a warning for trimui based OSes](https://github.com/PortsMaster/PortMaster-GUI/commit/0dcac7a85f5771ae057d5bca36257b2d6561d559)
> * Check if running on an unsupported firmware (e.g. TrimUI OS)."
> * This firmware is not supported by PortMaster and many ports will not work correctly.
> * a supported firmware such as *muOS* or *KNULLI*

[Streets of Rage Remake on the RG40XXV?](https://www.reddit.com/r/SBCGaming/comments/1ffv8t6/streets_of_rage_remake_on_the_rg40xxv/)
> * Knulli doesn’t have as good of Portmaster compatibility as muOS


## Anbernic H700 StockOS 64-bit 
* [Linux firmware](https://win.anbernic.com/download/434.html)
* [Anbernic system update links](https://anbernic.com/pages/ambernic-system-update-links-for-various-models)

## Anbernic H700 StockOS 64-bit MOD
* [Anbernic H700 Stock OS Modification](https://github.com/cbepx-me/Anbernic-H700-RG-xx-StockOS-Modification) by cbepx-me
* [PortMaster for Anbernic H700 StockOS MOD](https://github.com/kai4man/PortMaster-for-StockOS-MOD) by kai4man
* [Deixe seu Anbernic MUITO melhor com Stock OS Mod (Toda a linha RG XX)](https://www.youtube.com/watch?v=aNcUcr-b_Kw) at [Que Fita É Essa?](https://www.youtube.com/@quefitaeessa)


## ROCKNIX-notes
* [devices](https://rocknix.org/devices/anbernic/rg40xx-h/) | [distribution](https://github.com/ROCKNIX/distribution/releases) | [distribution-nightly](https://github.com/ROCKNIX/distribution-nightly/releases)
* [H700 LPDDR3 build](https://github.com/loki666/ROCKNIX/releases) by loki666/ROCKNIX

## KNULLI-notes
* [Wiki](https://knulli.org/) | [distribution](https://github.com/knulli-cfw/distribution/releases) | [knulli-linux](https://github.com/knulli-cfw/knulli-linux)
* [How to Set Up a Swap File on KNULLI Firmware (Anbernic RG28xx / RG35xx Plus | H | 2024 | SP)](https://whirlchain.com/installing-a-swap-file-swap-on-knulli-firmware-for-anbernic-rg28xx-rg35xx-plus-h-2024-sp/)

## MuOS-notes
* MustardOS (muOS): [Releases](https://muos.dev/release) | [PortMaster](https://muos.dev/installation/portmaster)
* GitHub:
  * MustardOS/internal: [folder.json](https://github.com/MustardOS/internal/blob/main/share/info/name/folder.json)
  * MustardOS/extra: [global.ini](https://github.com/MustardOS/extra/tree/main/system/base)
* [“Modern” and “Retro” control schemes not working in Ports](https://community.muos.dev/t/modern-and-retro-control-schemes-not-working-in-ports/1393)
* [Portmaster: Comes pre-installed on muOS](https://community.muos.dev/t/muos-quick-start-guide/479)
* [Difference between using Swapfile or ZRAM](https://community.muos.dev/t/difference-between-using-swapfile-or-zram/315)
* [Why didn’t my game save?](https://community.muos.dev/t/why-didnt-my-game-save/343)
  * [Having an issueRetroArch Keeps Resetting To Default Settings When Device Is Powered Off](https://community.muos.dev/t/retroarch-keeps-resetting-to-default-settings-when-device-is-powered-off/797/1)

## YouTube-RU
* [GAMING CLUB](https://www.youtube.com/@gamefunclub/videos) | [GAMING CLUB LIVE](https://www.youtube.com/@gamefunclublife/playlists)
* [RetroGG](https://www.youtube.com/@retrogmng/videos)
* [Anbernic RG40XX H / Самый Оптимальный Анберник](https://www.youtube.com/watch?v=9LWAN6ug_CI) at [Бен](https://www.youtube.com/@edjka_ben)
* [Trimui Smart Pro](https://www.youtube.com/playlist?list=PLkUhJ1PV2gxtjE7i8pbKoBy94DhsVc3s_) at [Yaranga Plus](https://www.youtube.com/@Yarangaplus)
* [Я потратил 200.000 рублей на китайские портативки с эмуляторами](https://www.youtube.com/watch?v=0xsfPgN1r0Q) at [Restart](https://www.youtube.com/@RestartVG) + [Илья Геймер](https://www.youtube.com/@ilya_gaymer/videos)
* [Прошивка Anbernic RG40xxH на knulli](https://www.youtube.com/watch?v=CVt49cAQhAU) at [SEGA на водянке](https://www.youtube.com/@Lexussgamer)
* [lifeofmisha](https://www.youtube.com/@lifeofmisha_yt)
  * [Trimui Brick: (почти) монолитный кирпичик! Подробный обзор](https://www.youtube.com/watch?v=WAcZWFk0r4g)
  * [Trimui Smart Pro: моя последняя китайская портативка? Подробный обзор](https://www.youtube.com/watch?v=jh3dhxhcl3U)
  * [Trimui Smart Pro S: крутейший апдейт! Подробный обзор](https://www.youtube.com/watch?v=X7uFC8vwKkI)
* [Lamer PRO](https://www.youtube.com/@LamerPRO_YouTube)
  * [BattleXP G350 - установка ArkOS и Portmaster.](https://www.youtube.com/watch?v=sXhpt0W3Q1Q)
  * [R36s как дела с PSP? (тестирование в играх)](https://www.youtube.com/watch?v=dl8-3GCzW7c)
  * Anbernic-RG40XX-H:
    * [Anbernic rg40xxH - большой обзор](https://www.youtube.com/watch?v=Zd_3xH_Tjvg)
    * [Anbernic RG40xxH - тестируем Half Life / Serious Sam / Doom 3](https://www.youtube.com/watch?v=lwTC1ZTqKcA)
  * Anbernic-RG35XX-H:
    * [Anbernic RG35xx H / популярная горизонталка](https://www.youtube.com/watch?v=pxFuq1KHdH4)
    * [Anbernic rg35xxH - тестируем Half Life / Doom 3 / Quake](https://www.youtube.com/watch?v=_PN6g5VMk6I)
    * [Anbernic rg35xxH - функция Moonlight](https://www.youtube.com/watch?v=bDwewrvrUy4)
* [March Play](https://www.youtube.com/@MarchPlay/videos)
  * [Anbernic RG35XX H - Обзор muOS 11 Beans - Минимализм, скорость и Portmaster](https://www.youtube.com/watch?v=2f-93cUbydI)
  * [Anbernic RG35XX H - Тест игр с Portmaster на muOS 11 Beans](https://www.youtube.com/watch?v=2f-93cUbydI)
  * [Anbernic RG35XX H - Обзор обновления стоковой прошивки. Теперь с Portmaster и 64bit](https://www.youtube.com/watch?v=_aJlddK6D1Q)

## YouTube-EN
* [Ranking the Anbernic RG*XX Budget Handhelds](https://www.youtube.com/watch?v=4_zMdyCjKu4) at [Retro Game Corps](https://www.youtube.com/@RetroGameCorps/videos)
* [The BEST Horizontal Handhelds of 2024](https://www.youtube.com/watch?v=wf_lKPKg3DM) + [2025](https://www.youtube.com/watch?v=AQorbQ46cQU) at [VladNerd](https://www.youtube.com/@VladNerd)
* [Portmaser is an amazing tool](https://www.youtube.com/watch?v=eGLF5XKwkw4) at [Zealous Chuck](https://www.youtube.com/@ZealousChuck)
* [ROCKNIX PortMaster ARM RK3588 Half-Life and Lugaru](https://www.youtube.com/watch?v=UCpTJqWotWg) at [LivingLinux](https://www.youtube.com/@LivingLinux)
* [Rocknix installation guide Anbernic RG40XXH V RG35XXH I H700 Handhelds in 2025](https://www.youtube.com/watch?v=XsfKafmGic8) at [Retro Jacek](https://www.youtube.com/@RetroJacek)
* [Trimui Brick NextUI Setup Guide with Paks Dreamcast,N64,NDS,PSP My Ultimate Build](https://www.youtube.com/watch?v=TDPLhUKIgZE) at [Beyond the Emulator](https://www.youtube.com/@beyondtheemulator)
* [GammaOS Next on Anbernic RG406V: Installation Guide [OUTDATED]](https://www.youtube.com/watch?v=t1NIcY_LKMg) at [RetroDroid Gaming](https://www.youtube.com/@retrodroidgaming)
* Android:
  * [Mangmi Air X vs AYANEO Pocket Air Mini ❗️ WHICH $100 HANDHELD SHOULD YOU BUY?](https://www.youtube.com/watch?v=U9u9hiFRCZY) at [Alex Blogoodf](https://www.youtube.com/@Blogoodf)