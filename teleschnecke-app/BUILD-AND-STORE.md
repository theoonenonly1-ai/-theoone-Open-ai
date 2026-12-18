# Teleschnecke – Android Cloud Build

## Test-APK

Voraussetzungen: Node.js und ein Expo/EAS-Konto.

```bash
cd teleschnecke-app
npx eas-cli@latest login
npx eas-cli@latest build --platform android --profile preview
```

Das Profil `preview` in `eas.json` erzeugt eine intern verteilbare APK. Nach erfolgreichem Build stellt EAS einen Installationslink bereit.

## Store-Build

```bash
npx eas-cli@latest build --platform android --profile production
```

Vor Veröffentlichung:
- finale App-Icon-Dateien einsetzen;
- Datenschutz- und Nutzungsbedingungen mit echten Betreiberangaben veröffentlichen;
- Google-Play-Entwicklerkonto verbinden;
- Build auf mehreren realen Android-Geräten testen;
- Store-Metadaten und Screenshots vorbereiten.

## Funktionsumfang und Grenzen

V1 erstellt und verwaltet eigene Teleschnecken-Avatare lokal, ordnet sie manuell angelegten Kontakten zu und kann die native Telefon-App für ausgehende Anrufe öffnen.

V1 ersetzt nicht den Android-System-Anrufbildschirm, erkennt keine eingehenden Mobilfunkanrufe und importiert noch keine Systemkontakte. Die Fotoaufnahme wird lokal in das Avatar-Layout eingesetzt; eine echte generative Foto-zu-Schnecke-Transformation ist noch nicht enthalten.

Für eine spätere Android-Telecom-Integration sind eine native Implementierung, zusätzliche Berechtigungen, Geräte-/Versionsprüfungen und umfassende Tests erforderlich. Diese Funktion darf nicht als vorhanden beworben werden.
