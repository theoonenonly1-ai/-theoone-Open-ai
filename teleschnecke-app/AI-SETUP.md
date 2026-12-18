# Teleschnecke – KI-Avatar aktivieren

Die Android-/iPhone-App enthält jetzt die UI-Anbindung an den Avatar-Endpunkt.

## 1. Backend auf Vercel bereitstellen

Ein Vercel-Projekt mit Root Directory `teleschnecke-api` erstellen. Die Funktion liegt unter `api/generate-avatar.ts`.

Server-Variable in Vercel:
- `OPENAI_API_KEY` = API-Key eines OpenAI-API-Projekts mit aktivierter Bildgenerierung

Optional:
- `TELESCHNECKE_API_TOKEN` derzeit **nicht setzen**, da die mobile App noch keine Token-Verwaltung besitzt. Ein ungeschützter öffentlicher Endpunkt ist nur für private Tests mit Kostenlimit vertretbar, nicht für einen öffentlichen Launch.

Nach dem Deployment die Backend-Adresse testen: `https://DEIN-BACKEND.vercel.app/api/generate-avatar`. Ein GET-Aufruf muss mit HTTP 405 antworten; das bestätigt nur, dass die Funktion erreichbar ist, nicht dass die Bildgenerierung erfolgreich läuft.

## 2. Mobile App verbinden

Beim EAS-Build die Expo-Variable setzen:

`EXPO_PUBLIC_TELESCHNECKE_API_URL=https://DEIN-BACKEND.vercel.app`

Danach eine neue APK erstellen. Die Variable muss bereits während des Builds vorhanden sein.

## 3. Ablauf

Foto auswählen → Stil/Ausdruck/Zubehör einstellen → „Foto mit KI in eine Teleschnecke verwandeln“ → Server → OpenAI-Bildgenerierung → fertiges Bild wird als Avatar-Vorschau übernommen → Kontakt speichern.

Der OpenAI-Key bleibt ausschließlich auf dem Server und wird nicht in die App eingebaut.

## 4. Datenschutz und Betrieb

Bei der KI-Funktion wird das ausgewählte Foto an den konfigurierten Server und den Bilddienst übertragen. Vor Tests mit fremden Personen deren Einwilligung einholen. Vor einem öffentlichen Launch sind mindestens echte Geräteauthentifizierung, Rate-Limiting, Kostenlimits, Missbrauchsschutz und eine aktualisierte Datenschutzerklärung erforderlich. Die aktuelle optionale Token-Prüfung im Backend ist noch nicht mit einer sicheren Token-Ausgabe/-Speicherung in der App verbunden.
