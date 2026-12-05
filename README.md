# Gefahrenmatrix

Die **Gefahrenmatrix** ist eine App für iPhone und iPad, mit der Einsatzkräfte Gefahren an der Einsatzstelle schnell per Fingertipp erfassen, ergänzende Notizen festhalten und das Ergebnis als PDF im Format DIN A4 weitergeben können.

Die Matrix folgt dem bekannten Schema der Gefahren der Einsatzstelle (A-C-E-Schema): Atemgifte, Angstreaktion, Ausbreitung, Atomare Strahlung, Chemische Stoffe, Erkrankung/Verletzung, Explosion, Elektrizität und Einsturz.

## Funktionen

- **Matrix zum Anklicken:** Felder durch Antippen markieren und wieder abwählen.
  - Oben wird festgehalten, welche Gefahren erkannt sind (A, C, E).
  - Darunter wird festgehalten, welche Gefahren für Menschen, Tiere, Umwelt und Sachwerte abgewehrt werden müssen und wovor sich die Einsatzkräfte (Mannschaft) schützen müssen.
- **Gesperrte Felder:** Felder, in denen nichts eingetragen werden kann, sind dunkelrot schraffiert und lassen sich nicht antippen.
- **Freie Zeilen:** Einzelne Zeilen können selbst beschriftet werden.
- **Einsatzstichwort:** Ein eigenes Feld oberhalb der Matrix. Das Stichwort erscheint als Überschrift im PDF.
- **Drei Reiter:** Mit dem Umschalter wechseln Sie zwischen **Notizen**, **Lagekarte** und **Matrix**. Die App öffnet mit dem zuletzt benutzten Reiter.
- **Notizzettel:** Karierter Zettel für freien Text.
- **Bilder in den Notizen:** Fotos mit der Kamera aufnehmen oder aus den Fotos des Geräts wählen. Die Bilder erscheinen als Vorschau unter dem Notizzettel, lassen sich antippen (Vollbild) und löschen. Im PDF werden sie auf eigenen DIN-A4-Seiten ausgegeben (vier Bilder pro Seite).
- **PDF-Export im Format DIN A4:**
  - Seite 1 enthält Überschrift, Matrix und, falls vorhanden, den Beginn der Notizen.
  - Längere Notizen laufen automatisch auf weitere DIN-A4-Seiten.
  - Die Lagekarte folgt auf einer eigenen Seite: der aktuelle Kartenausschnitt mit allen gesetzten Taktischen Zeichen und Beschriftungen. In den Einstellungen lässt sich festlegen, ob sie immer oder nur bei gesetzten Zeichen ausgegeben wird.
  - Angehängte Bilder folgen auf weiteren Seiten.
  - Jede Seite trägt die Seitenzahl („Seite X von Y“).
  - Der Notizzettel erscheint nur im PDF, wenn etwas eingetragen wurde.
  - Der Dateiname enthält Stichwort und Datum.
- **Vorschau, Teilen und Sichern:** Das fertige PDF lässt sich in der App ansehen, mit anderen Apps teilen (AirDrop, Mail, Nachrichten usw.) und in der Dateien-App speichern.
- **Lagekarte mit Apple Karten:** Mittlerer Reiter zwischen Notizen und Matrix.
  - Karte als Standard-, Satelliten- oder Hybridansicht, mit Adresssuche und Standortknopf.
  - Über **Zeichen** wählen Sie aus über 1000 Taktischen Zeichen (Suche und Kategorien) und setzen sie durch Antippen der Karte. Danach lassen sie sich verschieben, vergrößern, beschriften und löschen.
  - Kartenausschnitt und Zeichen werden automatisch gespeichert.
- **Einstellungen (Zahnrad):** Legen Sie fest, ob alle Organisationen oder nur eine Auswahl (z. B. Feuerwehr, THW, Rettungswesen) in der Zeichenauswahl angezeigt werden. Alle weiteren stehen unter „Weitere“. Die Reihenfolge der Organisationen lässt sich per Ziehen ändern.
- **Automatisches Speichern:** Alle Eingaben bleiben beim Schließen der App erhalten.
- **Zurücksetzen:** Mit einem Fingertipp werden Markierungen, Beschriftungen, Stichwort und Notizen gelöscht.
- **Rotes Farbschema:** Gut lesbar und unabhängig von der Hell/Dunkel-Einstellung des Geräts.

## Datenschutz

Die App erhebt, speichert und übermittelt keine personenbezogenen Daten. Alle Eingaben und Notizbilder bleiben lokal auf dem Gerät; auf die Kamera und die Fotos greift die App nur auf Ihre Veranlassung zu. Für die Lagekarte werden Kartenkacheln und die Adresssuche von Apple Karten geladen, der Standort wird nur nach Ihrer Freigabe verwendet. Es gibt keine Nutzerkonten, keine Werbung und keine Tracking- oder Analysedienste. Details siehe [Datenschutzerklärung](datenschutz.md).

## Technik

- Entwickelt mit **SwiftUI** (Swift), Zielplattformen iPhone und iPad.
- Speicherung der Eingaben lokal über `UserDefaults`, Notizbilder als verkleinerte JPEG-Dateien im Application-Support-Ordner (ImageIO).
- Bildauswahl mit `PhotosPicker` (PhotosUI), Kamera über `UIImagePickerController`.
- PDF-Erzeugung mit `ImageRenderer` und Core Graphics, Seitenumbruch der Notizen mit Core Text.
- Lagekarte mit MapKit (SwiftUI `Map`), Adresssuche mit `MKLocalSearch`.
- Vorschau mit PDFKit, Teilen mit `ShareLink`, Sichern mit `fileExporter`.
- Der App-Code liegt in `GefahrenmatrixApp.swift`, das Zeichenverzeichnis in `ZeichenKatalog.swift`, die Bilder in `Zeichen.xcassets`.

## Projekt einrichten

1. In Xcode ein neues iOS-Projekt (App, Oberfläche SwiftUI) anlegen.
2. Die automatisch erzeugten Swift-Dateien löschen und `GefahrenmatrixApp.swift` hinzufügen.
3. Unter *Supported Destinations* iPhone und iPad aktivieren.
4. Das App-Icon im Asset-Katalog unter `AppIcon` hinterlegen. Außerdem `ZeichenKatalog.swift` und `Zeichen.xcassets` zum Projekt hinzufügen und unter *Info* den Eintrag *Privacy – Location When In Use Usage Description* (Text z. B. „Zeigt Ihren Standort auf der Lagekarte an.“) ergänzen. Für die Kamera zusätzlich *Privacy – Camera Usage Description* (Text z. B. „Nimmt Fotos für die Notizen auf.“).
5. Unter *Signing & Capabilities* ein Team und eine eigene Bundle-ID einstellen.
6. Gerät oder Simulator wählen und mit ⌘R starten.

## Taktische Zeichen

Die Taktischen Zeichen stammen aus dem Zeichensatz [Taktische-Zeichen von Jonas Köritz](https://github.com/jonas-koeritz/Taktische-Zeichen). Die fertigen Zeichen sind laut Autor gemeinfrei (CC0 1.0), die Vorlagen stehen unter CC BY 4.0. Für die App wurden die Zeichen aus den Vorlagen als PNG erzeugt (Asset-Katalog `Zeichen.xcassets`, Verzeichnis in `ZeichenKatalog.swift`).

## Support

Fragen, Fehler oder Anregungen: siehe [Support](support.md).

## Hinweis

Die App ist ein Hilfsmittel und ersetzt nicht die Lagebeurteilung durch die Einsatzkräfte.
