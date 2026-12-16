<p align="center">
  <img src="imagenes/cabecera.jpg" alt="HK:MP - Hong Kong Multiplayer" width="100%">
</p>

<h1 align="center">HK:MP — Hong Kong Multiplayer</h1>

<p align="center">
  <b>Online multiplayer for <i>Sleeping Dogs: Definitive Edition</i>, in the spirit of SA-MP.</b><br>
  Join a server, meet your friends on the streets of Hong Kong, fight them hand to hand, drive, and host your own server with Lua game modes.
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/BetterCallCoyote/HKMP?label=download&style=for-the-badge&color=c80609" alt="Download"></a>
  <img src="https://img.shields.io/badge/status-alpha-orange?style=for-the-badge" alt="Alpha">
  <img src="https://img.shields.io/badge/game-Sleeping%20Dogs%20DE%20(GOG)-222?style=for-the-badge" alt="Sleeping Dogs DE (GOG)">
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078d6?style=for-the-badge" alt="Windows">
  <img src="https://img.shields.io/badge/price-free-2ea44f?style=for-the-badge" alt="Free">
</p>

<p align="center">
  🇬🇧 <b>English</b> · 🇪🇸 <a href="README.es.md">Español</a>
</p>

<p align="center">
  <a href="#-features">Features</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-install--play">Install</a> ·
  <a href="#-host-a-server">Host a server</a> ·
  <a href="#-lua-scripting">Lua</a> ·
  <a href="#-roadmap">Roadmap</a> ·
  <a href="#-faq">FAQ</a>
</p>

---

> [!WARNING]
> **Alpha.** HK:MP is an early build made by one person. Expect bugs, and please [report them](../../issues/new/choose) — every report helps.

## ✨ Features

### 🖥️ A real launcher
- **Server browser** with **Internet**, **Favorites**, **LAN**, **History** and **direct connect** by IP — with players, ping, game mode, tags and description of each server.
- **Search and filters** (with players, not full, no password, my version) and sortable columns.
- **One-click install** on top of your game: it finds Sleeping Dogs by itself, checks your game version is compatible (if it isn't, nothing is touched) and creates an **HKMP** shortcut on your desktop.
- **Create a server** from the launcher with just a name and an optional password — the address for your friends appears with a *Copy* button.
- **Room** tab with the server chat and who is in the game (green = playing, amber = in menus, red = no game).
- **Your story save is never touched**: HK:MP runs its own copy of the game, saves separately and backs up your story save before every *PLAY*. One-click uninstall.
- **English and Spanish**, and an in-game **loading screen** with the server name.

### 👊 In the game
- **See other players** walk, jog, run and sprint through the city.
- **Hand-to-hand combat between players**, synced: punches, strong attacks and kicks land on both screens.
- **Health, death and respawn**, with killer and reason sent to the game mode.
- **In-game chat**, **name tags with health bars**, **player colors** and a **scoreboard**.
- **Server vehicles** you can drive, with health, explosions and respawn. In `freeroam`, `/coche <model>` puts you behind the wheel and **G** gets you in as a passenger.
- **Skins** (70+ characters), **map icons**, **pickups** (money, health, real game objects), **game texts** and **dialogs**.
- **Clean city** on servers by default: no story pedestrians, traffic or map icons getting in the way (each server can turn them back on).
- `/q` or `/quit` to leave instantly.

### 🧩 A platform, like SA-MP
- **Dedicated server** that anyone can host, with a ready-to-play **`freeroam`** mode out of the box.
- **Lua scripting with SA-MP names**: `OnPlayerConnect`, `OnPlayerSpawn`, `OnPlayerDeath`, `OnPlayerCommand`, `SetPlayerSkin`, `CreateVehicle`, `PutPlayerInVehicle`, `AddPlayerClass`, `SetSpawnInfo`, `ShowPlayerDialog`, `GameTextForPlayer`, `CreatePickup`, virtual worlds and more.
- **Docs, examples and VS Code autocomplete** included (`include\` folder), plus a Lua compiler to ship your game mode as a `.hkm` file.
- **Server configuration** in `server.cfg` and **RCON** commands (kick, ban, say, gmx…), with an anti-cheat and anti-flood.

## 📸 Screenshots

<p align="center">
  <img src="imagenes/loading-screen.png" alt="Loading screen" width="85%"><br>
  <sub>The loading screen when you join a server.</sub>
</p>

<table>
  <tr>
    <td><img src="imagenes/launcher-en.png" alt="Server browser"></td>
    <td><img src="imagenes/create-server-en.png" alt="Create a server"></td>
  </tr>
  <tr>
    <td align="center"><sub>Server browser (sample data)</sub></td>
    <td align="center"><sub>Create your own server in two clicks</sub></td>
  </tr>
</table>

## 🚀 Install & play

**You need:** *Sleeping Dogs: Definitive Edition* (**GOG** version) on Windows 10 or 11. HK:MP ships **no game files** — you need your own copy.

1. Download **`HKMP-x.y.z.zip`** from [**Releases**](../../releases/latest) and **extract all of it** (right click → *Extract all*).
2. Close Sleeping Dogs if it is running.
3. Open **`HKMP\HKMP-Launcher.exe`**, type your name and press **PLAY**.
4. The first time, it offers to install HK:MP into your game. From then on, use the **HKMP** desktop shortcut.

**Playing with friends:** one player opens *Create server* and shares the address; the others add it under *Direct connect* (or see it under *LAN* if you use [Radmin VPN](https://www.radmin-vpn.com/), free) and double-click it. Everyone must use the **same HK:MP version**.

> [!NOTE]
> The programs are not code-signed yet, so Windows may show **"Windows protected your PC"**. Click **More info → Run anyway**. Only download HK:MP from this page.

**Uninstall:** gear button in the launcher → *Uninstall HK:MP from this game*. Your game and story save stay exactly as they were.

## 🌐 Host a server

Just want to play with friends? Use **Create server** in the launcher: one click, no setup.

For an **always-on dedicated server** (like `samp-server.exe`), grab the **server package**: **`HKMP-Server-x.y.z.zip`** from [**Releases**](../../releases/latest). It is small (~0.5 MB) and **does not need the game** — any Windows 10/11 PC will do.

1. Extract it and edit **`server.cfg`**: name, port, max players, password, RCON password, game mode, welcome message, tags and description.
2. Run **`HKMP-Server.exe`**. It starts with the **`freeroam`** mode and shows the addresses players can connect to.
3. To be reachable from the internet, open port **7777 (TCP and UDP)** on your router (or set `upnp 1` in `server.cfg`), or play over Radmin VPN.
4. Want your server on the launcher's **Internet** list? Make sure someone outside your home can join, then open an [**Add my server**](../../issues/new/choose) issue.

| File / folder | What it is |
|---|---|
| `HKMP-Server.exe` | The dedicated server (console with RCON commands: `players`, `kick`, `ban`, `say`, `gmx`, `cmdlist`…) |
| `server.cfg` | All the options: max players, password, time, weather, traffic, view distance, damage, respawn… |
| `gamemodes\` | `freeroam` (default) and a `roleplay` example, as `.lua` source and compiled `.hkm` |
| `include\` | Docs, ID tables (skins, vehicles, weapons, icons, pickups) and VS Code autocomplete |
| `hkmp-compiler.exe` | Compiles your `.lua` game mode into a `.hkm` file |

Read `LEEME-SERVIDOR.txt` inside the package for every option.

## 🧠 Lua scripting

If you have written a SA-MP game mode, you already know how this works:

```lua
-- gamemodes/mymode.lua
function OnPlayerConnect(playerid)
    SendClientMessage(playerid, 0xE8B84A, "Welcome to Hong Kong, " .. GetPlayerName(playerid) .. "!")
end

function OnPlayerSpawn(playerid)
    SetPlayerSkin(playerid, 29)
    GameTextForPlayer(playerid, "~w~Welcome to ~r~Hong Kong", 3000, 1)
end

function OnPlayerCommand(playerid, cmd, args)
    if cmd == "pos" then
        local x, y, z = GetPlayerPos(playerid)
        SendClientMessage(playerid, 0xFFFFFF, string.format("You are at %.1f, %.1f, %.1f", x, y, z))
        return true
    end
end
```

Start with `include\primer_gamemode.md`, the function list in `include\funciones.md` and the SA-MP → HK:MP guide in `include\de_samp_a_hkmp.md` (docs are in Spanish for now; function names are the SA-MP ones).

## 🗺️ Roadmap

| Status | What |
|:---:|---|
| ✅ | Launcher, installer, server browser, LAN, favorites, history, create server |
| ✅ | Player sync: walking, running and **hand-to-hand combat** |
| ✅ | Health, death, respawn, chat, name tags, colors, scoreboard |
| ✅ | Server vehicles (drive, health, explosion, respawn), skins, map icons, pickups |
| ✅ | Lua scripting with SA-MP names, docs and examples, `freeroam` mode |
| 🔜 | **Public server list** on the *Internet* tab (next update) |
| 🔜 | **Weapons**: give/take weapons and see other players' weapons (working in development) |
| 🔜 | **Animated car entry** with **G** |
| 🛠️ | Melee weapon hits synced (bats, knives…) |
| 🛠️ | **Firearms** with synced shots, damage and ammo |
| 🛠️ | Car-to-car collisions between players · seeing players further than ~25 m |
| 💭 | Self-registering master server · signed auto-updater · Steam support · code-signed programs |
| 💭 | Interiors, checkpoints, 3D texts, textdraws, key events |

<sub>✅ done · 🔜 next · 🛠️ in progress / planned · 💭 later. No dates: it is ready when it works well.</sub>

## ❓ FAQ

<details>
<summary><b>Will it break my game or my story save?</b></summary>

No. HK:MP adds its own copy of the game (`HKMP.exe`) and an `HKMP` folder next to it, and saves separately. Your `sdhdship.exe` and your story save are never modified, and the launcher backs up your save before every *PLAY*. Uninstalling removes only HK:MP's files.
</details>

<details>
<summary><b>Does it work with the Steam version?</b></summary>

Support is prepared but **untested** on a real Steam install. For now, the GOG version is the one that is known to work. If you try it on Steam, please tell us how it went in an issue.
</details>

<details>
<summary><b>Windows Defender / SmartScreen warns me. Is it a virus?</b></summary>

The programs are simply not code-signed (a certificate costs money), so Windows does not recognize them yet. HK:MP only ever touches the files listed above. Only download it from this page.
</details>

<details>
<summary><b>How do I play with friends over the internet?</b></summary>

Either the host opens port 7777 (TCP and UDP) on their router, or everyone joins the same network in [Radmin VPN](https://www.radmin-vpn.com/) (free) and uses the *LAN* tab.
</details>

<details>
<summary><b>Is the source code available?</b></summary>

Not at the moment. HK:MP is free to download and play, and your Lua game modes are yours.
</details>

## 🙏 Credits

- Inspired by the legendary **SA-MP** community.

## ⚖️ Legal

HK:MP is a free, **unofficial** fan project. It is not affiliated with or endorsed by Square Enix or United Front Games. *Sleeping Dogs* is a trademark of its respective owners. HK:MP **ships no game files**. See [LICENSE](LICENSE).

<p align="center"><sub>Made with ❤️ for the Sleeping Dogs community · 香港</sub></p>
