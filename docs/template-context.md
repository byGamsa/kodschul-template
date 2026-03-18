# Kodschul Slidev Template: Context & Architecture

Dieses Dokument richtet sich an KI-Modelle und Entwickler, die mit diesem Template neue Schulungsunterlagen erzeugen.

## Didaktisches Grundprinzip
Die Kernbotschaft von Kodschul lautet **Learn by Doing**. 
Die Zeit im Training wird zu 70 % für Praxis und zu 30 % für Theorie verwendet. Das Präsentations-Template spiegelt diese Gewichtung wider: Theorie wird kompakt auf den wesentlichen Inhalt reduziert (z.B. in `content-focus` oder `callout-slide`), während die Praxis durch auffällige `lab-intro`, `exercise` und `code-lab` Slides hervorgehoben wird.

## Slide-Reihenfolge (Empfehlung)
Eine typische Schulung folgt diesem Aufbau:
1. `cover` (Allgemeiner Titel) oder `day-cover` (Titel für spezifischen Tag)
2. `about` (Firmenvorstellung) / `speaker` (Trainer)
3. `participants` (Vorstellungsrunde)
4. `agenda` / `schedule`
5. `section-divider` (Modul-Trenner)
6. `module-overview` (Was lernen wir?)
7. Theorie: `content-left-right` oder `content-focus`
8. `lab-intro` (Einleitung in den Praxis-Teil)
9. `code-lab` (Zeigen wie es geht)
10. `exercise` (Teilnehmer lösen Aufgabe selbst)
11. `closing` (Danke & Kontaktpunkte)

## Verfügbare Layouts und ihr Zweck
Nutze unbedingt diese Layouts statt einer generischen `default`-Folie:
- `cover`: Das erste Deck-Titelbild. Setzt `--kd-deep-space` voraus.
- `day-cover`: Speziell für Schulungstage (z.B. Tag 1).
- `section-divider`: Für Kapitelübergänge und Pausenscreens.
- `agenda`: Nur für die Hauptthemen, `schedule` für den zeitlichen Ablauf.
- `speaker` & `about` & `participants`: Für den menschlichen Einstieg.
- `module-overview`: Modul-Ziele links, Inhalte rechts.
- `lab-intro`: Großes Praxis-Label, Fokus auf "Zielsetzung", dunkler Rahmen.
- `content-left-right`: Für Theorie, die eine Gegenüberstellung oder eine begleitende Grafik/Karte rechts benötigt.
- `content-focus`: Für sehr starke Kernsätze ohne Ablenkung.
- `callout-slide`: Wichtige Warnung, Hinweis oder Merksatz.
- `quote-proof`: Zitate aus der Praxis oder Referenzen.
- `exercise`: Folie, die eine konkrete Aufgabe beschreibt. Enthält grünen Rahmen (`--kd-success`).
- `code-lab`: Code (`<slot name="code">`) auf der rechten Seite, Erklärung (`<slot>`) auf der linken. Dunkel.
- `closing`: Letzte Folie.

## Verfügbare Components (Bausteine)
Integriere diese Bausteine innerhalb der Layouts:
- `<SectionBadge text="Tag 1" type="primary" />`: Kleine Label (Modul X, Lab Y).
- `<InfoCard title="Info" icon="carbon:information">Content</InfoCard>`: Weiße Box für Erklärungen.
- `<StatCard value="99%" label="Uptime" />`: Um Kennzahlen hervorzuheben.
- `<LabCard labNumber="2.1" title="Docker Setup">`
- `<ExerciseCard title="Aufgabe 1">`
- `<TrainerCard name="..." role="...">`
- `<AgendaList :items="[{label: 'Intro', active: true}]" />`
- `<TimelineBlock :steps="[{title: 'Schritt 1', description: '...'}]" />`
- `<CompanyLogoRow :logos="['/logo1.png']" />`
- `<CalloutBox type="warning" title="Achtung">Hinweis</CalloutBox>`
- `<ChecklistBlock :items="['Punkt 1', 'Punkt 2']" />`: Immer statt normalen Bullet-Points nutzen!
- `<LearningGoals :goals="['Ziel 1']" />`
- `<KeyTakeaways :points="['Takeaway 1']" />`

## Wichtige Regeln für die KI
- Erzeuge **niemals** Standard-Markdown-Tabellen. Nutze stattdessen `<InfoCard>` in Grids, `<ChecklistBlock>` oder Spalten-Layouts (`grid-cols-2`).
- Alle Folien mit Fokus auf "Code" oder "Konzepte erklären" müssen übersichtlich sein. Nutze `<CodeFrame title="bash">` um Code aufzuwerten.
- Lade passende Logos, sofern vorhanden, oder nutze Platzhalter.
- Setze die Design-Token (`--kd-primary`, `--kd-deep-space`) aktiv für Hervorhebungen innerhalb von HTML ein.
