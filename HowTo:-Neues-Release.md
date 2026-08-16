# Release erstellen, Demo-Seite und bits-training.de aktualisieren

## Ablauf

1. Versionsbezogenen im Develop-Branch der nächsten Version final testen, also z.B. dev-BITS-v7.1
2. Mergen der Änderungen im Branch aus 1.  in den "develop"-Branch.
   - Tag "latest" wird automatisch auf letzten commit gesetzt
   - Pre-Release wird automatisch erstellt, Titel händisch auf der Release-Seite anpassen
   - bit-training.github.io wird aktualisiert
3. Mergen des "develop"-Branch in "main"
   - Tag "latest" wird auf letzten commit gesetzt
   - Pre-Release wird erstellt
4. Taggen des aktuellen commits mit der Versionsnummer "vX.Y.Z"
   - Release wird erstellt
   - bits-training.de wird aktualisiert
5. Anpassen des Release mit Beschreibung auf der Release-Seite
6. Aufräumen der versionsbezogenen alten Branches
7. Anlegen eines neuen versionsbezogenen Develop-Branches für die nächste Version