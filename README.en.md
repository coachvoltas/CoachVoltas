# CoachVoltas

**[Versão em português](README.md)**

A race engineer for Assetto Corsa. It tells you on the radio where you lost time, shows your lap on a second screen and sets the car up for you.

![Live lap on the second screen](imagens/lap-en.png)

> Beta version, used by a small group so far. Found a bug? See [Something broke?](#something-broke)

## Download

Under **[Releases](../../releases)**, get `CoachVoltas-0.9.11-EN.zip`.

## What it does

- **Compares every corner** with your record, an opponent, the bot or a friend's lap, and says why you lost time: braked early, late on the throttle and so on.
- **Talks on the radio**, with three recorded voices that work offline. Don't want jokes? Tick "Serious lines only".
- **Braking beep** at the right point for each corner, taken from your own laps.
- **Sets up the car**: tyres, pressures, fuel, gearing, differential and anti-roll bars. On public servers it only recommends. It never touches a setup you made.
- **Targets** (Easy, Medium and Hard) for any track and car.
- **Mistakes report** with the map, graphs and a video taken from the replay.
- **Race with friends on LAN**, up to 16 drivers: shared track record, driver-to-driver radio and championships.
- **Drift and drag modes**, with scoring, gear change times and a ranking per track.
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

To remove it, delete `apps\python\CoachVoltas` and `apps\lua\CoachVoltasAcerto` in the game folder.

## Good to know

- **The project is Brazilian**, so file and folder names are in Portuguese. Everything you see on screen is in English.
- **LAN:** everyone needs the same version number. The program asks to allow the race through the Windows firewall, for your own network only.
- **Targets:** some are calculated. The typical error is 1.5%, and in 1 out of 10 cases it is above 3.5%.
- **Point to point tracks** are not timed yet.
- **Lightly tested:** phone, championship and video recording are new.

## Something broke?

Open an **Issue** with what you were doing, the track, the car, your CSP version and, if they exist in `apps\python\CoachVoltas`, the files `erros.txt` and `vivo\janela.log`.

## Credits

- English voices generated with [Kokoro](https://github.com/hexgrad/kokoro).
- Some reference times: RSR Live Timing and Track Titan.
- Archivo, Barlow, Big Shoulders and Saira fonts, SIL Open Font License. The window uses Microsoft WebView2. Texts in [`licencas`](licencas).

Fan project, not affiliated with Kunos Simulazioni, Content Manager or CSP.

## Terms

Free for personal use. Don't sell it, don't repost it elsewhere without asking and don't use the voices outside the app.
