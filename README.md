# GyroGadget

**Schlaganalyse für Badminton** – ein 15 g leichter Sensor am Schlägergriff und eine App für Android.
Jeder Schlag wird live gemessen: Schlagart, Tempo, Beschleunigung, Drehung, Treffer oder verfehlt.

🌐 Webseite: **https://gyrogadget-app.github.io/gyrogadget/** · 🇬🇧 [English below](#english)

## App herunterladen

**[⬇ gyrogadget.apk (neueste Version)](https://github.com/gyrogadget-app/gyrogadget/releases/latest/download/gyrogadget.apk)**

1. Den Link oben auf dem Android-Handy öffnen und die Datei herunterladen.
2. Die Datei öffnen und **Installieren** tippen. Android fragt beim ersten Mal, ob der Browser Apps installieren darf – einmal erlauben.
3. App starten. Die Einführung zeigt Schritt für Schritt, wie du den Sensor verbindest, deinen Schläger anlegst und den ersten Probeschlag machst.

Voraussetzung: Android 8 oder neuer mit Bluetooth. Ohne Sensor lässt sich die App im Demo-Modus mit Beispieldaten ausprobieren.

## Updates

Die App meldet beim Start selbst, wenn es eine neue Version gibt (abschaltbar unter Einstellungen → App).
Das Update einfach über die installierte App installieren – alle Schläge und Einstellungen bleiben erhalten.
Alle Versionen: [Releases](https://github.com/gyrogadget-app/gyrogadget/releases) · Änderungen: [CHANGELOG.md](CHANGELOG.md)

**Sensor-Updates:** Bringt die App eine neue Firmware für den Sensor mit, bietet sie das Update beim Verbinden an
(dauert etwa 2 Minuten, per Bluetooth). **Vorher das USB-Kabel vom Sensor abziehen** – mit Kabel bricht das Update ab.
Hängt ein Sensor danach (startet nicht mehr): per USB an einen Computer anschließen, zweimal schnell den Knopf drücken
und die Datei `gg-sensor-….uf2` aus dem neuesten [Release](https://github.com/gyrogadget-app/gyrogadget/releases/latest)
auf das Laufwerk **XIAO-SENSE** kopieren. Danach einmal den Knopf drücken, um ihn einzuschalten.

## Was die App kann

- **Live:** Der Schläger dreht sich in 3D mit, nach jedem Schlag stehen Schlagart, Tempo, Beschleunigung, Dauer und Drehung auf dem Handy
- **Treffer, verfehlt oder Rahmen** bei jedem Schlag, einlernbar je Schläger
- **Schläge und Statistik:** alle Schläge eines Tages, Verteilung nach Schlagart, Bestwerte, Verlauf und Vergleich mit früheren Tagen
- **Schlagarten:** Clear, Smash, Drop, Netz/Unterhand – mit deinen eigenen Schlägen eingelernt, bis zu 8 eigene Schlagarten
- **Messkurven:** Beschleunigung und Drehung jedes Schlags im Detail
- **Mehrere Sensoren:** bis zu 4 gleichzeitig, ein Sensor für bis zu 3 Schläger
- **Trainermodus (Beta):** 1 gegen 1 oder 2 gegen 2, Spielfeld mit dem letzten Schlag jedes Spielers, Vergleich nach dem Spiel
- **Firmware-Updates** für den Sensor per Bluetooth direkt aus der App
- Der Sensor speichert gut 5.000 Schläge selbst und liefert sie nach, wenn das Handy wieder in der Nähe ist

## Datenschutz

Kein Konto, keine Werbung, kein Tracking. Alle Messdaten bleiben auf deinem Handy.
Ins Internet geht die App nur, um bei GitHub nach einer neuen Version zu fragen – abschaltbar.
Details: [Datenschutzerklärung](https://gyrogadget-app.github.io/gyrogadget/datenschutz/)

## Sensor

Die App ist kostenlos. Für die Messung brauchst du den GyroGadget-Sensor – Preis und Lieferzeit auf Anfrage an
**gyrogadget.app@gmail.com**.

---

<a id="english"></a>

# GyroGadget (English)

**Shot analysis for badminton** – a 15 g sensor on the racket grip and an Android app.
Every shot is measured live: stroke type, speed, acceleration, rotation, hit or miss.

## Download the app

**[⬇ gyrogadget.apk (latest version)](https://github.com/gyrogadget-app/gyrogadget/releases/latest/download/gyrogadget.apk)**

1. Open the link above on your Android phone and download the file.
2. Open the file and tap **Install**. The first time, Android asks whether your browser may install apps – allow it once.
3. Start the app. The introduction walks you through connecting the sensor, setting up your racket and your first test shot.

Requires Android 8 or newer with Bluetooth. Without a sensor you can try the app in demo mode with sample data.

## Updates

The app tells you at start-up when a new version is available (can be switched off under Einstellungen → App).
Install the update over the existing app – all shots and settings are kept.
All versions: [Releases](https://github.com/gyrogadget-app/gyrogadget/releases)

**Sensor updates:** when the app brings new firmware for the sensor, it offers the update on connecting (about
2 minutes, via Bluetooth). **Unplug the sensor’s USB cable first** – with the cable attached the update fails.
If a sensor hangs afterwards (no longer starts): connect it to a computer via USB, press the button twice quickly and
copy `gg-sensor-….uf2` from the latest [release](https://github.com/gyrogadget-app/gyrogadget/releases/latest) to the
**XIAO-SENSE** drive. Then press the button once to switch it on.

## Privacy

No account, no ads, no tracking. All readings stay on your phone.
The app only goes online to ask GitHub whether a new version exists – and you can switch that off.
Details: [Privacy policy](https://gyrogadget-app.github.io/gyrogadget/datenschutz/?lang=en)

## Sensor

The app is free. To measure your shots you need the GyroGadget sensor – for price and delivery time, write to
**gyrogadget.app@gmail.com**.
