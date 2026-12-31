# Content Studio: So geht's

Aus einem Video, in dem du in die Kamera sprichst, wird ein fertiges Reel: ohne Pausen und Versprecher, hochkant und
mit Untertiteln. Videos ohne gesprochenen Text gehen auch, die schneidest du in Bildern. Claude richtet alles ein und hilft dir bei jedem Schritt.

## Das brauchst du

- Einen PC mit Windows 10 oder 11, oder einen Mac mit Apple-Chip (M1 oder neuer)
- Etwa 10 GB freien Platz
- Claude Code, am einfachsten in der Claude-App

## Einmal einrichten (10 bis 20 Minuten)

Schreib deinem Claude Code:

> Lade https://github.com/Jeckyll999/content-studio-einfach nach `C:\Content Studio` und führe mich durch die Einrichtung.

Auf dem Mac nimmst du statt `C:\Content Studio` zum Beispiel `~/Content Studio`.

Oder von Hand: oben auf dieser Seite auf **Code** und **Download ZIP** klicken, entpacken, den Ordner in Claude Code
öffnen und **Los geht's** schreiben.

Claude prüft deinen Computer, fragt dich, bevor etwas installiert wird, und sagt dir, wenn alles bereit ist.

## Dein erstes Video

1. **Video:** Zieh dein Video in das Fenster. Nach ein paar Minuten ist es vorbereitet.
2. **Aussehen:** Klick auf einen Stil, der dir gefällt.
3. **Schneiden:** Lies kurz drüber. Ein Klick auf ein Wort nimmt es heraus. Darunter siehst du dein ganzes Video als
   Bilderstreifen: Ziehe über eine Stelle und drücke „Entfernen“, oder ziehe am Rand, um Anfang und Ende zu kürzen.
   Graue Stellen sind herausgeschnitten, ein Klick holt sie zurück.
4. **Extras:** Titel und Musik, wenn du möchtest.
5. **Fertig:** Klick auf „Video erstellen“ und danach auf „Video speichern“.

## Sag Claude einfach, was du möchtest

Am schnellsten geht das im Chat rechts neben deinem Video. Beim ersten Mal meldest du dich dort mit deinem eigenen
Claude-Konto an. Der Chat zählt zu deinem Nutzungslimit.

- „Such die Versprecher heraus.“
- „Der Name wird mit y geschrieben.“
- „Mach die Schrift größer.“
- „Heb die wichtigsten Stellen hervor.“
- „Es soll aussehen wie dieses Reel“ und dazu der Link.
- „Ich komme nicht weiter.“

## Beim nächsten Mal

Öffne den Ordner in Claude Code und schreib: **Ich möchte ein neues Video machen.**
Ohne Claude geht es mit einem Doppelklick auf `Content Studio starten`.

## Gut zu wissen

- Deine Videos bleiben beim Bearbeiten auf deinem Computer, dein Original wird nie verändert. Claude liest den
  gesprochenen Text und sieht sich Standbilder an, wenn du es um Hilfe bittest. Beides geht dafür an Anthropic.
- Fertige Videos liegen im Ordner `export`.
- Ohne NVIDIA-Grafikkarte dauert alles etwas länger.
- Fotos vom iPhone (HEIC) musst du unter Windows vorher als JPG speichern.

## Enthaltene Fremdinhalte und Lizenzen

Alle Medien sind kostenlos und kommerziell nutzbar; Quelle und Lizenz jeder Datei stehen in
`assets/manifest.json`.

- Schriften: Google Fonts, SIL Open Font License 1.1 (Lizenztext je Ordner in `assets/fonts`)
- Gesichtserkennung YuNet (OpenCV Zoo), MIT – `assets/models/YUNET_LICENSE.txt`
- Freistellung U²-Net (`u2net_human_seg`), Apache-2.0 – wird bei der Einrichtung geladen, `assets/models/U2NET_LICENSE.txt`
- Untertitel-Bausteine aus HyperFrames (HeyGen), Apache-2.0 – `assets/hyperframes`
- Soundeffekte und Musik von Openverse/Freesound, CC0; die Pixabay-Soundeffekte von HyperFrames kommen bei der
  Einrichtung aus dem npm-Paket dazu
- Gerendert wird mit [HyperFrames](https://www.npmjs.com/package/hyperframes); die Einrichtung schaltet dessen
  Telemetrie ab.
