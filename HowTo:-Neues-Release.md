# Release erstellen und Demo Seite aktualisieren

## Ablauf

1. Versionsbezogenen Entwicklungs-Branch final testen.
2. Mergen der Änderungen in den "develop" Branch.
   - Tag "latest" wird auf letzten commit gesetzt
   - Pre-Release wird erstellt
   - bit-training.github.io wird aktualisiert
3. Mergen des "develop" Branch in "main".
   - Tag "latest" wird auf letzten commit gesetzt
   - Pre-Release wird erstellt
4. Taggen des aktuellen commits mit der Versionsnummer "vX.Y.Z"
   - Release wird erstellt
   - bits-training.de wird aktualisiert
5. Anpassen des Release mit Beschreibung
6. Aufräumen der Versionsbezogenen Branches
7. Anlegen eines neuen versionsbezogenen Branches bei Bedarf