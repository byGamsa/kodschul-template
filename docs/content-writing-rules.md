# Kodschul: Content Writing Rules

Dieses Dokument definiert den Schreibstil und die Formulierungsregeln für Kodschul-Präsentationen. Jede KI, die neuen Foliencodex generiert, muss diese Regeln zwingend einhalten.

## Tonalität
- **Sprache**: Deutsch (Du-Form, plural "wir" / "ihr" für das Training).
- **Stil**: Professionell, direkt, motivierend, schnörkellos.
- **Fachbegriffe**: Dürfen auf Englisch bleiben, wenn sie in der IT Standard sind (z.B. Deployment, Repository, Branch).

## Headlines (H1, H2, H3)
- Maximal 8 Wörter pro Headline.
- Starke Verben statt passiver Zustände.
- Keine Punktation am Ende der Headline (kein `.`).
- *Falsch*: "Hier sehen wir eine Erklärung, wie Docker Container im Hintergrund von Windows funktionieren."
- *Richtig*: "So funktionieren Docker Container"

## Fließtext und Bullet Points
- **Kurz fassen**: Niemals längere Absätze als 3 Sätze auf eine Folie packen. 
- **Ein Gedanke pro Slide**: Wenn eine Folie zu voll wird, teile sie zwingend auf zwei Folien auf.
- **Listen**: Vermeide unendliche Bullet-Point-Wüsten. Nutze `<ChecklistBlock>`, `<TimelineBlock>` oder `<AgendaList>`, um Listen visuell ansprechend zu strukturieren.
- Verzichte komplett auf Emojis (🚀, ✅ etc.). Das Design System bringt die Professionalität durch saubere UI-Icons mit (Carbon Icons).

## Theorie vs. Praxis
- **Theorie (30%)**: Reduziere Theorie auf das absolute Minimum ("Was ist es und warum brauchen wir es?"). Vermeide historische Abrisse, solange sie nicht zwingend für das Verständnis der Lösung nötig sind.
- **Praxis (70%)**: Arbeite schnell auf den ersten Hands-on Code-Part hin. 

## Formulierung von Übungen (`exercise`-Layout)
- Übungsbeschreibungen müssen konkret formuliert sein.
- Arbeite mit Imperativen: "Erstelle ein neues Repository", "Starte den Docker-Container".
- Schreibe ein klares Ziel für die Übung auf (`<LearningGoals>`).
- Packe Troubleshooting / "Typische Fehler" in eine eigene `<CalloutBox type="warning">`.

## Code Beispiele
- Halte Code-Beispiele auf Folien extrem kurz. Keine 50-Zeilen Architektur auf einem Slide!
- Kündige Code klar an.
- Trenne den Erklärungstext strikt vom Code. (Layout `code-lab` nutzen: Links Text, rechts Code).

## Zusammenfassungen
- Am Ende eines Moduls immer `<KeyTakeaways>` nutzen.
- Formuliere Takeaways als finale Fakten / Merksätze (z.B. "Jeder Container benötigt ein eigenes Image-Layer."). Wiederhole nicht einfach die Agenda.
