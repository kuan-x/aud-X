# aud-X

**Kostenlose Kicks für Hardtekk, Hardstyle & Co. – für FL Studio, Ableton, Logic und alle anderen.**

![aud-X](bilder/aud-X.png)

## ⬇️ Herunterladen

| Dein Computer | Download |
|---|---|
| 🪟 **Windows** 10/11 | [**aud-X für Windows**](https://github.com/kuan-x/aud-X/releases/latest/download/aud-X-Windows-Setup.exe) |
| 🍎 **Mac** (Apple M1–M4 und Intel, ab macOS 11) | [**aud-X für Mac**](https://github.com/kuan-x/aud-X/releases/latest/download/aud-X-macOS.pkg) |
| 🐧 **Linux** | [**aud-X für Linux**](https://github.com/kuan-x/aud-X/releases/latest/download/aud-X-Linux.tar.gz) |

Kein Konto, keine Anmeldung, kostenlos. Der Installer packt aud-X automatisch dorthin, wo deine DAW nach Plugins sucht.

## Installieren

### 🪟 Windows
1. Datei öffnen. Kommt *„Der Computer wurde durch Windows geschützt“*: **„Weitere Informationen“** → **„Trotzdem ausführen“**. (Das kommt bei kleinen, neuen Programmen.)
2. **Installieren** klicken, fertig.

### 🍎 Mac
1. Datei öffnen. Sagt der Mac, er kann sie nicht prüfen: **Systemeinstellungen → Datenschutz & Sicherheit → ganz unten „Trotzdem öffnen“**.
2. Durch den Installer klicken, fertig.

### 🐧 Linux
Entpacken und im Ordner `./install.sh` starten (kein sudo nötig).

## In deiner DAW finden

| DAW | So findest du aud-X |
|---|---|
| **FL Studio** | *Options → Manage plugins → **Start scan***. Danach im Browser unter *Plugin database → Installed → Generators*. Tipp: im Plugin-Manager den Stern bei aud-X setzen. |
| **Ableton Live** | *Einstellungen → Plug-Ins → „VST3-Plug-In-Systemordner verwenden“ an → **Neu scannen***. Danach unter *Plug-Ins* in der Seitenleiste. |
| **Logic Pro / GarageBand** (Mac) | Logic neu starten. Neue Software-Instrument-Spur → *AU Instruments → aud-X*. |
| **Cubase / Nuendo** | Startet automatisch mit. Unter *Instrumente* bzw. im *VST Instruments*-Fenster. |
| **Studio One** | Im Browser unter *Instrumente*. Falls nicht da: *Optionen → Orte → VST-Plug-Ins → Neu scannen*. |
| **Bitwig Studio** | Automatisch. Im Browser nach „aud-X“ suchen (am besten die CLAP-Version nehmen). |
| **REAPER** | *Options → Preferences → Plug-ins → VST → **Re-scan***. Dann *Insert → Virtual instrument*. |
| **Ardour** (Linux) | Im Plugin-Manager neu scannen, dann als LV2 oder VST3 einfügen. |

**Plugin-Formate:** VST3 (Windows, Mac, Linux) · AU (Mac, für Logic/GarageBand) · CLAP (Windows, Mac, Linux, z. B. für Bitwig/REAPER) · LV2 (Linux). Pro Tools (AAX) folgt später.

Du kannst aud-X auch **ohne DAW** starten: über das Desktop-Symbol (Windows), unter Programme (Mac) oder im Startmenü (Linux).

## Was kann aud-X?

- **Kickbuilder:** Stil wählen (Hardtekk, Hardstyle, Rawstyle, Industrial, Hardcore, Uptempo, Techno) und Click, Body, Tail, Sub und Verzerrung live formen
- **Vorhören** mit einem Klick, auch ohne MIDI-Keyboard
- **Ziehen → DAW:** die Kick direkt in einen Kanal oder die Playlist ziehen
- **Export** als WAV oder AIFF, komplett oder nur Punch bzw. Tail, plus MIDI
- **Rechtsklick** öffnet das Funktionsrad
- Läuft **komplett lokal**, ohne Internet, ohne Cloud

![Funktionsrad](bilder/aud-X-rad.png)

Weitere Abteilungen (Autobass, Sample Generator, FX Suite, BPM & Time, Synth, Local Remover) kommen mit den nächsten Updates.

## Updates

Einfach wieder über den Download-Link oben die neue Version holen und drüberinstallieren. Deine Projekte bleiben erhalten.

## Deinstallieren

- **Windows:** Einstellungen → Apps → aud-X → Deinstallieren
- **Mac:** `aud-X` aus *Programme* und aus `/Library/Audio/Plug-Ins/` (Ordner VST3, Components, CLAP) löschen
- **Linux:** `~/.vst3/aud-X.vst3`, `~/.lv2/aud-X.lv2`, `~/.clap/aud-X.clap` und `~/.local/bin/aud-X` löschen

---

aud-X ist kostenlose Freeware, siehe [Nutzungsbedingungen](NUTZUNGSBEDINGUNGEN.txt). Erstellt mit JUCE. VST ist eine Marke der Steinberg Media Technologies GmbH. Logic Pro, GarageBand und Audio Units sind Marken von Apple Inc.
