# Lagekarte Bern – Downloads

Öffentliches Download-Repository für die portable Offline-Lagekarte des Kantons Bern.
Der Quellcode wird separat verwaltet; dieses Repository enthält die fertigen Pakete.

- [Aktuelle Version v2.1.0](https://github.com/lazer8855/zs-karte-offline-releases/releases/tag/v2.1.0): Kommentare, Präsentationsansicht und lesbarer Änderungsverlauf. Kompatibel mit v2.0.0-Projekten.
- [Version v2.0.0](https://github.com/lazer8855/zs-karte-offline-releases/releases/tag/v2.0.0): Zeitverlauf, Erstellzeiten, kompakte Touch-Menüs und sofortige Farbwahl.
- [Bisherige Version v1.0.0](https://github.com/lazer8855/zs-karte-offline-releases/releases/tag/v1.0.0): bisheriger Teststand ohne Zeitverlauf.

## Verwenden

**Windows:** `Lagekarte-Bern-offline.zip` herunterladen, vollständig entpacken und `index.html` in Chrome oder Edge öffnen. Bei der Kartenauswahl den enthaltenen Ordner `bern` wählen. Keine Installation und kein Server erforderlich.

**Android:** `Lagekarte-Bern-Android-Webapp.zip` ist ein Paket zum Bereitstellen auf einem statischen HTTPS-Webserver. Danach in Chrome für Android öffnen, Karten lokal speichern und installieren. Kein Backend und keine Serverdatenbank erforderlich.

Beide Pakete enthalten Kartendaten, Suchdaten und Quellen-/Lizenzhinweise. `SHA256SUMS.txt` enthält die Prüfsummen. Kartenstand und Release-Datum sind unabhängig; der Stand ist im jeweiligen Paket vermerkt.

**Projektformat:** Version 2 verwendet Format 2 mit Zeitverlauf und öffnet keine Testprojekte aus Version 1. Es gibt keine Migration. Projekte immer separat sichern.

v1.0.0 und v2.0.0 wurden mit unveränderten Originaldateien übernommen. Neuere Versionen werden direkt hier veröffentlicht. Lokale Lageprojekte und private Archive sind nicht enthalten. Physische Einsatzabnahme der neuen Funktionen steht aus.
