<!-- Version: 2026-12-08 -->
# Screenshot-Marker

Eine kleine Android-App, um auf Screenshots zu malen: markieren, anstreichen, Pfeile, Rahmen und Kreise in mehreren Farben, dazu ein Radierer. Gedacht für schnelle Hinweise auf einem Bild, zum Beispiel vier Wortgruppen in einem Rätsel in vier Farben markieren.

Die Seite für Besucher steht auf [kuehnert.online/screenshot-marker](https://kuehnert.online/screenshot-marker/). Die APK kommt aus dem gemeinsamen App-Store `store.kuehnert.online/screenshot-marker` (Repo `kuehnert/kuehnert-appstore`); die Seite liest Version, Größe und Prüfsumme von dort.

## Was sie kann

| | |
|---|---|
| Öffnen | Über „Teilen“ aus jeder App, über „Bearbeiten mit“ in der Galerie oder über die Bildauswahl in der App |
| Werkzeuge | Marker (halbtransparent, multipliziert mit dem Bild, Text bleibt lesbar), Stift, Pfeil, Rahmen, Kreis |
| Radierer | **Objekte**: ganze Striche und Formen löschen. **Radieren**: Markierungen pixelweise wegwischen, das Original kommt wieder zum Vorschein. **Übermalen**: im Bild selbst abdecken, mit der Farbe unter dem Finger oder einer festen Farbe |
| Farben | Sechs Plätze, die ersten vier nummeriert. Lange drücken öffnet eine Farbauswahl |
| Strichstärken | Drei Stufen, für Formen, Marker und Radierer je eigen abgestimmt |
| Zuschneiden | **Antippen** legt den Rahmen um den Block unter dem Finger (was Leerraum vom Rest trennt), nochmal tippen vergrößert: Kachel, dann Spielfeld. **Eng** zieht den Rahmen bis auf einen schmalen Rand an den Inhalt. **Quadrat** macht ihn quadratisch. **Lücke**: in eine Leerfläche tippen oder über einen Streifen ziehen, er wird herausgeschnitten und das Bild rückt zusammen. **Einrasten**: beim Ziehen springen Kanten an gerade Linien im Bild. Alles rückgängig machbar, „Abbrechen“ nimmt auch herausgeschnittene Lücken zurück; Gezeichnetes wandert mit |
| Zoomen | Mit zwei Fingern vergrößern und verschieben, mit einem Finger zeichnen |
| Zurück | Macht Striche, Radieren, „Alles löschen“ und Zuschneiden rückgängig |
| Speichern, Teilen | PNG in voller Auflösung unter *Bilder/Markiert*; Teilen speichert und öffnet das Teilen-Menü |

Die App merkt sich Werkzeug, Farbe, eigene Farben, Strichstärke und Radierer-Einstellungen. Sie braucht keine Berechtigungen und kein Internet. Android 10 oder neuer.

## Aufbau

| Pfad | Was |
|---|---|
| `app/src/app/screenmarker/MainActivity.java` | Leisten, Einstellungen, Laden, Speichern, Teilen, Farbdialog |
| `app/src/app/screenmarker/DrawView.java` | Bild, Zeichnen, Radieren, Zuschneiden mit Linienerkennung, Zoomen, Rückgängig. Alle Formen liegen in Bildpixeln und werden beim Speichern in voller Auflösung gezeichnet |
| `app/src/app/screenmarker/BlockFinder.java` | Findet Inhaltsblöcke und Lücken: Hintergrundfarbe, Inhaltskarte als Summenbild, Wachsen bis zu einer Lücke. Reines Java ohne Android, also auch auf dem PC testbar |
| `app/src/app/screenmarker/ColorPickerView.java` | Farbfläche und Farbtonleiste |
| `app/src/app/screenmarker/IconButton.java`, `ColorDot.java` | Knöpfe mit selbst gezeichneten Symbolen, Farb- und Stärkepunkte |
| `app/res/icon.png` | Das App-Symbol |
| `tools/build.py` | Der Build, siehe unten. Hier stehen auch Versionsnummer und Manifest |
| `tools/Sign.java`, `tools/Verify.java` | Signieren und Prüfen mit apksig |
| `.github/workflows/apk.yml` | Baut bei jedem Push die APK; auf `main` und `beta` veröffentlicht er sie im App-Store (Kanal `stable` bzw. `beta`) |

Kein Android Studio, kein Gradle, keine Bibliotheken: nur das Android-Framework. Die Oberfläche ist im Code gebaut, nicht in Layout-Dateien.

## Bauen

Nötig sind ein JDK (17 oder neuer, getestet mit 21) und Python 3. Ein Android-SDK braucht es nicht.

```bash
python tools/build.py
```

schreibt `build/ScreenshotMarker-<version>.apk`. Beim ersten Mal lädt das Skript drei Werkzeuge nach `.tools/` und prüft ihre SHA-256-Summen:

- `android.jar` (API 34; das Manifest nennt targetSdk 36, wie Google Play es verlangt) aus [Sable/android-platforms](https://github.com/Sable/android-platforms)
- `dx` von Maven Central (`com.jakewharton.android.repackaged:dalvik-dx`)
- `apksig` von Maven Central (`com.android.tools.build:apksig`)

Daraus: `javac` gegen `android.jar`, `dx` macht `classes.dex`, das Skript schreibt das binäre `AndroidManifest.xml` und eine `resources.arsc` mit dem Symbol selbst (ohne aapt2), packt alles mit 4-Byte-Ausrichtung und signiert mit Signaturschema v2.

`python tools/build.py --unsigned` baut nur `build/unsigned.apk`, ohne Schlüssel.

`python tools/build.py --bundle` baut zusätzlich das App Bundle `build/ScreenshotMarker-<version>.aab` für Google Play. Dafür lädt das Skript noch `aapt2` (Google Maven, passend zum Betriebssystem) und `bundletool` (GitHub): `aapt2 convert` bringt Manifest und Ressourcen der fertigen APK ins Protobuf-Format der Bundles, `bundletool` packt das Modul, `jarsigner` aus dem JDK signiert es mit demselben Schlüssel.

### Signaturschlüssel

Signiert wird mit `keystore/screenshot-marker.p12` (Alias `marker`), das Passwort steht in `keystore/password.txt`. Alternativ `SCREENSHOT_MARKER_KEYSTORE` und `SCREENSHOT_MARKER_KEYSTORE_PASSWORD` setzen. Beides ist in `.gitignore` und gehört nicht ins Repo.

Ein Update installiert sich nur über eine vorhandene App, wenn es mit **demselben Schlüssel** signiert ist. Geht der Schlüssel verloren, muss die App vor dem nächsten Update deinstalliert werden. Also gut aufheben, zum Beispiel im Passwortmanager.

### Neue Version

Wie bei ZumDiktat! für Android: zwei Kanäle im App-Store, gesteuert über die Branches.

| Branch | Kanal im App-Store | Version |
|---|---|---|
| `beta` | `beta` | jede Beta erhöht die dritte Zahl: 1.2.1, 1.2.2 … |
| `main` | `stable` | ein Release erhöht die zweite: 1.3.0 |

1. Auf einem Feature-Branch arbeiten, in `tools/build.py` `VERSION_NAME` setzen, immer dreistellig (`1.2.1`): der App-Store kennt nur solche Versionen. `VERSION_CODE` ergibt sich daraus (1.2.1 → 10201), eine neuere Version installiert sich also immer über eine ältere.
2. Pull Request nach `beta`. Nach dem Merge baut `.github/workflows/apk.yml` die signierte APK und veröffentlicht sie im Kanal `beta`.
3. Ist die Beta gut: `VERSION_NAME` auf das Release setzen (`1.3.0`), Pull Request `beta` → `main`. Nach dem Merge landet sie im Kanal `stable`, und die Seite auf kuehnert.online zeigt sie von selbst an.

Pushes ohne erhöhte Version (Doku, README) veröffentlichen nichts und bleiben grün (`--if-new`). Jeder andere Push und jeder Pull Request baut nur die APK als Artefakt `ScreenshotMarker-apk`.

Einmalig auf GitHub als Secrets hinterlegen:

```bash
base64 -w0 keystore/screenshot-marker.p12 | gh secret set ANDROID_KEYSTORE -R kuehnert/ScreenshotMarker
gh secret set ANDROID_KEYSTORE_PASSWORD -R kuehnert/ScreenshotMarker < keystore/password.txt
gh secret set APPSTORE_TOKEN -R kuehnert/ScreenshotMarker
```

`APPSTORE_TOKEN` ist der Upload-Schlüssel für das Programm `screenshot-marker` von der Admin-Seite des App-Stores.

Unter Windows (PowerShell) den Base64-Text für `ANDROID_KEYSTORE` in die Zwischenablage holen: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("keystore\screenshot-marker.p12")) | Set-Clipboard`

Von Hand geht es auch: `python tools/build.py`, dann mit `APPSTORE_TOKEN` in der Umgebung

```bash
curl -fsSL https://store.kuehnert.online/publish.mjs -o publish.mjs
node publish.mjs publish --app screenshot-marker --version 1.2.0 --channel stable --file apk:android:build/ScreenshotMarker-1.2.0.apk
```

### Google Play (interner Test)

Wie bei ZumDiktat! für Android: Ein Tag `vX.Y.Z` (gleich `VERSION_NAME`) oder „Run workflow“ mit dem Haken „play“ baut die APK und das App Bundle, legt das Bundle als Artefakt `ScreenshotMarker-aab` ab und lädt es mit dem Secret `PLAY_SERVICE_ACCOUNT_JSON` (Dienstkonto der Play Console als JSON) in den internen Test. Beim ersten Release in der Play Console den bestehenden Schlüssel `screenshot-marker.p12` als App-Signaturschlüssel hochladen (pepk), damit Play- und App-Store-Version sich gegenseitig ersetzen.

## Versionen

| Version | |
|---|---|
| 1.3.0 | Erstes Release im Kanal `stable`: Zuschneiden mit Antippen, Eng, Quadrat, Lücken und Einrasten (der Inhalt von 1.2.0, die nie veröffentlicht wurde); Beta- und Stable-Kanal |
| 1.2.1 | Erste Beta im Kanal `beta` |
| 1.2.0 | Zuschneiden: Bereich per Antippen erkennen, Eng, Quadrat, Lücken herausschneiden, Einrasten an Linien im Bild |
| 1.1 | Radierer mit drei Modi, Farben per langem Druck änderbar, deutlich dickere Strichstärken, Rückgängig auch für Radieren und Löschen |
| 1.0 | Marker, Stift, Pfeil, Rahmen, Kreis in sechs Farben, Zoomen, Speichern und Teilen |
