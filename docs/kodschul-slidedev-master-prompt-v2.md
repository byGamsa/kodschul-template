# Antigravity Master Prompt für ein universelles Sli.dev-Schulungstemplate

## Ziel
Erstelle ein **wiederverwendbares, professionelles Sli.dev-Präsentationssystem** für Kodschul-/Nextise-Schulungen.
Die Präsentation soll als **Master-Template** dienen und für zukünftige Schulungen nur noch mit neuen Inhalten befüllt werden.

Die Ausgabe soll **kein einmaliges Folienset**, sondern ein **skalierbares Template-System** sein mit:
- einem klaren **Corporate Design**
- festen **Layout-Regeln**
- einer kleinen **Design System Library**
- wiederverwendbaren **Slide-Layouts**
- optionalen **Components**, die nach Bedarf ergänzt werden können
- klaren **KI-Regeln**, damit andere Modelle die Vorlage konsistent weiterverwenden können

## Wichtiger Kontext
Orientiere dich an folgenden zwei Grundlagen:

### 1. Bestehende PPTX-Grundstruktur
Die neue Sli.dev-Struktur soll sich am vorhandenen Aufbau orientieren:
- Titelfolie Schulung / Tag X
- Intro / Über uns
- Referent
- Teilnehmer-Vorstellung
- Kursinhalte / Inhaltsverzeichnis
- Tagesablauf
- Modultrenner
- Modulübersicht
- Lab-Intro
- Übungsfolie
- Trenner / Bildfolie
- Social Proof / Trusted Companies
- Abschlussfolie / Danke

### 2. Verbindlicher Kodschul-Styleguide
Die Gestaltung muss die folgende Markenidentität systematisch in ein Präsentationstemplate übersetzen:

**Markenidentität & Tonalität**
- Kernbotschaft: **Learn by Doing**
- Didaktik: **70 % Praxis, 30 % Theorie**
- Werte: **Fachkompetenz, Zukunftsfähigkeit, Praxisnähe, Effizienz**
- Tonalität: **professionell, direkt, motivierend, klar strukturiert**

**Logo-Nutzung**
- Wortmarke: **Kodschul**
- Primäre Platzierung: **oben links im Header**
- Immer mit ausreichend Weißraum
- Logo bevorzugt in **Brand Violet** oder auf dunklem Hintergrund in **Weiß**

**Farbpalette**
- Brand Violet: `#7357FB`
- Deep Space: `#0B0C1E` oder `#020420`
- Weiß: `#FFFFFF`
- Neutral Text: `#333333`
- Subtile Trenner: `#F4F4F4`
- Muted Purple als abgeleiteter Ton für Karten, Hover- und sekundäre Flächen

**Typografie**
- Sans-Serif, modern, technisch, klar
- Primär: `Inter`
- Alternativ: `Montserrat`
- Fallback: `Poppins`, `system-ui`, `Arial`, `sans-serif`

## Designziel
Die Slides sollen wirken wie eine Mischung aus:
- moderner Tech-Brand
- hochwertiger Seminaranbieter
- Corporate Learning Design System
- klar strukturierter Workshop-Unterlage

Die Präsentation muss:
- sehr übersichtlich sein
- sofort professionell wirken
- in Präsenz-Trainings gut lesbar sein
- für deutsche Schulungsunterlagen geeignet sein
- für technische Themen und KI-Themen gleichermaßen funktionieren
- modular erweiterbar sein
- konsequent die **Learn-by-Doing-Didaktik** visuell unterstützen

## Stilprinzipien
Definiere und nutze ein konsistentes Design System mit:

### 1. Farbwelt
Erzeuge eine **Primary Palette**, **Secondary Palette**, **Neutral Palette** und **Semantic Palette**.
Die Palette muss sich **verbindlich** an folgendem System orientieren:

#### Primary
- `--kd-primary: #7357FB`  
  Hauptfarbe für Buttons, Badges, Akzentflächen, Abschnittsmarkierungen, Key Visual Highlights
- `--kd-primary-strong: #5B3EF6`  
  dunklere Variante für Hover, aktive Zustände, stärkere Kontraste
- `--kd-primary-soft: #EEE9FF`  
  helle Flächen für Info-Boxen, Labels, dezente Hervorhebungen

#### Dark / Contrast
- `--kd-deep-space: #0B0C1E`  
  Standard für dunkle Cover-, Hero- und Trennerfolien
- `--kd-deep-space-alt: #020420`  
  optional für sehr kontrastreiche Key Visual Slides
- `--kd-on-dark: #FFFFFF`  
  Text auf dunklen Flächen

#### Neutral
- `--kd-bg: #FFFFFF`
- `--kd-bg-soft: #FAFAFC`
- `--kd-surface: #F7F5FF`
- `--kd-text: #333333`
- `--kd-text-muted: #5C5C70`
- `--kd-line: #F4F4F4`

#### Accent
- `--kd-muted-purple: #5E4AA8`  
  Kartenhintergründe, sekundäre Labels, Hover- oder Fokuszustände

#### Semantic
- `--kd-success: #16A34A`
- `--kd-warning: #D97706`
- `--kd-danger: #DC2626`
- `--kd-info: #4F46E5`

Lege konkrete HEX-Werte fest und dokumentiere **pro Farbe den Einsatzzweck**.

### 2. Typografie
Definiere:
- Headline-Schrift: `Inter`
- Body-Schrift: `Inter`
- Alternative Headline-Variante für Cover optional: `Montserrat`
- Monospace-Schrift für Code: `JetBrains Mono`
- Größenhierarchie für H1, H2, H3, Body, Caption, Footer
- Regeln für Zeilenhöhe und maximale Textbreite

Vorgaben:
- H1: 32–40 px
- H2: 24–30 px
- H3: 18–22 px
- Body Large: 18 px
- Body: 15–16 px
- Caption: 12–13 px
- Code: 14–16 px

Typografieprinzipien:
- starke Headlines
- kurze Zeilen
- linksbündig statt zentriert, außer bei Cover-/Divider-Folien
- maximal 8 Wörter pro Hauptheadline

### 3. Layoutsystem
Definiere:
- 16:9 Präsentationsformat
- 12-Spalten-Grid
- Außenabstand: 48–64 px
- Vertikaler Rhythmus: 16 / 24 / 32 px
- Content-Breiten je Layouttyp
- Header-/Footer-Regeln
- Position von Seitennummern
- Position von Tag / Modul / Lab-Labeln
- Regeln für Text-Bild-Kombinationen
- Regeln für Code-Slides

### 4. Visual Style
Nutze:
- klare Karten / Panels
- dezente Linien / Divider
- weiche Ecken
- sehr sparsame Schatten
- strukturierte Callouts
- ruhige Tech-Optik
- keine Emojis
- keine überladenen Icons
- keine Tabellen als Standardlösung

Verbindliche Gestaltungsregeln:
- **Dark Cover + Violet Accent** für Cover-, Tag- und Trennerfolien
- **helle Arbeitsflächen** für Inhalts- und Übungsfolien
- **Praxisblöcke** visuell stärker hervorheben als Theorieblöcke
- **Labs, Übungen und Hands-on-Teile** müssen sofort als solche erkennbar sein

## Was konkret erzeugt werden soll
Erstelle in Sli.dev ein Template-System mit folgender Ordner- und Datei-Logik:

- `slides.md` als Beispieldeck
- `layouts/` für feste Folienlayouts
- `components/` für wiederverwendbare Bausteine
- `styles/` für globale Tokens, Theme-Regeln und CSS
- `public/` für Logos, Bildplatzhalter, Mustergrafiken
- `docs/` für KI-Kontext und Schreibregeln

## Erwartete Ausgabestruktur
Erzeuge folgende Bausteine:

### A. Core Layouts
Mindestens diese Layouts:
1. `cover`
2. `day-cover`
3. `section-divider`
4. `agenda`
5. `schedule`
6. `speaker`
7. `about`
8. `participants`
9. `module-overview`
10. `lab-intro`
11. `content-left-right`
12. `content-focus`
13. `exercise`
14. `code-lab`
15. `callout-slide`
16. `quote-proof`
17. `closing`

### B. Optional Components
Mindestens diese Components:
- `BrandHeader`
- `BrandFooter`
- `SectionBadge`
- `InfoCard`
- `StatCard`
- `AgendaList`
- `TimelineBlock`
- `LabCard`
- `ExerciseCard`
- `TrainerCard`
- `CompanyLogoRow`
- `CalloutBox`
- `CodeFrame`
- `ChecklistBlock`
- `LearningGoals`
- `KeyTakeaways`

### C. Dokumentation für KI
Erzeuge zusätzlich zwei Textdateien:

1. **`docs/template-context.md`**
   Diese Datei erklärt einer KI:
   - wie das Template aufgebaut ist
   - welche Layouts wofür gedacht sind
   - welche Components wann verwendet werden
   - welche Slide-Reihenfolge bei Schulungen empfohlen ist
   - wie Module, Labs und Übungen logisch aufgebaut werden
   - welche Inhalte niemals auf eine Folie gehören
   - wie die 70/30-Didaktik visuell und inhaltlich umgesetzt wird

2. **`docs/content-writing-rules.md`**
   Diese Datei erklärt einer KI:
   - wie der Text auf den Folien formuliert werden soll
   - Stil der Headlines
   - Stil der Bullet Points
   - wie Theorie und Praxis gewichtet werden
   - wie Übungen beschrieben werden
   - wie Codebeispiele angekündigt werden
   - wie Zusammenfassungen und Lernziele formuliert werden
   - wie Wiederholungen vermieden werden
   - wie Inhalte didaktisch sauber aufgebaut werden

## Didaktische Regeln
Das Template soll Schulungen unterstützen, die typischerweise so aufgebaut sind:
- Einführung / Kontext
- Theorie kompakt erklären
- Schritt-für-Schritt-Teil
- Praxisbeispiel
- Übung
- Troubleshooting / typische Fehler
- Zusammenfassung / Key Takeaways

Die Gestaltung soll diese Didaktik sichtbar unterstützen.

Zusätzliche Priorisierung:
- **Praxis vor Theorie**
- **Anwendbarkeit vor Vollständigkeit**
- **Aktive Aufgaben vor passiver Informationsfülle**
- **Ein Hauptziel pro Folie**

## Inhaltsregeln
Wichtig:
- Inhalte auf Deutsch formulieren
- Fachbegriffe dürfen englisch bleiben, wenn sie Standard sind
- keine Emojis
- keine unnötig langen Absätze
- nicht mehr als ein Kerngedanke pro Slide
- keine Tabellen, wenn Karten, Listen oder Spalten besser funktionieren
- Codebeispiele klar vom Erklärungstext trennen
- Übungen immer konkret, aktiv und überprüfbar formulieren
- Headlines kurz und aussagekräftig
- Untertitel nur wenn sie echten Mehrwert liefern

## Corporate Design Vorgaben
Leite daraus einen vollständigen Style Guide ab:
- Markencharakter
- Farbsystem
- Typografie
- Abstände
- Boxen / Cards
- Linien / Divider
- Badge-System für Tag / Modul / Lab / Übung
- Regeln für Logos, Social Proof und Trainerkarten

## Besondere Anforderungen an die Ausgabe
Gib die Lösung **nicht nur konzeptionell**, sondern als **umsetzbares Template-Konzept** aus mit:
- Ordnerstruktur
- Style Tokens
- Beispiel für `theme.css`
- Benennungskonventionen
- Layoutbeschreibungen
- Component-Beschreibungen
- Verwendungsregeln
- Beispiel-Frontmatter
- Beispiel für `slides.md`
- Beispielinhalt für `docs/template-context.md`
- Beispielinhalt für `docs/content-writing-rules.md`

Die Lösung muss so formuliert sein, dass:
- Entwickler das Template direkt umsetzen können
- Designer darauf aufbauen können
- KI damit eigenständig neue Schulungsdecks erzeugen kann
- zukünftige Trainings schnell und konsistent erstellt werden können
