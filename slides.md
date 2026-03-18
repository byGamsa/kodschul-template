---
theme: default
title: Kodschul Schulung
drawings:
  persist: false
transition: fade-out
mdc: true
css: ./styles/index.css
fonts:
  sans: 'Inter'
  mono: 'JetBrains Mono'
  local: 'Montserrat'
layout: cover
speakerImage: '/assets/images/franz-render.png'
tag: 'Tag 1/X'
---

Schulung: "Schulungs
Titel"

---
layout: about
title: 'Results & Impact!'
mainStatValue: '3.000+'
mainStatLabel: 'Participants from companies, authorities & universities trained'
---

Our training creates real value for professionals, students, and organizations alike.

::stats::
<div class="stat-block">
  <div class="stat-value">100+</div>
  <div class="stat-label"><strong>Corporate clients</strong> - from mid-sized companies to public administration</div>
</div>
<div class="stat-block">
  <div class="stat-value">250+</div>
  <div class="stat-label"><strong>Training days per year</strong> - online, on-site & hybrid</div>
</div>
<div class="stat-block">
  <div class="stat-value">97%</div>
  <div class="stat-label">Recommendation rate according to <strong>participant feedback</strong></div>
</div>
<div class="stat-block">
  <div class="stat-value">77%</div>
  <div class="stat-label">of students noticeably improve their studies or career entry</div>
</div>

---
layout: speaker
name: 'Vorname Nachname'
role: 'Mentor, IT-Dozent & Full Stack Experte'
company: 'CEO & Founder Nextise GmbH & Rigle GmbH'
---

<ul class="list-chevron text-[15px] space-y-2 !gap-2">
  <li>"Name"</li>
  <li>"Alter"</li>
  <li>"Herkunft"</li>
  <li>"Qualitäten"</li>
  <li>"..."</li>
  <li>"..."</li>
  <li>"..."</li>
  <li>"..."</li>
  <li>"..."</li>
</ul>

---
layout: section-divider
title: 'Wer seid ihr?'
---

---
layout: participants
---

<ul class="list-chevron text-[18px] ml-16 space-y-4 max-w-lg">
  <li>Name</li>
  <li>Alter</li>
  <li>Rolle & Firma</li>
  <li>Software-Entwickler seit x Jahren?</li>
  <li>Werdegang</li>
  <li>Technologien</li>
  <li>Vorkenntnisse zum Kurs</li>
  <li>Erwartungen vom Kurs</li>
</ul>

---
layout: section-divider
title: 'Kursinhalte'
---

---
layout: agenda
title: 'Inhaltsverzeichnis: Tag 1'
---

<div class="grid grid-cols-2 gap-x-12 gap-y-8 mt-4 w-full">
  <div>
    <h2 class="font-bold text-2xl mb-4" style="color: var(--slide-text);">Modul 1: [Modulname]</h2>
    <ul class="list-none pl-6 text-[1.1rem] opacity-90 space-y-3" style="color: var(--slide-text);">
      <li>Lab 1.1. [Labname]</li>
      <li>Lab 1.2. [Labname]</li>
      <li>Lab 1.3. [Labname]</li>
    </ul>
  </div>
  <div>
    <h2 class="font-bold text-2xl mb-4" style="color: var(--slide-text);">Modul 2: [Modulname]</h2>
    <ul class="list-none pl-6 text-[1.1rem] opacity-90 space-y-3" style="color: var(--slide-text);">
      <li>Lab 2.1. [Labname]</li>
      <li>Lab 2.2. [Labname]</li>
      <li>Lab 2.3. [Labname]</li>
    </ul>
  </div>
</div>

---
layout: section-divider
title: 'Tagesablauf: Tag #1'
---

---
layout: schedule
---

<HorizontalTimeline 
  :events="[
    { 
      time: '9:00 - 10:30', 
      duration: '(1,5 Stunden)', 
      position: 'top',
      items: ['Lab 1.1. [Labname]', 'Lab 1.2. [Labname]', 'Lab 1.3. [Labname]']
    },
    { 
      title: 'Kurze Pause', 
      position: 'bottom',
      time: '10:30 - 10:45',
      duration: '(15 Minuten)'
    },
    { 
      time: '10:45 - 12:15', 
      duration: '(1,75 Stunden)', 
      position: 'top',
      items: ['Lab 2.1. [Labname]', 'Lab 2.2. [Labname]', 'Lab 2.3. [Labname]']
    },
    { 
      title: 'Mittagspause', 
      position: 'bottom',
      time: '12:15 - 13:15',
      duration: '(1 Stunde)'
    }
  ]" 
/>

---
layout: section-divider
title: 'Modul 1: [Modulname]'
---

---
layout: clients
title: 'Unsere Partner & Kunden'
---

---
layout: module-overview
title: 'Modul 1 Aufbau'
steps: ['[Labname]', '[Labname]', '[Labname]', '[Labname]']
---

---
layout: exercise
title: 'Übungen'
---

<div class="exercise-card">
  <div class="exercise-card-header">Übung 1</div>
  <div class="exercise-card-body">
    <ul><li>Übungsaufgabe</li></ul>
  </div>
</div>

<div class="exercise-card">
  <div class="exercise-card-header">Übung 2</div>
  <div class="exercise-card-body">
    <ul><li>Übungsaufgabe</li></ul>
  </div>
</div>

<div class="exercise-card">
  <div class="exercise-card-header">Übung 3</div>
  <div class="exercise-card-body">
    <ul><li>Übungsaufgabe</li></ul>
  </div>
</div>
 
---
layout: closing
---

<h3 class="text-2xl font-bold text-[var(--kd-primary)] mb-2"><a href="https://kodschul.com">Kodschul.com</a></h3>
<div style="color: var(--slide-text)">Nextise GmbH</div>
<div style="color: var(--slide-text)">Am Klingenbach 33</div>
<div style="color: var(--slide-text)">70188 Stuttgart</div>
<div class="mt-4 text-[var(--kd-primary-soft)]"><span class="opacity-70">Web.</span> https://kodschul.com/</div>
<div class="text-[var(--kd-primary-soft)]"><span class="opacity-70">Mail.</span> info@kodschul.com</div>

---
layout: two-column-content
title: 'Zwei Spalten Layout'
---

::left::

## 📋 Linke Spalte
- Punkt A
- Punkt B
- Punkt C

::right::

## 🗂️ Rechte Spalte
- Punkt D
- Punkt E
- Punkt F

---
layout: image-right
title: 'Bild & Text Layout'
---

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

- Erscheinung 1
- Erscheinung 2
- Erscheinung 3

---
layout: key-points
title: 'Kernpunkte'
columns: 3
---

<div class="key-card">
  <div class="key-card-icon">🚀</div>
  <div class="key-card-title">Schnell</div>
  <div class="key-card-body">Optimierte Performance durch moderne Technologien.</div>
</div>

<div class="key-card">
  <div class="key-card-icon">🔒</div>
  <div class="key-card-title">Sicher</div>
  <div class="key-card-body">Enterprise-grade Sicherheit und Datenschutz.</div>
</div>

<div class="key-card">
  <div class="key-card-icon">🎯</div>
  <div class="key-card-title">Präzise</div>
  <div class="key-card-body">Zielgenaue Lösungen für Ihre Anforderungen.</div>
</div>

<div class="key-card">
  <div class="key-card-icon">🌐</div>
  <div class="key-card-title">Global</div>
  <div class="key-card-body">International einsetzbar in über 50 Ländern.</div>
</div>

<div class="key-card">
  <div class="key-card-icon">⚡</div>
  <div class="key-card-title">Effizient</div>
  <div class="key-card-body">Ressourcenschonender Betrieb und niedrige Kosten.</div>
</div>

<div class="key-card">
  <div class="key-card-icon">🔧</div>
  <div class="key-card-title">Flexibel</div>
  <div class="key-card-body">Anpassbar an alle Unternehmensgrößen.</div>
</div>

---
layout: comparison
title: 'Vergleich: Monolith vs. Microservices'
leftLabel: '✅ Vorteile'
rightLabel: '❌ Nachteile'
leftColor: 'success'
rightColor: 'danger'
---

::left::

- Einfache Entwicklung
- Schnelles Deployment
- Weniger Overhead
- Einfaches Testing

::right::

- Skalierungsprobleme
- Technologie-Lock-in
- Lange Release-Zyklen
- Schwer wartbar
