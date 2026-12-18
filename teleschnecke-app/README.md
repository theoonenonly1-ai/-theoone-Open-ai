# Teleschnecke

Eigenständige Android-/iPhone-App für persönliche Teleschnecken-Kontakt-Avatare.

## Aktueller V1-Funktionsumfang

- Foto aus der Gerätebibliothek auswählen
- Live-Vorschau eines individuell gestalteten Schnecken-Avatars mit dezenter Idle-Animation
- stilabhängige visuelle Details für Pirat, Steampunk, Fantasy und futuristische Varianten
- fünf Grundstile: Klassisch, Pirat, Steampunk, Futuristisch und Fantasy
- verschiedene Schneckenhaus- und Körperfarben
- Gesichtsausdrücke und Augenvarianten
- Zubehör: Brille, Monokel, Schal und Hut
- Kontakte manuell mit Name und Telefonnummer verwalten
- Kontaktliste durchsuchen
- Avatare lokal auf dem Gerät speichern, bearbeiten und löschen
- Vorschau einer Anrufansicht mit dem Kontakt-Avatar
- ausgehenden Anruf über die native Telefon-/Dialer-Funktion starten
- keine Konten, Werbung, Analytics oder Foto-Uploads

## Aktuelle UI-Ausbaustufe

Die Avatar-Figur besitzt eine dezente Schwebeanimation. Die gewählten Stile erhalten eigene Shell-Akzente und Embleme; die Kontaktliste kann nach Name oder Telefonnummer durchsucht werden. Die Anrufansicht ist als hochwertige In-App-Vorschau gestaltet.

## Android-Build

Das Projekt verwendet Expo SDK 57 und EAS Build.

1. Repository klonen und in den App-Ordner wechseln:
   `cd teleschnecke-app`
2. Expo/EAS anmelden:
   `npx eas-cli@latest login`
3. Test-APK erzeugen:
   `npx eas-cli@latest build --platform android --profile preview`
4. Nach Abschluss den APK-Link aus dem EAS-Build-Dashboard auf dem Android-Gerät öffnen und installieren.

Das Profil `preview` ist in `eas.json` auf eine installierbare APK für interne Tests ausgelegt. Für den Build wird ein Expo/EAS-Konto benötigt. Die APK ist erst vorhanden, wenn EAS den Build tatsächlich erfolgreich abgeschlossen hat.

## Technische Grenzen von V1 – ausdrücklich

- Die App ersetzt noch nicht den Android-System-Anrufbildschirm.
- Sie fängt eingehende Mobilfunkanrufe noch nicht ab und zeigt dabei nicht automatisch den Teleschnecken-Avatar.
- Die Anrufansicht innerhalb der App ist eine Vorschau; beim Start eines echten Anrufs wird die native Telefon-App geöffnet.
- Kontakte werden in V1 manuell in der App angelegt; ein Import aus dem Android-Adressbuch ist noch nicht integriert.
- Das gewählte Foto wird derzeit als lokales Gesichtsbild im Avatar-Layout angezeigt. Eine echte KI-gestützte Umwandlung des Fotos in eine vollständig gezeichnete Schneckenfigur ist nicht Bestandteil von V1.
- Es gibt keine automatische Gesichtserkennung oder Face-Scan-Funktion.

Diese Grenzen sind bewusst dokumentiert, damit die App keine Funktionen verspricht, die technisch noch nicht eingebaut sind.

## Datenschutz

Avatare und Foto-URIs werden lokal auf dem Gerät gespeichert. V1 sendet keine Fotos an einen Server. Die App fordert keine Telefon-Berechtigung zum direkten Wählen an, sondern öffnet nach Nutzeraktion die native Telefonfunktion.

Vor einer Veröffentlichung müssen die Platzhalter in `privacy.html` und `terms.html` mit den tatsächlichen Betreiberangaben ergänzt und unter einer erreichbaren HTTPS-Adresse veröffentlicht werden.

## Projektstruktur

- `App.tsx` – aktive App-Oberfläche und lokale Avatar-Erstellung
- `src/types.ts` – Avatar-Datenmodell und Auswahloptionen
- `src/storage.ts` – lokale Speicherung mit AsyncStorage
- `app.json` – Expo-/Android-/iOS-Konfiguration
- `eas.json` – Cloud-Build-Profile
- `BUILD-AND-STORE.md` – Build- und Release-Anleitung

`AppAI.tsx` bleibt als Kompatibilitäts-Export erhalten und verweist auf die stabile lokale App. Die aktive Expo-Einstiegsdatei `index.ts` lädt direkt `App.tsx`.
