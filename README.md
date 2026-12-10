# Papusafio Launcher

*By ZabalotsiFK_ (FK Studios)* · [Español abajo](#español)

A small, **non-commercial and private** launcher for a group of about 12 friends who play on a private modded
Minecraft: Java Edition server (1.21.1, Fabric). It is not sold, has no ads and is not distributed publicly.

This repository is the content host for the launcher: it holds the modpack list (`manifest.json`) and a few
files made by us (resource packs). The launcher's own source code runs on each player's PC.

## What the launcher does

- Installs Minecraft: Java Edition 1.21.1 and Fabric from Mojang's and Fabric's official metadata, using the
  open-source [minecraft-launcher-lib](https://codeberg.org/JakobDev/minecraft-launcher-lib).
- Downloads our mods and resource packs listed in `manifest.json`, checks each file with its SHA-1 hash, and starts the game.
  Most files come directly from Modrinth; a few of our own files come from this repository.
- Shows a local interface (a page served only on `127.0.0.1`) with a play button, memory and performance settings,
  and optional Discord Rich Presence (local connection to the Discord desktop app).

## Sign-in and privacy

- **Microsoft sign-in (for players who own Minecraft: Java Edition):** official Microsoft OAuth in the player's
  browser (authorization code with PKCE, scope `XboxLive.signin offline_access`), then Xbox Live, XSTS and
  Minecraft Services (`/authentication/login_with_xbox`). The launcher never sees the Microsoft password.
  The purpose is to authenticate the player and read the profile (name and UUID), and to confirm game ownership.
- **Where data is kept:** everything is stored in a file on the player's own computer (`%APPDATA%\.mi_launcher`).
  That includes the Microsoft refresh token. Nothing is sent to us: **there is no backend server**,
  and the project does not collect, share or sell tokens, accounts or any other data. It has no analytics or telemetry.
- **Own application ID:** the launcher uses its own Microsoft Entra application. It does not use the client ID
  of any other launcher.
- **Other sign-in option (disclosed for transparency):** friends who do not have a Microsoft account can enter with a
  Discord login (scope `identify`, only to read the Discord name and avatar) and a chosen player name, to join the owner's
  private, invite-only server, which runs in offline mode. This option does not use any Minecraft Services API;
  only the Microsoft sign-in path does.
- The launcher requires an invite code and only connects to the group's server.

## Connections the launcher makes

Mojang and Fabric (game files), Modrinth (mods), `raw.githubusercontent.com` and GitHub Releases (this repository),
Discord (optional login and Rich Presence), and Microsoft/Xbox/Minecraft Services (sign-in).

## Contact

Open an *issue* in this repository.

---

## Español

**Papusafio Launcher** es un launcher pequeño, **privado y sin fines de lucro**, hecho para un grupo de unos 12
amigos que juegan en un servidor privado con mods de Minecraft: Java Edition 1.21.1 (Fabric). No se vende, no
tiene anuncios y no se distribuye al público.

Este repositorio guarda la lista del modpack (`manifest.json`) y algunos archivos propios (resource packs).
El código del launcher se ejecuta en el PC de cada jugador.

**Qué hace:** instala Minecraft y Fabric desde los datos oficiales, descarga los mods y resource packs del
`manifest.json` verificando cada archivo con su hash, y abre el juego. Muestra una interfaz local, ajustes de
memoria y rendimiento, y (opcional) Discord Rich Presence.

**Inicio de sesión y privacidad:** para quienes tienen Minecraft Java, el login es con la cuenta Microsoft por el
flujo oficial (el launcher nunca ve la contraseña). Los datos se guardan solo en el PC del jugador; **no hay servidor
propio** y no se recopilan ni se comparten datos. Se usa una aplicación de Microsoft propia, no la de otro launcher.
Para amigos sin cuenta Microsoft hay una opción aparte con Discord y un nombre de jugador, solo para entrar al servidor
privado del dueño, que funciona en modo offline; esa opción no usa ninguna API de Minecraft Services.
