<p align="center"><img src="assets/readme/icon-v2.png" width="88" height="88" alt="NFC Studio"></p>

<h1 align="center">NFC Studio</h1>

<p align="center"><strong>Lesen. Verstehen. Schreiben.</strong></p>
<p align="center">Praktische NFC-Werkzeuge für Android.</p>

<p align="center"><a href="https://play.google.com/store/apps/details?id=com.hienao.nfc.studio&utm_source=github&utm_campaign=read_write_de">Bei Google Play herunterladen</a> · <a href="https://apps.51cloud.de/de/nfc-studio/">Website</a></p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · Deutsch · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.id.md">Bahasa Indonesia</a> · <a href="README.ar.md">العربية</a> · <a href="README.ru.md">Русский</a></p>

<p align="center">
  <a href="assets/readme/en-US/read.png"><img src="assets/readme/en-US/read.png" width="31%" alt="NFC Studio — read tags on phone"></a>
  <a href="assets/readme/en-US/write.png"><img src="assets/readme/en-US/write.png" width="31%" alt="NFC Studio — write tags on phone"></a>
  <a href="assets/readme/en-US/tools.png"><img src="assets/readme/en-US/tools.png" width="31%" alt="NFC Studio — tools on phone"></a>
</p>

<p align="center"><a href="assets/readme/en-US/tablet.png"><img src="assets/readme/en-US/tablet.png" width="72%" alt="NFC Studio — write tags on tablet"></a></p>

<p align="center"><sub>App-Vorschau für Smartphone und Tablet. Zum Vergrößern anklicken; Darstellung und Verfügbarkeit können je nach Version variieren.</sub></p>

## NFC-Tags im Alltag

NFC Studio zeigt Technologien, Kapazität, Schreibstatus und NDEF-Datensätze. Schreibe Text, Links, WLAN-Daten oder Kontakte auf kompatible Tags und prüfe das Ergebnis durch erneutes Lesen. Verlauf, Vorlagen und benannte Tags bleiben auf deinem Gerät; ein Konto ist nicht nötig. Unterstützte QR-Inhalte lassen sich importieren, lokale Daten als JSON exportieren und importieren.

> **Nur mit Berechtigung**
>
> Lesewerkzeuge umgehen keinen Schutz. Diagnose-JSON kann NDEF-Rohdaten und auf Wunsch die vollständige UID enthalten. Mit eigenen Zugangsdaten freigegebene MIFARE Classic-Sektoren (Pro) und NTAG213/215/216-Seiten lesen, zwei Ergebnisse vergleichen und Klartextexporte prüfen. NFC-V-Blöcke und Ultralight EV1-Seiten ansehen. Jede ISO-DEP-APDU einzeln bestätigen und nur an autorisierte Testkarten senden. Befehle können die Karte ändern oder sperren.
>
> Das autorisierte Lesen von NTAG-Seiten ist ohne Pro möglich. Authentifiziertes Schreiben erfordert Pro, gültige Zugangsdaten und einen kompatiblen Tag.

[WLAN für Gäste](https://apps.51cloud.de/de/nfc-studio/#section-2-de) · [Speisekarte am Tisch verlinken](https://apps.51cloud.de/de/nfc-studio/#section-3-de) · [Digitale Visitenkarte](https://apps.51cloud.de/de/nfc-studio/#section-4-de) · [Warum lässt sich der Tag nur lesen?](https://apps.51cloud.de/de/nfc-studio/#section-5-de)

[Stapelverarbeitung mit Pro · Google Play](https://play.google.com/store/apps/details?id=com.hienao.nfc.studio&utm_source=github&utm_campaign=batch_de)

## Loslegen

1. Installiere die App auf einem NFC-fähigen Gerät mit Android 7.0 oder neuer.
2. Aktiviere NFC und halte einen Tag an die Antenne, während die App im Vordergrund geöffnet ist.
3. Prüfe den Inhalt. Verwende zum Schreiben einen kompatiblen beschreibbaren Tag und halte ihn bis zum Ende der Überprüfung still.

Die Unterstützung hängt von Version, Hardware, Kapazität und Zugriffsschutz ab. Die App klont keine UID, extrahiert keine Schlüssel und umgeht keine Authentifizierung. Datenkopien bilden keine geschützten Zugangsdaten nach.

## Kostenlos und Pro

Lesen, normales NDEF-Schreiben, Prüfung, Verlauf, Vorlagen und JSON-Sicherung sind kostenlos. Pro bietet Stapelschreiben, Vergleich, CSV/PDF-Berichte, unterstütztes authentifiziertes Schreiben und NTAG21x/MIFARE-Classic-Werkzeuge. Während Pro aktiv ist, werden keine Werbebanner angezeigt.

In der Haupt-App kannst du eine siebentägige Testphase selbst starten oder Pro einmalig dauerhaft kaufen. Die Testphase erfordert keine Zahlung und endet ohne automatische Abbuchung. Das Jahresabo verlängert sich automatisch, sofern es nicht in Google Play gekündigt wird. Verfügbare Pläne und lokale Preise erscheinen vor dem Kauf. Käufe mit dem ursprünglichen Play-Konto wiederherstellen.

## Daten und Hilfe

Tag-Inhalte werden lokal verarbeitet. Vollständige UID-Anzeige und Speicherung vollständiger Inhalte sind standardmäßig aus. Lese-/Schreibverlauf wird 30 Tage aufbewahrt; ältere Einträge entfernt die App beim Start. Vorlagen und gespeicherte Tags bleiben bis zur Löschung. Nutzungsanalyse und Absturzberichte sind optional und standardmäßig aus. Werbung, Zahlungen und ML-Kit-Diagnosen können Google-Dienste nutzen; Pro entfernt nicht alle SDKs.

App und Einführungen unterstützen Englisch, Chinesisch, Japanisch, Deutsch, Spanisch, Portugiesisch, Indonesisch, Arabisch und Russisch. Anleitungen: [Englisch](docs/getting-started.md), [vereinfachtes Chinesisch](docs/zh-CN/getting-started.md). FAQ: [Englisch](docs/faq.md), [vereinfachtes Chinesisch](docs/zh-CN/faq.md).

[Fehler melden](https://github.com/hienao/NFC-Studio/issues/new?template=bug_report.yml) oder [Funktion vorschlagen](https://github.com/hienao/NFC-Studio/issues/new?template=feature_request.yml), bitte auf Englisch oder Chinesisch. Keine UIDs, persönlichen Inhalte, Passwörter, Schlüssel oder echten Sicherungen veröffentlichen. [Mitwirken (EN/ZH)](CONTRIBUTING.md) · [Änderungen (EN/ZH)](CHANGELOG.md).

Dieses Repository enthält Produktinformationen, Dokumentation und Feedback. Der App-Quellcode ist privat; es wird keine Open-Source-Lizenz für App oder Medien erteilt.

[Website (EN/ZH/JA/DE)](https://apps.51cloud.de/de/nfc-studio/) · [Datenschutz (EN/ZH/JA/DE)](https://hienao-apps.pages.dev/de/nfc-studio/privacy/) · [Support](mailto:shiwentao666@gmail.com)
