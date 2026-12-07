# Tibia Overlay — downloads

Installers and update files for **Tibia Overlay**, a hunt and party analyzer for Tibia on Windows.
This repository only holds releases; the source code is not published here.

**[Download the latest version](https://github.com/manuelelgenio1/tibia-overlay-releases/releases/latest)** — the file ending in `_x64-setup.exe`.

*Versión en español más abajo.*

> **Beta.** The app works, but it is still being tested by a few players. If something looks wrong,
> please [report it](#report-a-bug) — that is the whole point of the beta.

## What it does

- Log your hunts (solo, duo, party) and see XP/h, profit/h, waste and the loot split.
- A small floating panel over Tibia with your current hunt, updated every time you copy the Hunt Analyzer.
- History with filters, side-by-side comparison, weekly and monthly statistics.
- Estimated conversion of gold to Tibia Coins and USD using prices you enter.
- Share a summary as text or an image (Discord, WhatsApp).
- Interface in English and Spanish.

## What it never does

- It never reads or writes the Tibia client's memory, injects code, intercepts network traffic,
  or sends keys or clicks to the game. It does not play for you.
- Your data stays on your PC. Nothing is uploaded. The app only connects to the internet for two things:
  - to look up your character's **world** on [TibiaData](https://tibiadata.com) (public data from tibia.com), using the character name;
  - to check this repository for **updates**. It asks before installing one.

## Installing the beta (Windows SmartScreen)

The beta installer is not code-signed yet, so Windows may show **"Windows protected your PC"**.

1. Click **More info**.
2. Check that the publisher line says *Unknown publisher* and the file is `Tibia-Overlay_…_x64-setup.exe`.
3. Click **Run anyway**.

You can verify the download: each release lists the file's SHA-256. In PowerShell:

```powershell
Get-FileHash .\Tibia-Overlay_0.1.5_x64-setup.exe -Algorithm SHA256
```

Updates are signed: the app refuses any update file that wasn't signed with the project's key.

## How to use it (2 minutes)

1. Open Tibia Overlay and log in to Tibia. The app reads your character's name from the Tibia window title.
2. Hunt as usual. When you want to see your numbers, open the **Hunt Analyzer** in the Tibia client
   and press **Copy to clipboard**.
3. Tibia Overlay notices the copy and offers to **Save** the hunt. Nothing is saved without your click.
4. Press **Panel** (top of the main window) to show the floating panel over Tibia. It updates every time
   you copy the analyzer, and hides itself when Tibia is not the window in front.
   - ◐ / ● change its transparency, ⇤ hides it until the mouse passes over it, × hides it.
5. To see gold in Tibia Coins and dollars, enter the prices in the **Conversion** tab (*Add quote*).
   Prices are yours: the app never invents them.

If a number shows as **—**, the app doesn't know it. It never fills in a 0 that it didn't read.
**⚠ Incomplete data** in the panel means the copied text was damaged or its numbers don't add up: copy the analyzer again.

## Known limits of the beta

- **Party Hunt Analyzer:** not readable yet. The app recognizes it, does *not* save it as a hunt,
  and offers **Save sample**. Sending us that sample (from a real party hunt) is the fastest way to get it supported.
- Only the Windows client is supported.
- Tibia blocks screen captures of its window; the app doesn't try to get around that.

## Report a bug

[**Open a bug report**](https://github.com/manuelelgenio1/tibia-overlay-releases/issues/new/choose) (needs a free GitHub account). Please include:

- the app version (top of the main window, e.g. *Tibia Overlay 0.1.4*);
- what you did, what you expected and what happened;
- if it's about a hunt: the analyzer text you copied (or the *Save sample* file). It has no character name,
  but a party analyzer may include your party members' names — remove them if you prefer.

Don't post passwords, account emails or anything private.

## Where your data lives

`%APPDATA%\com.tibiaoverlay.app` — the database, plus automatic backups before every database update.
Uninstalling keeps this folder unless you tick the option to delete app data.

---

# Tibia Overlay — descargas

Instaladores y archivos de actualización de **Tibia Overlay**, un analizador de hunts y parties de Tibia para Windows.
Este repositorio solo guarda las versiones publicadas; el código fuente no se publica aquí.

**[Descargar la última versión](https://github.com/manuelelgenio1/tibia-overlay-releases/releases/latest)**: el archivo que termina en `_x64-setup.exe`.

> **Beta.** La app funciona, pero todavía la están probando unos pocos jugadores. Si algo no cuadra,
> por favor [avísanos](#reportar-un-fallo): para eso es la beta.

## Qué hace

- Registra tus hunts (solo, duo, party) y muestra XP/h, profit/h, waste y el reparto del loot.
- Un panel flotante pequeño encima de Tibia con tu hunt actual, que se actualiza cada vez que copias el Hunt Analyzer.
- Historial con filtros, comparación lado a lado y estadísticas por semana y por mes.
- Conversión estimada de oro a Tibia Coins y dólares con los precios que tú anotas.
- Comparte un resumen en texto o imagen (Discord, WhatsApp).
- Interfaz en español e inglés.

## Qué no hace nunca

- No lee ni escribe la memoria del cliente de Tibia, no inyecta código, no intercepta el tráfico
  de red ni envía teclas o clics al juego. No juega por ti.
- Tus datos se quedan en tu PC. No se sube nada. La app solo se conecta a internet para dos cosas:
  - buscar el **mundo** de tu personaje en [TibiaData](https://tibiadata.com) (datos públicos de tibia.com), con el nombre del personaje;
  - buscar **actualizaciones** en este repositorio. Pregunta antes de instalarlas.

## Instalar la beta (SmartScreen de Windows)

El instalador de la beta aún no está firmado, así que Windows puede mostrar **"Windows protegió tu PC"**.

1. Pulsa **Más información**.
2. Comprueba que el editor dice *Editor desconocido* y que el archivo es `Tibia-Overlay_…_x64-setup.exe`.
3. Pulsa **Ejecutar de todas formas**.

Puedes comprobar la descarga: cada versión indica el SHA-256 del archivo (ver el comando de PowerShell de arriba).

Las actualizaciones van firmadas: la app rechaza cualquier archivo de actualización que no esté firmado con la clave del proyecto.

## Cómo se usa (2 minutos)

1. Abre Tibia Overlay y entra en Tibia. La app lee el nombre de tu personaje del título de la ventana de Tibia.
2. Caza como siempre. Cuando quieras ver tus cifras, abre el **Hunt Analyzer** en el cliente de Tibia
   y pulsa **Copy to clipboard**.
3. Tibia Overlay detecta la copia y te ofrece **Guardar** la hunt. No se guarda nada sin tu clic.
4. Pulsa **Panel** (arriba en la ventana principal) para ver el panel flotante encima de Tibia. Se actualiza
   cada vez que copias el analizador y se esconde solo cuando Tibia no es la ventana que está delante.
   - ◐ / ● cambian la transparencia, ⇤ lo esconde hasta que pasas el ratón por encima, × lo oculta.
5. Para ver el oro en Tibia Coins y dólares, anota los precios en la pestaña **Conversión** (*Añadir cotización*).
   Los precios los pones tú: la app nunca se los inventa.

Si una cifra sale como **—**, la app no la conoce. Nunca pone un 0 que no haya leído.
**⚠ Datos incompletos** en el panel significa que el texto copiado venía dañado o que sus cifras no cuadran: copia otra vez el analizador.

## Límites conocidos de la beta

- **Party Hunt Analyzer:** todavía no se puede leer. La app lo reconoce, *no* lo guarda como hunt
  y ofrece **Guardar muestra**. Enviarnos esa muestra (de una hunt real en party) es la forma más rápida de que se pueda leer.
- Solo funciona con el cliente de Windows.
- Tibia bloquea las capturas de su ventana; la app no intenta saltarse ese bloqueo.

## Reportar un fallo

[**Abrir un reporte de fallo**](https://github.com/manuelelgenio1/tibia-overlay-releases/issues/new/choose) (hace falta una cuenta gratuita de GitHub). Incluye:

- la versión de la app (arriba en la ventana principal, p. ej. *Tibia Overlay 0.1.4*);
- qué hiciste, qué esperabas y qué pasó;
- si es sobre una hunt: el texto del analizador que copiaste (o el archivo de *Guardar muestra*). No lleva el nombre del
  personaje, pero el de party puede llevar los nombres de tu party; quítalos si lo prefieres.

No pongas contraseñas, correos de la cuenta ni nada privado.

## Dónde están tus datos

`%APPDATA%\com.tibiaoverlay.app`: la base de datos y las copias automáticas que se hacen antes de cada actualización de la base.
Al desinstalar, esta carpeta se conserva salvo que marques la opción de borrar los datos de la app.
