# [Engine] Solarus
[![](https://raw.githubusercontent.com/solarus-games/solarus/dev/images/solarus_logo.png)](https://github.com/solarus-games/solarus)

_Solarus_ - открытый игровой движок для ARPG (Action-RPG) и Zelda-подобных, написанный на C++ и свободно распространяемый под GPL-лицензией. Может быть использован для создания самих игр при помощи инструмента Solarus Quest Editor. В набор включен редактор карт и Lua-скриптов, менеджер тайлов, звуков и прочих элементов. С помощью этого инструмента уже сделаны и доступны в сети на официальных сайтах и сайте http://www.solarus-games.org/ такие игры, как 
* Zelda Mystery Of Solarus DX,
* Zelda Mystery Of Solarus XD,
* Zelda Return Of The Hylian Solarus Edition.

Все части Solarus распространяются под лицензиями GPLv3, и CC (-BY-SA) для медиафайлов игры-примера.
* **Сайт**: http://www.solarus-games.org/
* **Репозиторий** кода движка: https://github.com/solarus-games/solarus
* [Zelda Mystery of Solarus DX Walkthrough](https://www.youtube.com/playlist?list=PLzJ4jb-Y0ufyvGrqfDpotZHUvZrcswjGR) [ChristophoZS]

[![](https://s20.postimg.cc/qhfqb0r95/screen_161029_205000.png)](https://postimg.org/image/qhfqb0r95/)
[![](https://s20.postimg.cc/uf300fe2h/screen_161029_205751.png)](https://postimg.org/image/uf300fe2h/)
[![](https://s20.postimg.cc/3vaeyadix/screen_161029_210114.png)](https://postimg.org/image/3vaeyadix/)<-zsdx_1.11.0

**Установка**:
* В различных дистрибутивах http://www.solarus-games.org/engine/download/
* *Slackware*-[14.2_SBo](https://slackbuilds.org/result/?search=solarus&sv=14.2):
```
# sbopkg -Bki "luajit libmodplug physfs solarus "
# sbopkg -Bki "zelda-roth-se zsdx zsxd solarus-quest-editor" 
```