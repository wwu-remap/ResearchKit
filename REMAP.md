# ReMAP-Fork auf ResearchKit 3.4.2

Basis ist der Upstream-Tag `3.4.2` (`834c968d`), nicht der eingestellte `stable`-Branch.
Der bisherige ReMAP-Stand bleibt unter `local_changes` beziehungsweise Commit `bbb97169` erhalten.

## Speech-Task

Die ursprünglichen `audioTaskWithIdentifier:…`-Signaturen bleiben unverändert verfügbar.
Zwei zusätzliche Überladungen nehmen `minDuration` entgegen, mit und ohne `outputDirectory`.
Diese aktivieren `ORKAudioStep.allowsEarlyFinish` und verwenden ansonsten die Upstream-Fabrik einschließlich Recorder-Einstellungen, Ergebnis-IDs, Lautstärkeprüfung und Abschlussnavigation.

- Ohne Erweiterung bleibt das Upstream-Verhalten erhalten: `allowsEarlyFinish = NO`.
- Mit Erweiterung ist „Fertig“ während der Aufnahme sichtbar, vor der Mindestdauer jedoch deaktiviert.
- `minDuration = 0` erlaubt den Abschluss direkt nach Aufnahmestart; es bedeutet nicht mehr „Button bleibt unsichtbar“.
- Die Mindestdauer muss endlich, nicht negativ und höchstens so groß wie `stepDuration` sein.
- Früher Abschluss wird für automatisch gestartete, zeitlich begrenzte Aufnahmen unterstützt; die Kombination mit `useRecordButton` wird abgelehnt.
- Der Button nutzt den pausierbaren Aufnahme-Timer und den ResearchKit-Navigationsbereich, keinen separaten Timer ab `viewDidLoad` und keine feste 44-Pixel-Position.
- Die Tap-Aktion prüft Aufnahmezustand und Mindestdauer erneut und ruft den regulären `finish`-Pfad auf.
- Automatisches Ende bei `duration` bleibt aktiv; alte Timer-Callbacks sowie weitere Taps nach Abschluss werden ignoriert.
- Beide Eigenschaften werden kopiert, per Secure Coding und JSON gespeichert und beim Gleichheitsvergleich berücksichtigt.

## Navigationslayout

3.4.2 verankert die Safe Area des eingebetteten Navigationscontrollers an den äußeren Kanten des Task-Controllers.
Unter iOS 26.5 verschob dies die Navigation im lokalen Test um 62 Punkte nach oben; „Abbrechen“ lag im Statusleistenbereich und reagierte nicht auf Taps.
Der Fork verankert stattdessen die View-Kanten des eingebetteten Controllers.
Die Safe Area bleibt dadurch Aufgabe des Navigationscontrollers; ReMAP prüft Containergrenzen und den echten Abbruchablauf.

## Lokale Verifikation

Die Regressionstests liegen in `ResearchKitTests/StepBoundaryTests/ORKAudioEarlyFinishTests.m` und `ResearchKitTests/ORKAudioStepSerializationTest.swift`.
Sie prüfen Grenzen, Pause/Fortsetzen, Neustart, alte Timer-Callbacks, Recorderfehler, automatische und manuelle Beendigung, Navigation, Factory-Kompatibilität, Audioeinstellungen und Serialisierung.
Der Controller-Test ersetzt nur die Recorder-Ein-/Ausgabe; Timer, Navigationsaktion und Abschluss laufen durch die echte Implementierung.

Die vollständige ResearchKit-Suite enthält englische Text- und Zahlenformat-Erwartungen.
Sie muss auf einem Simulator mit Sprache Englisch und Region USA laufen; `-testLanguage en -testRegion US` allein reichte unter dem hier verwendeten Xcode 27.1 für den vorhandenen deutschen Simulator nicht aus.
Die beiden bereits im Upstream-Testplan ausgeschlossenen Gruppen bleiben unverändert ausgeschlossen.

```sh
xcodebuild test -project ResearchKit.xcodeproj -scheme ResearchKit \
  -destination 'platform=iOS Simulator,id=<englischer Simulator>' \
  -parallel-testing-enabled NO -testLanguage en -testRegion US \
  IPHONEOS_DEPLOYMENT_TARGET=18.0 CODE_SIGNING_ALLOWED=NO
```

ReMAP bleibt bei iOS 18; das Deployment-Target-Override gilt daher auch für das eingebundene ResearchKit-Projekt.
Echte Audiodaten werden von ResearchKit im Simulator nicht aufgezeichnet (`TARGET_IPHONE_SIMULATOR`).
Audioqualität, tatsächliche Dateidauer, Unterbrechungen und Upload müssen zusätzlich auf einem iPhone geprüft werden.
Die konkrete App-Abnahme wird in `../remap-ios/docs/researchkit-upgrade-3.4.2.md` dokumentiert.
