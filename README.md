# Tibia Overlay — downloads

Installers and update files for **Tibia Overlay**, a hunt and party analyzer for Tibia on Windows.
This repository only holds releases; the source code is not published here.

**[Download the latest version](https://github.com/manuelelgenio1/tibia-overlay-releases/releases/latest)** — the file ending in `_x64-setup.exe`.

*Versión en español más abajo.*

## What it does

- Log your hunts (solo, duo, party) and see XP/h, profit/h, waste and the loot split.
- History with filters, side-by-side comparison, weekly and monthly statistics.
- Estimated conversion of gold to Tibia Coins and USD using prices you enter.
- Share a summary as text or an image (Discord, WhatsApp).
- Interface in English and Spanish.

## What it never does

- It never reads or writes the Tibia client's memory, injects code, intercepts network traffic,
  or sends keys or clicks to the game. It does not play for you.
- Your data stays on your PC. Nothing is uploaded. The only connection the app makes is to check
  this repository for updates, and it asks before installing one.

## Installing the beta (Windows SmartScreen)

The beta installer is not code-signed yet, so Windows may show **"Windows protected your PC"**.

1. Click **More info**.
2. Check that the publisher line says *Unknown publisher* and the file is `Tibia-Overlay_…_x64-setup.exe`.
3. Click **Run anyway**.

You can verify the download: each release lists the file's SHA-256. In PowerShell:

```powershell
Get-FileHash .\Tibia-Overlay_0.1.0_x64-setup.exe -Algorithm SHA256
```

Updates are signed: the app refuses any update file that wasn't signed with the project's key.

## Where your data lives

`%APPDATA%\com.tibiaoverlay.app` — the database, plus automatic backups before every database update.
Uninstalling keeps this folder unless you tick the option to delete app data.

---

# Tibia Overlay — descargas

Instaladores y archivos de actualización de **Tibia Overlay**, un analizador de hunts y parties de Tibia para Windows.
Este repositorio solo guarda las versiones publicadas; el código fuente no se publica aquí.

**[Descargar la última versión](https://github.com/manuelelgenio1/tibia-overlay-releases/releases/latest)**: el archivo que termina en `_x64-setup.exe`.

## Qué hace

- Registra tus hunts (solo, duo, party) y muestra XP/h, profit/h, waste y el reparto del loot.
- Historial con filtros, comparación lado a lado y estadísticas por semana y por mes.
- Conversión estimada de oro a Tibia Coins y dólares con los precios que tú anotas.
- Comparte un resumen en texto o imagen (Discord, WhatsApp).
- Interfaz en español e inglés.

## Qué no hace nunca

- No lee ni escribe la memoria del cliente de Tibia, no inyecta código, no intercepta el tráfico
  de red ni envía teclas o clics al juego. No juega por ti.
- Tus datos se quedan en tu PC. No se sube nada. La única conexión que hace la app es buscar
  actualizaciones en este repositorio, y pregunta antes de instalarlas.

## Instalar la beta (SmartScreen de Windows)

El instalador de la beta aún no está firmado, así que Windows puede mostrar **"Windows protegió tu PC"**.

1. Pulsa **Más información**.
2. Comprueba que el editor dice *Editor desconocido* y que el archivo es `Tibia-Overlay_…_x64-setup.exe`.
3. Pulsa **Ejecutar de todas formas**.

Puedes comprobar la descarga: cada versión indica el SHA-256 del archivo (ver el comando de PowerShell de arriba).

Las actualizaciones van firmadas: la app rechaza cualquier archivo de actualización que no esté firmado con la clave del proyecto.

## Dónde están tus datos

`%APPDATA%\com.tibiaoverlay.app`: la base de datos y las copias automáticas que se hacen antes de cada actualización de la base.
Al desinstalar, esta carpeta se conserva salvo que marques la opción de borrar los datos de la app.
