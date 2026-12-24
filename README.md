# Jet2: Jet Set Radio Future

![Online in 99th Street](docs/jet2.jpg)

Jet2 is a Jet Set Radio Future source port for Windows, macOS, Linux and Android, based on [Jet2Decomp](https://github.com/2Jet2Set/Jet2Decomp). It is not an emulator or a recompilation.

[Download the latest release](https://github.com/2Jet2Set/Jet2/releases). You need your own ISO.

https://github.com/user-attachments/assets/05224739-4bc6-4676-8ae0-cd2356d2ade7

*The original at 60 Hz (left), Jet2 at 480 Hz (right), 1/4 speed.*


## Features

- Game logic at up to 480 ticks a second, without interpolation or frame generation
- Online for 64 players: gang war, races, Tagger's Tag, cash and bets
- 8x MSAA, 400% supersampling
- Vulkan and Metal
- 20x object draw distance, any resolution, widescreen
- HD font, HUD and menus
- Your own music on the radio
- Works with every disc: USA, Europe, Japan and both Sega GT 2002 double packs


## Play

1. Download your system's archive from [Releases](https://github.com/2Jet2Set/Jet2/releases) and unpack it.
2. Open **launcher** (**Jet2** on a Mac) and give it your Jet Set Radio Future ISO.
3. Press **Play**.

**macOS:** the first time, open **System Settings > Privacy & Security** and press **Open Anyway** beside Jet2.

**Linux:** the `.AppImage` is one file: make it executable and open it. The game goes in `~/.local/share/Jet2`.

**Steam Deck:** run the launcher in Desktop Mode.

**Android:** install the release's `android.apk` and pick an ISO that is on the phone.


## Custom music

Put `.mp3`, `.flac` or `.wav` files in `mods/music`. **N** or a click of the right stick skips a song.


## Skins

**Mods > Skins** in the launcher, then paint over your character's pictures. Everyone online sees your skin.


## Character mods

Put character mods (from GameBanana or anywhere, zipped or not) in `mods/characters`. **Mods > Custom Characters** opens it. Everyone online sees them.

**Android:** **Mods > Custom Characters** picks the mod's file.

The [modding guide](https://github.com/2Jet2Set/Jet2/blob/main/docs/MODDING.md) covers skins, character mods, graffiti and what shows online.


## More than one device

**Link** in the launcher: **Get a Code** on the device that has your progress, type it on the other. Your saves and your online player are then the same on both.


## Online

**Online** on the title screen. **T** opens the chat.

- **/race** or **/race highway**: a race. **/tag**: a Tagger's Tag where you stand. **J** or **D-pad down** joins.
- **/bet AMOUNT** before an event starts (any amount you have), **/bet** to match. Best bettor takes the pot.
- Cash buys characters and graffiti.
- **Discord** shows your friends the stage you are in. **Join** on your profile brings a friend who is online to you, or to watch the event you are in.


## Reporting a problem

Send `jsrf.log` from beside the game. After a crash, send the `-crashed` log from the `logs` folder.


## 在本机编译 macOS 版

GitHub Actions 只出 Windows 和 Linux 的包（私有仓库拿不到 macOS runner），macOS 版在自己机器上编。

需要 Xcode 的命令行工具：

```sh
xcode-select --install      # 已经装过就跳过
```

然后在这个仓库（`src/Jet2`）里：

```sh
python3 build.py            # 第一次会下载 LLVM 等工具到 .local，几百 MB，之后复用
```

产物就在仓库根目录：

- `Jet2` — 游戏本体，`./Jet2` 启动
- `launcher` — 启动器

想打成可分发的 Release 包（`.app` + tar.gz，含 ad-hoc 签名）：

```sh
python3 tools/package.py macos      # 出 dist/Jet2-v<版本>-macos.tar.gz
```

跑之前把 `Jet2`（和 `launcher`）拷到 **`game/` 所在的同一层目录**，也就是平时放游戏资源（`game/`、`mods/`、`hd/`）的那一层，然后 `./Jet2`。

### 改中文字模后

字模 PNG 在 `hd/`，是**编译期**用 `#embed` 编进二进制的，所以改了图要重新 `build.py`。临时试字可以不编译：把 PNG 放到可执行文件旁边的 `hd/` 目录，游戏启动时会优先用磁盘上的那份（`textures.cpp` 的 `ScanHd`），文件名以贴图 hash 开头即可，如 `dec548745d15a0cc_font3.png`；`JSRF_HD=0` 可关掉这个覆盖。
