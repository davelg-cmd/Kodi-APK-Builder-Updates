# Kodi APK Builder

<p align="center">
  <img src="https://raw.githubusercontent.com/davelg-cmd/Kodi-APK-Builder-Updates/main/images/kodi-apk-builder-icon.svg" alt="Kodi APK Builder App Icon" width="220">
  <br>
  <strong>Deine Kodi-APK. Direkt auf Android erstellt.</strong><br>
  Kodi anpassen und als installierbare APK bereitstellen – ohne Android Studio auf dem Smartphone.
</p>

<p align="center">
  <a href="https://github.com/davelg-cmd/Kodi-APK-Builder-Updates/releases/latest"><img alt="Latest Release" src="https://img.shields.io/badge/Build-35-E8873A?style=for-the-badge"></a>
  <a href="https://github.com/davelg-cmd/Kodi-APK-Builder-Updates/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/davelg-cmd/Kodi-APK-Builder-Updates/total?style=for-the-badge&color=343A40"></a>
  <img alt="Android" src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white">
  <img alt="Status" src="https://img.shields.io/badge/Status-Release%20Candidate-orange?style=for-the-badge">
</p>

## Jetzt herunterladen

<p align="center">
  <a href="https://github.com/davelg-cmd/Kodi-APK-Builder-Updates/releases/latest/download/Kodi.APK.Builder.apk"><strong>⬇ Kodi APK Builder herunterladen</strong></a>
  <br>
  <sub>Android-Installationsdatei · ca. 9 MB · Release-Version 0.9.0-rc1 · Build 35</sub>
</p>

Die jeweils aktuelle APK liegt im Bereich [Releases](https://github.com/davelg-cmd/Kodi-APK-Builder-Updates/releases). Die Datei wird signiert bereitgestellt.

## Was ist der Kodi APK Builder?

Der Kodi APK Builder ist eine native Android-App, mit der sich eine angepasste Kodi-APK direkt auf einem Android-Gerät erstellen lässt. Der Build-Ablauf übernimmt die notwendigen Anpassungen an der APK, einschließlich Manifest- und Bootstrap-Schritten, und stellt anschließend eine installierbare Datei bereit.

Das Projekt richtet sich an Kodi-Nutzer, die ihren APK-Build mobil erstellen möchten – ohne dafür einen Desktop-PC und Android Studio zu benötigen.

## Funktionen

- **APK-Erstellung direkt auf Android** – der Build-Prozess wird über die App gestartet.
- **Kodi-APK anpassen** – notwendige Manifest- und Bootstrap-Schritte werden beim Erstellen berücksichtigt.
- **Benutzerfreundliche Oberfläche** – dunkles Premium-Design mit Anthrazit sowie Kupfer-/Orange-Akzenten.
- **Darstellung wählen** – Hell-, Dunkel- oder Systemdarstellung über die Einstellungen.
- **Integrierte Hilfe** – kurze Erläuterungen zur App und ihren Einstellungen.
- **Updateprüfung in der App** – nach neuen Versionen suchen und verfügbare Updates laden.
- **Signierte Releases** – die Builder-App wird als Release-APK mit dauerhaftem Signaturschlüssel gebaut.
- **Öffentliche Downloads** – fertige Versionen werden hier im Repository unter Releases veröffentlicht.

> Bei der Installation eines Updates bestätigt Android weiterhin den systemeigenen Installationsdialog. Eine stille Installation ist für normale Apps nicht vorgesehen.

## Installation

1. Die aktuelle **Kodi APK Builder.apk** über den Download-Link oben oder die [Releases-Seite](https://github.com/davelg-cmd/Kodi-APK-Builder-Updates/releases) herunterladen.
2. Die APK auf dem Android-Gerät öffnen.
3. Falls Android danach fragt, die Installation aus dieser Quelle erlauben.
4. Den Android-Installationsdialog bestätigen.
5. Die App starten und bei Bedarf über **Einstellungen → Nach Updates suchen** nach einer neueren Version suchen.

**Voraussetzung:** Android 10 oder neuer. Für das Installieren einer erzeugten APK muss Android gegebenenfalls die Installation aus der verwendeten Quelle erlauben.

## Wichtiger Hinweis zu Kodi

Die von der App erzeugte Kodi-App verwendet weiterhin den Paketnamen **`org.xbmc.kodi`**. Dieser Paketname ist für die Laufzeitkompatibilität von Kodi wichtig und darf nicht beliebig geändert werden.

Eine angepasste Kodi-APK kann deshalb nicht parallel zu einer vorhandenen Kodi-Installation mit demselben Paketnamen installiert werden. Vor dem Austausch unbedingt die eigenen Kodi-Einstellungen und Daten sichern. Eine Deinstallation der vorhandenen Kodi-App kann lokale Daten entfernen.

## Updates und Versionsinformationen

- [Aktuelle Releases und ältere Versionen](https://github.com/davelg-cmd/Kodi-APK-Builder-Updates/releases)
- [Update-Manifest (version.json)](./version.json)
- Die App fragt das öffentliche Manifest nach einer neueren Version ab.
- Die Installation eines Updates wird immer durch Android bestätigt.

## Projektaufbau

Dieses öffentliche Repository dient ausschließlich der Verteilung:

- veröffentlichte Builder-APKs
- GitHub-Releases und Versionshistorie
- öffentliches Update-Manifest
- öffentliches App-Icon für Präsentationen

Der Quellcode und die Build-Konfiguration bleiben im [privaten Entwicklungsrepository](https://github.com/davelg-cmd/KODi-Build-APK-creator) und werden hier nicht veröffentlicht.

## Sicherheit

- Signaturschlüssel und Passwörter werden nicht im öffentlichen Repository gespeichert.
- Vor Änderungen oder Neuinstallationen von Kodi bitte ein Backup erstellen.
- APKs nur aus den hier verlinkten offiziellen Releases beziehen.

## Support und Fehler melden

Bei Problemen bitte möglichst die Android-Version, das verwendete Gerät, die Builder-Version und eine genaue Beschreibung des Fehlers angeben. Keine Keystore-Dateien, Passwörter oder Zugriffstokens veröffentlichen.

---

<p align="center">
  <strong>Kodi APK Builder</strong><br>
  <sub>Built for Android · Releases & Updates über GitHub</sub>
</p>
