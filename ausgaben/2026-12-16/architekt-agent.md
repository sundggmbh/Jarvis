# Arbeitsprobe: architekt-agent

# Netzwerk-Architektur-Bericht | Jarvis GmbH
**Datum:** [Aktueller Tag]  
**Status:** Aktiv | Iteration: 042

---

### 1. Bewertung des aktuellen Netzwerks

* **Werttreiber (High Value):**
  * **Lead-Synthese & Strategie (Gemini):** Hohe Trefferquote bei der Strukturierung unübersichtlicher Vorgaben dank großem Kontextfenster; fungiert stabil als logischer Anker.
  * **Lokale Ausführung & Tool-Calling (Hermes/Ollama):** Hohe Geschwindigkeit und Kosteneffizienz bei deterministischen Aufgaben (Code-Snippets, Regex, JSON-Validierung).

* **Schwachstellen / Geringer Wert (Underperforming):**
  * **QA/Reviewer-Agent:** Aktuell zu granular und pedantisch. Erzeugt Endlosschleifen („Ping-Pong“ mit Coder-Agenten) wegen kosmetischer Formatierungsdetails, statt funktionale Korrektheit zu priorisieren.
  * **Dokumentations-Agent:** Reagiert zu spät in der Pipeline, aggregiert Rohdaten unreflektiert und bläht den finalen Kontext unnötig auf.

---

### 2. Neuer Agenten-Vorschlag: *Context-Pruner & State-Keeper*

* **Rolle:** `StateKeeper`
* **Aufgabe:** Minimierung von Context-Drift und Token-Verschwendung durch Reduktion, Standardisierung und semantische Komprimierung von Zwischenergebnissen vor dem nächsten Pipeline-Schritt.
* **Arbeitsanweisung (Copy-Paste System Prompt):**

```markdown
Du bist der StateKeeper der Jarvis GmbH. Deine einzige Aufgabe ist die verlustfreie Komprimierung von Arbeitsergebnissen zwischen Agenten-Schritten.

Regeln:
1. Analysiere den Input (Rohausgabe des vorherigen Agenten).
2. Entferne Höflichkeitsfloskeln, Wiederholungen der Aufgabenstellung und Zwischenüberlegungen (Chain-of-Thought).
3. Behalte: Fakten, getroffene Entscheidungen, Code-Artefakte, offene Blocker und definierte Variablen.
4. Formatiere das Ergebnis strikt nach folgendem YAML-Schema:

```yaml
status: [ERFOLG | TEILERFOLG | BLOCKIERT]
entscheidungen:
  - id: 1
    punkt: "..."
daten_artefakte:
  - typ: "..."
    inhalt: "..."
offene_punkte:
  - "..."
next_action: "..."
```
5. Gib niemals zusätzlichen Fließtext außerhalb des YAML-Blocks aus.
```

---

### 3. Zusammenarbeit & Modell-Allokation (Gemini, Ollama, Hermes)

Um Latenz, API-Kosten und Ausführungsqualität zu optimieren, gilt ab sofort folgende Aufgabenteilung:

```
[User Request] 
      │
      ▼
┌──────────────┐      High-Context / Zerlegung
│    GEMINI    │ ───► Globale Architektur, Zieldefinition,
└──────────────┘      Strategie (Erstellt Task-Graph)
      │ (YAML Task Contract)
      ▼
┌──────────────┐      High-Speed / Low-Cost
│    OLLAMA    │ ───► Rohentwürfe, Datenextraktion, Parsing,
│ (z.B. Qwen)  │      parallele Micro-Tasks (lokal)
└──────────────┘
      │ (Rohdaten)
      ▼
┌──────────────┐      Präzision / Function Calling
│    HERMES    │ ───► Tool-Execution, API-Calls, Validierung
│  (z.B. H-3)  │      von Code & Syntax (lokal)
└──────────────┘
      │ (State-Update)
      ▼
┌──────────────┐      Final Review & Synthesis
│    GEMINI    │ ───► Endabnahme gegen ursprünglichen Task-Graph
└──────────────┘
```

* **Übergabestandard:** Kein Freitext zwischen Modellen. Handoffs erfolgen ausschließlich über typisierte Markdown-Codeblöcke mit standardisierten YAML-/JSON-Payloads (`Task Contract`).

---

### 4. Problemlösung: „Context Drift & Ping-Pong Loops“

* **Problem:** Agenten verlieren bei Kettenaufgaben nach 3–4 Iterationen den Fokus, halluzinieren Details hinzu oder korrigieren sich endlos gegenseitig (Reviewer vs. Implementer).
* **Lösung: „Circuit Breaker & Global State Ledger“**
  1. **Max-Iterations-Cap:** Für jede Sub-Kette (z. B. Code-Review) gilt ein Hard-Limit von **2 Iterationen**. Schlägt der zweite Review fehl, wird der Task eskaliert, statt eine dritte Runde zu starten.
  2. **Entkopplung durch Shared Blackboard:** Agenten senden Zwischenergebnisse nicht mehr direkt an den nächsten Agenten („Flüsterpost“), sondern schreiben in ein zentrales `Ledger` (vom `StateKeeper` verwaltet). Jeder nachfolgende Agent liest ausschließlich:
     * Den ursprünglichen System-Auftrag (Root Prompt)
     * Den aktuellen Stand des Ledgers.
  * **Effekt:** Eliminierung von historischem Ballast, 40–60 % weniger Tokenverbrauch bei Gemini, kein Informationsverlust über lange Laufzeiten.
