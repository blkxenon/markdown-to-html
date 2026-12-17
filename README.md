# Markdown to HTML

![Version](https://img.shields.io/badge/Version-0.1.2-0078D4?labelColor=334155) ![Browser](https://img.shields.io/badge/Läuft_im-Browser-0078D4?labelColor=334155) ![Autor](https://img.shields.io/badge/Autor-Daniel._H-0891B2?labelColor=334155) [![GitHub](https://img.shields.io/badge/GitHub-blkxenon-0891B2?logo=github&logoColor=white&labelColor=334155)](https://github.com/blkxenon)

**Online nutzen: [blkxenon.github.io/markdown-to-html](https://blkxenon.github.io/markdown-to-html/)**

## Inhaltsverzeichnis

* [Zweck](#zweck)
* [Voraussetzungen](#voraussetzungen)
* [Ausführung](#ausführung)
  * [Online nutzen](#online-nutzen)
  * [Lokal nutzen](#lokal-nutzen)
  * [Ablauf](#ablauf)
* [Ausgabe und Sicherheit](#ausgabe-und-sicherheit)
* [Hinweise](#hinweise)
* [Haftungsausschluss](#haftungsausschluss)

<br>

## Zweck

Mit dieser Webseite lassen sich Markdown-Dateien (`.md`) im GitHub-Stil anzeigen, als eigenständige HTML-Datei speichern oder als PDF drucken. Die Oberfläche gibt es auf Deutsch und Englisch (Umschalter oben rechts).

Die Umwandlung passiert direkt im lokalen Browser. Dateien werden auf keinen Server hochgeladen oder übertragen.

- Einzelne Datei oder ganzen Ordner öffnen, auch per Drag & Drop.
- Bilder aus dem Ordner werden in das Ergebnis eingebettet.
- Mehrere Markdown-Dateien in einem Ordner lassen sich über eine Auswahlliste umschalten.
- Codeblöcke werden hervorgehoben, lange Codezeilen werden im PDF umgebrochen.

<br>

## Voraussetzungen

- Ein aktueller Browser (zum Beispiel Edge, Chrome oder Firefox).
- Eine Internetverbindung, weil die Programmbibliotheken von cdnjs und jsDelivr geladen werden. Die Bibliotheken sind per Integritätsprüfung (SRI) abgesichert.

<br>

## Ausführung

### Online nutzen:

1. [blkxenon.github.io/markdown-to-html](https://blkxenon.github.io/markdown-to-html/) im Browser öffnen.
2. Weiter mit dem [Ablauf](#ablauf).

### Lokal nutzen:

1. Das Repository herunterladen oder klonen.
2. Die Datei `index.html` im Browser öffnen. Der Ordner `Images` mit dem Banner muss daneben liegen.
3. Weiter mit dem [Ablauf](#ablauf).

### Ablauf:

1. **Öffnen:** Eine Markdown-Datei wählen. Bei Bildern aus dem Projekt den ganzen Ordner öffnen.
2. **Prüfen:** Die Datei erscheint im GitHub-Stil. Lange Codezeilen lassen sich seitlich scrollen.
3. **Speichern:** Das Ergebnis über „Als HTML speichern“ sichern oder über „Drucken / PDF“ als PDF ausgeben.

<br>

## Ausgabe und Sicherheit

**Erzeugte Datei:** `<Dateiname>.html`, Download über den Browser. Der Name entspricht der Markdown-Datei.

**Wichtig:**

- Die Dateien bleiben im Browser. Nur die Programmbibliotheken werden von cdnjs und jsDelivr geladen, ohne dass Inhalte gesendet werden.
- Web-Bilder aus der Markdown-Datei werden von ihrer jeweiligen Adresse geladen.
- Das HTML wird vor der Anzeige bereinigt (DOMPurify). Eine Sicherheitsrichtlinie (CSP) beschränkt, was die Seite laden darf.
- Die gespeicherte HTML-Datei bindet das Stylesheet von cdnjs ein, falls es sich beim Speichern nicht einbetten lässt.

<br>

## Hinweise

- Bilder aus dem Projekt werden nur gefunden, wenn der Ordner geöffnet wurde, der sie enthält. Andernfalls zeigt die Statuszeile, wie viele Bilder fehlen.
- Die Sprache wird im Browser gemerkt. Beim ersten Besuch gilt die Browsersprache.

## Haftungsausschluss

Die Seite wird ohne Gewährleistung bereitgestellt. Die Verwendung erfolgt auf eigene Verantwortung. Vor dem Einsatz mit wichtigen Dokumenten wird eine Prüfung des Ergebnisses empfohlen.

---

<div align="center">

**Erstellt und gepflegt von [blkxenon](https://github.com/blkxenon)**

</div>
