# Screenshot-Marker

Android-App ohne Gradle: Build mit `python tools/build.py` (Details in der README).

## Veröffentlichen – in allen Repos gleich

Release-Ablauf und Secret-Namen sind in allen App-Repos gleich, Vorbild ist `kuehnert/ZumDiktat-Mobil`. Nicht pro Repo davon abweichen; ändert sich etwas, in allen Repos gleich ändern.

- Kanäle im App-Store `store.kuehnert.online` über Branches, keine Tags: Push auf `beta` → Kanal `beta`, Push auf `main` → Kanal `stable`, mit `publish.mjs … --channel <kanal> --if-new`. Jeder andere Push und jeder PR baut nur das Artefakt.
- Ablauf: Feature-Branch → PR nach `beta` (jede Beta erhöht die dritte Zahl, 1.2.1, 1.2.2 …) → PR `beta` → `main` erhöht die zweite (1.3.0). Versionen immer X.Y.Z.
- Android-Secrets: `ANDROID_KEYSTORE` (PKCS12 als Base64), `ANDROID_KEYSTORE_PASSWORD`, bei Bedarf `ANDROID_KEY_ALIAS`; Upload-Schlüssel `APPSTORE_TOKEN`. Ohne Secrets nur bauen, nichts veröffentlichen, Warnung ausgeben.
