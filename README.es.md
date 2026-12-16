<p align="center">
  <img src="imagenes/cabecera.jpg" alt="HK:MP - Hong Kong Multiplayer" width="100%">
</p>

<h1 align="center">HK:MP — Hong Kong Multiplayer</h1>

<p align="center">
  <b>Multijugador en línea para <i>Sleeping Dogs: Definitive Edition</i>, al estilo de SA-MP.</b><br>
  Entra en un servidor, encuéntrate con tus amigos por las calles de Hong Kong, pelea cuerpo a cuerpo, conduce y monta tu propio servidor con modos de juego en Lua.
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/BetterCallCoyote/HKMP?label=descargar&style=for-the-badge&color=c80609" alt="Descargar"></a>
  <img src="https://img.shields.io/badge/estado-alfa-orange?style=for-the-badge" alt="Alfa">
  <img src="https://img.shields.io/badge/juego-Sleeping%20Dogs%20DE%20(GOG)-222?style=for-the-badge" alt="Sleeping Dogs DE (GOG)">
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078d6?style=for-the-badge" alt="Windows">
  <img src="https://img.shields.io/badge/precio-gratis-2ea44f?style=for-the-badge" alt="Gratis">
</p>

<p align="center">
  🇬🇧 <a href="README.md">English</a> · 🇪🇸 <b>Español</b>
</p>

<p align="center">
  <a href="#-qué-trae">Qué trae</a> ·
  <a href="#-capturas">Capturas</a> ·
  <a href="#-instalar-y-jugar">Instalar</a> ·
  <a href="#-montar-un-servidor">Servidor</a> ·
  <a href="#-programar-en-lua">Lua</a> ·
  <a href="#-próximas-versiones">Próximas versiones</a> ·
  <a href="#-preguntas-frecuentes">Preguntas</a>
</p>

---

> [!WARNING]
> **Versión alfa.** HK:MP es una versión temprana hecha por una sola persona. Puede tener fallos: [cuéntanoslos](../../issues/new/choose), cada aviso ayuda.

## ✨ Qué trae

### 🖥️ Un launcher de verdad
- **Lista de servidores** con **Internet**, **Favoritos**, **Red local**, **Historial** y **conexión directa** por IP: jugadores, ping, modo de juego, etiquetas y descripción de cada servidor.
- **Buscador y filtros** (con gente, no llenos, sin contraseña, mi versión) y columnas para ordenar.
- **Instalación con un clic** sobre tu juego: encuentra Sleeping Dogs solo, comprueba que tu versión es compatible (si no lo es, no toca nada) y crea el acceso directo **HKMP** en el escritorio.
- **Crea tu servidor** desde el panel solo con un nombre y, si quieres, una contraseña: la dirección para tus amigos sale con un botón *Copiar*.
- Pestaña **Sala** con el chat del servidor y quién está jugando (verde = en partida, ámbar = en el menú, rojo = sin juego).
- **Tu partida de la historia no se toca**: HK:MP usa su propia copia del juego, guarda aparte y copia tu partida antes de cada *JUGAR*. Se desinstala con un clic.
- **En español y en inglés**, con **pantalla de carga** propia que muestra el nombre del servidor.

### 👊 Dentro del juego
- **Ves a los demás jugadores** andar, trotar, correr y esprintar por la ciudad.
- **Pelea cuerpo a cuerpo entre jugadores**, sincronizada: puñetazos, golpes fuertes y patadas llegan en las dos pantallas.
- **Vida, muerte y reaparición**, con quién te tumbó y cómo, para el modo de juego.
- **Chat en el juego**, **nombres con barra de vida**, **colores de jugador** y **tabla de jugadores**.
- **Coches del servidor** que se conducen, con vida, explosión y reaparición. En `freeroam`, `/coche <modelo>` te sienta al volante y con **G** subes de pasajero.
- **Skins** (más de 70 personajes), **iconos en el mapa**, **pickups** (dinero, vida, objetos de verdad del juego), **textos en pantalla** y **diálogos**.
- **Ciudad limpia** en los servidores: sin peatones, tráfico ni iconos de la historia molestando (cada servidor puede volver a ponerlos).
- `/q` o `/quit` para salir al instante.

### 🧩 Una plataforma, como SA-MP
- **Servidor dedicado** que cualquiera puede alojar, con el modo **`freeroam`** listo para jugar.
- **Scripts en Lua con los nombres de SA-MP**: `OnPlayerConnect`, `OnPlayerSpawn`, `OnPlayerDeath`, `OnPlayerCommand`, `SetPlayerSkin`, `CreateVehicle`, `PutPlayerInVehicle`, `AddPlayerClass`, `SetSpawnInfo`, `ShowPlayerDialog`, `GameTextForPlayer`, `CreatePickup`, mundos virtuales y más.
- **Documentación, ejemplos y autocompletado para VS Code** (carpeta `include\`), y un compilador de Lua para repartir tu modo como archivo `.hkm`.
- **Configuración** en `server.cfg` y comandos **RCON** (kick, ban, say, gmx…), con anticheat y antiflood.

## 📸 Capturas

<p align="center">
  <img src="imagenes/loading-screen-es.png" alt="Pantalla de carga" width="85%"><br>
  <sub>La pantalla de carga al entrar en un servidor.</sub>
</p>

<table>
  <tr>
    <td><img src="imagenes/launcher-es.png" alt="Lista de servidores"></td>
    <td><img src="imagenes/create-server-es.png" alt="Crear servidor"></td>
  </tr>
  <tr>
    <td align="center"><sub>Lista de servidores (datos de ejemplo)</sub></td>
    <td align="center"><sub>Crea tu servidor en dos clics</sub></td>
  </tr>
</table>

## 🚀 Instalar y jugar

**Necesitas:** *Sleeping Dogs: Definitive Edition* (versión de **GOG**) en Windows 10 u 11. HK:MP **no lleva archivos del juego**: necesitas tu propia copia.

1. Descarga **`HKMP-x.y.z.zip`** de [**Releases**](../../releases/latest) y **descomprímelo entero** (clic derecho → *Extraer todo*).
2. Cierra Sleeping Dogs si está abierto.
3. Abre **`HKMP\HKMP-Launcher.exe`**, escribe tu nombre y pulsa **JUGAR**.
4. La primera vez te ofrece instalar HK:MP en tu juego. Desde entonces, usa el acceso directo **HKMP** del escritorio.

**Con amigos:** uno abre *Crear servidor* y pasa la dirección; los demás la añaden en *Conexión directa* (o la ven en *Red local* si usáis [Radmin VPN](https://www.radmin-vpn.com/), gratis) y entran con doble clic. Todos tenéis que usar la **misma versión** de HK:MP.

> [!NOTE]
> Los programas aún no están firmados, así que Windows puede avisar **«Windows protegió su PC»**. Pulsa **Más información → Ejecutar de todas formas**. Descarga HK:MP solo desde esta página.

**Desinstalar:** botón del engranaje en el panel → *Desinstalar HK:MP de este juego*. Tu juego y tu partida quedan exactamente como estaban.

## 🌐 Montar un servidor

¿Solo quieres jugar con amigos? Usa **Crear servidor** en el panel: un clic y listo.

Para un **servidor dedicado siempre encendido** (como `samp-server.exe`), baja el **paquete del servidor**: **`HKMP-Server-x.y.z.zip`** en [**Releases**](../../releases/latest). Ocupa poco (~0,5 MB) y **no necesita el juego**: vale cualquier PC con Windows 10/11.

1. Descomprímelo y edita **`server.cfg`**: nombre, puerto, jugadores máximos, contraseña, contraseña de RCON, modo de juego, mensaje de bienvenida, etiquetas y descripción.
2. Abre **`HKMP-Server.exe`**. Arranca con el modo **`freeroam`** y te dice las direcciones a las que se pueden conectar.
3. Para que se pueda entrar desde internet, abre el puerto **7777 (TCP y UDP)** en tu router (o pon `upnp 1` en `server.cfg`), o jugad por Radmin VPN.
4. ¿Quieres salir en la pestaña **Internet** del panel? Comprueba que alguien de fuera de tu casa puede entrar y abre un issue [**Añadir mi servidor**](../../issues/new/choose).

| Archivo / carpeta | Qué es |
|---|---|
| `HKMP-Server.exe` | El servidor dedicado (consola con comandos RCON: `players`, `kick`, `ban`, `say`, `gmx`, `cmdlist`…) |
| `server.cfg` | Todas las opciones: jugadores, contraseña, hora, clima, tráfico, distancia de visión, daño, reaparición… |
| `gamemodes\` | `freeroam` (por defecto) y un ejemplo de `roleplay`, en `.lua` y compilados en `.hkm` |
| `include\` | Documentación, tablas de ids (skins, coches, armas, iconos, pickups) y autocompletado para VS Code |
| `hkmp-compiler.exe` | Compila tu modo `.lua` en un archivo `.hkm` |

En `LEEME-SERVIDOR.txt`, dentro del paquete, está cada opción.

## 🧠 Programar en Lua

Si has hecho un modo de juego de SA-MP, ya sabes cómo va:

```lua
-- gamemodes/mimodo.lua
function OnPlayerConnect(playerid)
    SendClientMessage(playerid, 0xE8B84A, "Bienvenido a Hong Kong, " .. GetPlayerName(playerid) .. "!")
end

function OnPlayerSpawn(playerid)
    SetPlayerSkin(playerid, 29)
    GameTextForPlayer(playerid, "~w~Bienvenido a ~r~Hong Kong", 3000, 1)
end

function OnPlayerCommand(playerid, cmd, args)
    if cmd == "pos" then
        local x, y, z = GetPlayerPos(playerid)
        SendClientMessage(playerid, 0xFFFFFF, string.format("Estás en %.1f, %.1f, %.1f", x, y, z))
        return true
    end
end
```

Empieza por `include\primer_gamemode.md`, la lista de funciones de `include\funciones.md` y la guía `include\de_samp_a_hkmp.md`.

## 🗺️ Próximas versiones

| Estado | Qué |
|:---:|---|
| ✅ | Launcher, instalador, lista de servidores, red local, favoritos, historial, crear servidor |
| ✅ | Jugadores sincronizados: andar, correr y **pelea cuerpo a cuerpo** |
| ✅ | Vida, muerte, reaparición, chat, nombres, colores, tabla de jugadores |
| ✅ | Coches del servidor (conducir, vida, explosión, reaparición), skins, iconos, pickups |
| ✅ | Lua con nombres de SA-MP, documentación y ejemplos, modo `freeroam` |
| 🔜 | **Lista pública de servidores** en la pestaña *Internet* (próxima actualización) |
| 🔜 | **Armas**: dar y quitar armas y ver las de los demás (ya funciona en desarrollo) |
| 🔜 | **Subir al coche con animación** pulsando **G** |
| 🛠️ | Golpes con armas cuerpo a cuerpo sincronizados (bates, cuchillos…) |
| 🛠️ | **Armas de fuego** con disparos, daño y munición sincronizados |
| 🛠️ | Choques entre coches de dos jugadores · ver a los demás a más de ~25 m |
| 💭 | Servidor maestro donde los servidores se apuntan solos · actualizador firmado · Steam · programas firmados |
| 💭 | Interiores, checkpoints, textos 3D, textdraws, eventos de teclas |

<sub>✅ hecho · 🔜 lo siguiente · 🛠️ en marcha / planeado · 💭 más adelante. Sin fechas: sale cuando funciona bien.</sub>

## ❓ Preguntas frecuentes

<details>
<summary><b>¿Me puede estropear el juego o la partida?</b></summary>

No. HK:MP añade su propia copia del juego (`HKMP.exe`) y una carpeta `HKMP`, y guarda aparte. Tu `sdhdship.exe` y tu partida de la historia no se modifican nunca, y el panel copia tu partida antes de cada *JUGAR*. Al desinstalar solo se borran los archivos de HK:MP.
</details>

<details>
<summary><b>¿Funciona con la versión de Steam?</b></summary>

Está preparada pero **sin probar** en un Steam de verdad. De momento, la que se sabe que funciona es la de GOG. Si lo pruebas en Steam, cuéntanos en un issue cómo fue.
</details>

<details>
<summary><b>Windows Defender / SmartScreen me avisa. ¿Es un virus?</b></summary>

No: los programas no están firmados (un certificado cuesta dinero) y Windows aún no los reconoce. HK:MP solo toca los archivos de arriba. Descárgalo solo desde esta página.
</details>

<details>
<summary><b>¿Cómo juego con amigos por internet?</b></summary>

O quien hace de servidor abre el puerto 7777 (TCP y UDP) en su router, o todos entráis en la misma red de [Radmin VPN](https://www.radmin-vpn.com/) (gratis) y usáis la pestaña *Red local*.
</details>

<details>
<summary><b>¿El código es abierto?</b></summary>

De momento no. HK:MP es gratis para descargar y jugar, y tus modos de juego en Lua son tuyos.
</details>

## 🙏 Créditos

- **[SDmodding](https://github.com/SDmodding)**: sneakyevil y la comunidad de modding de Sleeping Dogs, por su investigación del motor (SDK) y el arranque rápido. HK:MP se publica **con su permiso**. ¡Gracias!
- **[MinHook](https://github.com/TsudaKageyu/minhook)** (Tsuda Kageyu, BSD-2) y **[MoonSharp](https://www.moonsharp.org)** (Marco Mastropaolo, BSD-3). Avisos completos en `LICENCIAS.txt` dentro de la descarga.
- Inspirado en la legendaria comunidad de **SA-MP**.

## ⚖️ Aviso legal

HK:MP es un proyecto de aficionados, gratuito y **no oficial**. No está afiliado ni respaldado por Square Enix ni por United Front Games. *Sleeping Dogs* es una marca de sus respectivos dueños. HK:MP **no incluye archivos del juego**. Ver [LICENSE](LICENSE).

<p align="center"><sub>Hecho con ❤️ para la comunidad de Sleeping Dogs · 香港</sub></p>
