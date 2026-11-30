# Vorlagenkatalog aktualisieren

Unter **Bereitstellung → Katalog aktualisieren** wählst du dein GitHub-Repository, den Branch oder Tag und auf Wunsch ein automatisches Prüfintervall. **Speichern und jetzt abrufen** startet den Abgleich. Den letzten Abgleich kannst du dort erneut öffnen. Offene Abweichungen und Downloadfehler erscheinen außerdem als Hinweis in der Bereitstellung.

GSCS ermittelt zuerst einen festen Commit und lädt daraus `catalog.json` und die enthaltenen Dateien unter `templates/`. Nach Abschluss der Downloads werden deren SHA-256-Prüfsummen und das Vorlagenformat geprüft. Fehlerhafte Downloads oder falsche Repository-Prüfsummen werden gemeinsam angezeigt; aus einem fehlerhaften Abgleich wird keine Vorlage übernommen. Korrigiere in diesem Fall die Datei oder den Katalog im Repository und rufe ihn erneut ab.

Neue Vorlagen stehen nach dem Abruf zur Freigabe bereit. Aktualisierungen unveränderter Vorlagen werden als Update zur Prüfung angeboten. Freigaben, Herkunftsangaben und JSON-Formatierung gelten nicht als inhaltliche Bearbeitung.

## Lokale Abweichungen

Lokal bearbeitete Vorlagen werden nicht automatisch ersetzt. Markiere die gewünschten Zeilen über ihre Checkboxen; die Checkbox im Tabellenkopf wählt alle offenen Einträge aus.

- **Als eigene Vorlagen behalten:** Die vorhandene Fassung bleibt erhalten und wird als eigene Vorlage markiert. Weitere Katalog- und Programmupdates lassen sie aus. Die bisherige Freigabe bleibt erhalten.
- **Repository-Version übernehmen:** Die ausgewählten Fassungen werden durch die geprüften Downloads ersetzt. Lokale Änderungen an diesen Vorlagen gehen verloren. Bestätige die Auswahl im folgenden Dialog und gib die übernommenen Vorlagen anschließend separat frei.

Du kannst zunächst einen Teil als eigene Vorlagen behalten und danach die übrigen ersetzen. Ohne Bestätigung bleibt die jeweilige Vorlage erhalten. Ändert sich eine ausgewählte Vorlage seit dem Abgleich erneut, wird die gesamte Auswahl abgewiesen; rufe den Katalog dann erneut ab. Ein Abgleich kann 24 Stunden lang übernommen werden.

Bei älteren Installationen, für die noch keine sichere Vergleichsbasis vorliegt, fragt GSCS vorsorglich nach, bevor es eine abweichende Fassung ersetzt. Ab der ersten bestätigten Übernahme ist die Herkunft hinterlegt.

Die Auswahl betrifft die Spielevorlage. Eigene Server-Startskripte und vorhandene Servereinstellungen werden dabei nicht überschrieben. Eigene Vorlagen und ihre Markierung sind Bestandteil des Datenbankexports; nach einem Systemumzug muss ein offener Katalogabgleich neu abgerufen werden.

## Eigener Vorlagenkatalog

Das [Deployment-Repository](https://github.com/ZUMBYTE-AppSolution/gscs-deployment) enthält eine GitHub Action, die nach Änderungen unter `templates/` die Prüfsummen in `catalog.json` aktualisiert. Für ein eigenes Repository kopierst du den Workflow und den Generator mit seinen Tests; die Anleitung steht im Repository. Lokal lässt sich der Katalog mit `python3 scripts/build-catalog.py` erzeugen und mit `python3 scripts/build-catalog.py --check` prüfen.
