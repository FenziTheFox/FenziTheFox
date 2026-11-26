# CaseLog – Beweise sichern, bevor sie weg sind

![CaseLog](../bilder/caselog/vorstellungsgrafik.png)

**Android-App** · Expo / React Native · TypeScript · SQLite · MapLibre
**Stand:** November 2026 im geschlossenen Test bei Google Play, Pilot mit einem Handwerksbetrieb in Vorbereitung
**Webseite:** [fenzithefox.github.io/caselog-web](https://fenzithefox.github.io/caselog-web/)

[← Zurück zur Übersicht](../README.md)

---

## Das Problem

Nach einem Unfall, bei einem Wasserschaden oder bei der Wohnungsübergabe zählt, was man **sofort** festhält. Genau dann ist man aber gestresst, und später fehlt das entscheidende Foto, die Uhrzeit oder die Unterschrift. Außerdem lassen sich Fotos und Notizen im Nachhinein leicht verändern, deshalb ist ihr Beweiswert umstritten.

## Die Lösung

CaseLog führt **Schritt für Schritt** durch die Dokumentation, mit einem Schritt pro Bildschirm. Am Ende wird der Bericht **versiegelt** und als PDF geteilt.

| Startseite | Eckdaten | Raum für Raum | Unterschriften | Teilen |
|---|---|---|---|---|
| ![](../bilder/caselog/1-startseite.png) | ![](../bilder/caselog/2-wohnungsuebergabe-eckdaten.png) | ![](../bilder/caselog/3-raum-fuer-raum.png) | ![](../bilder/caselog/4-unterschriften.png) | ![](../bilder/caselog/5-teilen.png) |

**Neun Protokolltypen**, aufgebaut aus wiederverwendbaren Bausteinen (Fotos mit Checkliste, Formular, Gegenstandsliste, Unterschriften, Karte):
Verkehrsunfall · Mietwagen · Sturz & Verletzung · Wohnungsübergabe · Mangel · Einbruch & Diebstahl · Etwas ist kaputt · Freies Protokoll · **Vor-Ort-Termin für Handwerksbetriebe**

## Interessante Entscheidungen

**Alles lokal, kein Konto.**
Berichte und Fotos liegen nur in einer SQLite-Datenbank auf dem Handy. Es gibt keinen Server, keine Anmeldung und keine Analyse-Dienste. Das ist einfacher zu betreiben und ein klares Argument beim Datenschutz.

**Versiegelte Berichte.**
Beim Abschließen entsteht eine SHA-256-Prüfsumme über den Inhalt und alle Fotos. Danach blockieren **Datenbank-Trigger** jede Änderung, nicht nur die Oberfläche. Ergänzungen sind möglich, aber nur als neue Version mit Verlauf. Beim Öffnen eines Berichts prüft die App, ob Bericht und Fotos noch zur Prüfsumme passen.

**Das Originalfoto bleibt unverändert.**
Markierungen (Pfeil, Kreis, Stift) liegen als eigene Ebene über dem Foto und erscheinen im PDF als Vektorgrafik mit dem Hinweis „Markierung ergänzt“.

**Freischaltcodes ohne Server.**
Betriebe schalten den Vor-Ort-Termin mit einem Code frei. Der Code ist digital signiert (Ed25519) und wird **offline** in der App geprüft. Er enthält Firmenname und Laufzeit, gilt auf beliebig vielen Handys eines Betriebs und kommt per Link: antippen, bestätigen, fertig. Der Briefkopf mit Logo wird beim Anlegen eines Termins eingefroren und mitversiegelt.

**Paket fürs Büro.**
Auf Wunsch entsteht statt des PDFs ein ZIP-Paket mit Fotos nach Raum, einer CSV-Liste mit Prüfsummen und den Eckdaten als JSON für die spätere automatische Ablage. Das ZIP wird ohne zusätzliche Bibliothek direkt auf das Handy geschrieben.

**Karte ohne Google.**
Unfallort und Skizze mit Pfeilen laufen über MapLibre mit OpenFreeMap und Satellitenbildern, ohne API-Schlüssel und ohne Kosten.

**Datenbank-Updates, die nichts kaputt machen.**
Neue Funktionen kommen nur über angehängte Migrationen dazu. Jede wird gegen eine Kopie der alten Datenbank getestet. Das Prüfsummen-Format ist so erweitert, dass alle bisher versiegelten Berichte gültig bleiben.

## Was dabei schwierig war

- **Karten luden minutenlang nicht** in Netzen, die IPv6-Adressen ohne IPv6-Internet verteilen. Die Lösung war ein eigenes Build-Plugin, das IPv4 bevorzugt: von rund 30 auf rund 1,5 Sekunden.
- **App-Größe:** Die erste Testversion hatte 175 MB, die Hälfte davon Code für PC-Emulatoren. Nach der Aufteilung nach Prozessorart und mit App Bundle lädt ein Handy heute rund 21 MB.
- **Tastatur verdeckt Eingabefelder** ab Android 15. Das ist einmal zentral für alle Schritte gelöst, ebenso automatisches Speichern, damit beim Zurückgehen nichts verloren geht.

## Der Weg in den Store

Builds über EAS, Datenschutzerklärung auf eigener Webseite, Play Console mit Datensicherheit, Inhaltseinstufung und Zugang für die Google-Prüfer, dann interner Test, geschlossener Test mit 12 Testern über 14 Tage danach ein Pilot mit einem Betrieb aus dem Baugewerbe, der den Vor-Ort-Termin im Alltag einsetzen soll.

## Wie die App entstanden ist

CaseLog habe ich mit KI-Unterstützung umgesetzt ([Claude Code](https://claude.com/claude-code)). Von mir kommen die Idee, die Anforderungen, die Gestaltung der Abläufe und alle Produktentscheidungen: welche Protokolle, was versiegelt wird, wie Betriebe freigeschaltet werden, was bewusst *nicht* gebaut wird. Außerdem teste ich auf dem eigenen Gerät und arbeite mit Testern und dem Pilotkunden. Den Quellcode halte ich privat.

[← Zurück zur Übersicht](../README.md)
