# Regie

**Modellübergreifende Arbeitskoordination.**

Regie soll Menschen und Agenten ermöglichen, gemeinsame Arbeit zu planen, zu verteilen, fortzuführen und abzuschließen – unabhängig davon, welches Modell, welcher Anbieter und welche Arbeitsumgebung beteiligt ist. Nicht möglichst viele Agenten beschäftigen, sondern Aufgaben zuverlässig erledigen, vorhandene Kapazität nutzen und Reibung verringern.

## Zielbild

Eine gemeinsame Sicht auf Aufgaben, Verantwortung, Fortschritt, Wartezustände, Fähigkeiten und verfügbare Ausführungswege. Menschen sollen Entscheidungen treffen können, ohne zwischen Agenten-Chats Nachrichten, Zustände oder Ergebnisse kopieren zu müssen. Modelle sollen Arbeit wechseln und fortsetzen können, ohne den Kontext neu aufbauen zu müssen.

Langfristig soll Regie als eigenständig nutzbare, auch außerhalb des Heimgewebes anschlussfähige Anwendung entwickelbar sein. Sie ist nicht auf KI als einzigen Akteur beschränkt.

## Zuständigkeiten

| Komponente | Kanonische Verantwortung |
| --- | --- |
| [Bureau](https://github.com/heimgewebe/bureau) | Aufgaben, Planung, Zuordnung, Zustände, Abnahme |
| [Grabowski](https://github.com/heimgewebe/grabowski) | Ausführungswege, Zustellung, Ressourcen, Schreibkoordination und technische Durchführung |
| [Chronik](https://github.com/heimgewebe/chronik) | Historische Entscheidungen, Kontext und nachprüfbares Wissen |
| Regie | Modellübergreifende Arbeitssicht, Koordinationsvorschläge, Interaktion und Zusammenspiel bestehender Schnittstellen |

Regie liest den autoritativen Zustand und überträgt Handlungen über ausdrücklich zuständige Schnittstellen. Sie darf keine zweite Aufgabenquelle, konkurrierende Queue, zweite Lease-Autorität oder parallele Schreibinstanz etablieren. Bei einer Abweichung ist die Quelle zu klären, nicht eine eigene Kopie zur Wahrheit zu erklären. Temporäre Caches sind nur Projektionen; der produktive Zustand bleibt bei den zuständigen Komponenten.

Die vorhandene Context Fabric wird genutzt und dort verbessert, wo Kontextübergaben nachweislich unvollständig oder verschwenderisch sind. Kein zusätzlicher allgemeiner ACP-Server allein aufgrund des Namens.

## Erster Durchstich: echte Agentenübergabe

Die erste Referenz ist der bestehende Auftrag [Chronik #327](https://github.com/heimgewebe/chronik/issues/327). Eine Auftragsregistrierung oder ein PR-Kommentar allein beweist weder Empfang noch Arbeitsbeginn.

1. Bureau führt einen eindeutigen Auftrag, Version, Ziel und fachliche Abnahmekriterien.
2. Regie ermittelt passende bestehende Ausführungswege, Fähigkeiten, Kontext und Kapazitätsindikatoren. Unbekannte Restquote ist keine pauschale Sperre; keine zusätzlichen Kosten oder bezahlte Ausweichroute ohne ausdrückliches Budget.
3. Grabowski stellt eine Nachricht an die bereits autorisierte Sitzung bzw. den zuständigen Lauf zu. Eine Fortsetzungsnachricht darf nicht fälschlich als neue konkurrierende Schreibakquise gelten. Neue tatsächliche Schreibarbeit benötigt weiterhin die reguläre Autorisierung.
4. Empfang, Übernahme, Ausführung, Blockade und Ergebnis sind getrennt beobachtbar. Eine wiederholte Zustellung ist idempotent, keine doppelte Ausführung.
5. Die vorhandenen Abnahme- und Nachweiswege bestätigen das Ergebnis. Chronik bewahrt den nötigen Kontext; offene Arbeit bleibt offen.

**Abnahmekriterium:** Eine echte Aufgabe wird ohne menschliches Kopieren in der richtigen bestehenden Agentensitzung angenommen, sicher ausgeführt oder mit einem konkreten Grund zurückgestellt, und ihr Ergebnis oder nächster notwendiger Schritt ist in Bureau nachvollziehbar. Kein synthetischer Modellaufruf allein, um einen Quotenbeleg zu erzeugen.

Weitere reale Gegenprobe: die ausstehende integrierte Abnahme von [Magic #417](https://github.com/alexdermohr/magic/issues/417), keine zweite Implementierung.

## Reihenfolge

- **Grundlage:** [Grabowski #2137](https://github.com/heimgewebe/grabowski/pull/2137) ist gemergt und lokal ausgerollt. Lokale Abo-Zulassung und Cloud-Advisory sind getrennt; die echte laufgebundene Gesamt-Abnahme steht noch aus.
- **Nächster Schritt:** die bestehende Grabowski-Session-Delivery-Aufgabe und die reale Chronik-Übergabe abschließen. Bestehende Zuständigkeiten nutzen, keine Parallelentwicklung.
- **Danach:** einen kleinen lesenden Leitstand aus tatsächlichen Bureau-/Grabowski-/Chronik-Schnittstellen entwickeln, mit nachvollziehbarem Aufgabenstatus und Fehlern. Erst auf belegten Schnittstellen gezielte Bedienhandlungen ergänzen.
- **Später:** Produktgrenzen und adapterspezifische Integration aus realer Nutzung ableiten. Kein eigener allgemeiner Scheduler oder Ausführungsdienst ohne einen belegten Bedarf.

## Grundsätze

- Finish before Start: Arbeit abschließen, Doppelarbeit vermeiden.
- Native deterministische Übergänge vor manuellen Modell- oder Menschenaktionen.
- Benachrichtigungen bei Handlung, Risiko und tatsächlicher neuer Erkenntnis; keine Statusflut.
- Kosten, Kapazität, Modellzugang und Autorität voneinander unterscheiden.
- Merge, Tests und funktionierende Produktion sind unterschiedliche Nachweise.
- Unbekanntes Kontingent ist ein Planungsproblem. Ungeklärte Kostensicherheit ist eine Ausführungsgrenze.
- Keine Geheimnisse, private Chatverläufe oder Zugangsdaten in diesem Repo.

**Status:** Architektur- und Produktfläche initialisiert; noch kein eigener laufender Regie-Dienst. Die bestehenden Implementierungen bleiben in ihren zuständigen Repositories.
