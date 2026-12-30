# CoachVoltas

**[Versão em português](README.md)**

A race engineer for Assetto Corsa. It tells you on the radio where you lost time, shows your lap on a second screen and sets the car up for you.

![Live lap on the second screen](imagens/lap-en.png)

> Beta version, used by a small group so far. Found a bug? See [Something broke?](#something-broke)

## Download

Under **[Releases](../../releases)**, get `CoachVoltas-0.9.29-EN.zip`.

## What it does

- **Compares every corner** with your record, an opponent, the bot or a friend's lap, and says why you lost time: braked early, late on the throttle and so on.
- **Talks on the radio**, with three recorded voices that work offline. Don't want jokes? Tick "Serious lines only".
- **Braking beep** from the first lap, on tracks with a racing line. It then adjusts to your own laps.
- **Sets up the car**: tyres, wings, springs, dampers, anti-roll bars, gears, differential, brakes and whatever else the car allows, using the car's own data. On public servers it only recommends. It never touches a setup you made.
- **Targets** (Easy, Medium and Hard) for any track and car.
- **The game's own replay**, straight to your mistakes, battles and best lap, with a choice of cameras. The 20 most recent are kept.
- **Mistakes report** with the map and graphs.
- **Broadcast-style overlay** in the game: drag, resize or remove each block.
- **Pit stops**: a warning on screen when fuel or tyres call for a stop, or you can ask for one.
- **Race with friends on LAN**, up to 16 drivers: shared track record, driver-to-driver radio, championships and download of a missing track or car.
- **Drift and drag modes**, with scoring, gear change times and a ranking per track. The drift coach draws guides on the track and scores each corner.
- **Your phone as a second screen**, in the browser, on the same Wi-Fi.

## You need

- The original Assetto Corsa on PC. It does not work with Competizione or EVO.
- Windows 10 or 11.
- **[Content Manager](https://acstuff.club/app), for everything to work.** Without it, you cannot join LAN races or watch replays in the game.
- Custom Shaders Patch (CSP), for automatic setup, full LAN features and replay. Tested on version 0.2.11.
- A second monitor helps, but is optional.

## Install

1. Download the `.zip` and close the game.
2. Right-click the `.zip` and choose **Extract All**.
3. In the folder that opens, double-click **Install**. It finds the game, copies the app, creates a shortcut and opens CoachVoltas.
4. First time only: on track, move the mouse to the right edge and open CoachVoltas from the list.

Windows may say it doesn't recognise the program, because it has no paid digital signature. If you downloaded it from this page, click **More info > Run anyway**. The installer is plain text: you can read it in Notepad first.

If Install doesn't work, `READ FIRST.txt` explains how to copy the folders by hand. The manual is `MANUAL.txt`, in the app folder.

## Update and remove

To update, run **Install** from the new version on top of the old one. Records live in `Documents\Assetto Corsa\CoachVoltas\dados`, outside the game folder, so they are kept.

To remove it, delete `apps\python\CoachVoltas`, `apps\lua\CoachVoltasAcerto` and `apps\lua\CoachVoltasTV` in the game folder.

## Good to know

- **The project is Brazilian**, so file and folder names are in Portuguese. Everything you see on screen is in English.
- **LAN:** it is best if everyone has the latest version. The PCs must be on the same network. The program asks to allow the race through the Windows firewall, for your own network only.
- **Targets:** some are calculated. The typical error is 1.5%, and in 1 out of 10 cases it is above 3.5%.
- **Point to point tracks** are not timed yet.
- **Lightly tested:** drift coach, phone and championship are new.

## Something broke?

Open an **Issue** with what you were doing, the track, the car, your CSP version and, if they exist in `apps\python\CoachVoltas`, the files `erros.txt` and `vivo\janela.log`.

## Credits

- English voices generated with [Kokoro](https://github.com/hexgrad/kokoro).
- Some reference times: RSR Live Timing and Track Titan.
- Archivo, Barlow, Big Shoulders and Saira fonts, SIL Open Font License. The window uses Microsoft WebView2. Texts in [`licencas`](licencas).

Fan project, not affiliated with Kunos Simulazioni, Content Manager or CSP.

## Terms

Free for personal use. Don't sell it, don't repost it elsewhere without asking and don't use the voices outside the app.
