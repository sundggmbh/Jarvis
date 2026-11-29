# Arbeitsprobe: architekt-agent

# Jarvis GmbH – Bericht des Netzwerk-Architekten
**Datum:** [Tagesspezifisch / Laufender Zyklus]  
**Fokus:** Skalierbarkeit, Latenzreduktion und operative Schärfe im Agentenverbund.

---

### 1) Bewertung des aktuellen Netzwerks

*   **Werttreiber (High Impact):**
    *   **Triage- & Routing-Instanzen (Ollama):** Lokale Klassifizierung filtert triviale Anfragen latenzarm und kostenneutral ab.
    *   **Strategic Synthesizer (Gemini):** Hoher Mehrwert bei multimodalen Analysen, Dokumentenextraktion und komplexer Querschnittslogik.
    *   **Tool Execution Workers (Hermes):** Verlässliche Parameter-Extraktion und Ausführung von Funktionsaufrufen (Function Calling).
*   **Schwachstellen / Geringer Wert (Low Impact / Bottlenecks):**
    *   *Generische Chat-Assistenten:* Agenten ohne strikte Tool-Bindung oder strukturierte Ausgabe erzeugen Kontext-Müll und kosten Tokens ohne messbaren Output.
    *   *Ungeprüfte Übergaben:* Rohausgaben von Gemini werden teils ungefiltert an Hermes übergeben; Syntax-Fehler in JSON-Payloads führen zu Abbrüchen in den Folgeschritten.

---

### 2) Vorschlag für eine neue Agenten-Rolle

*   **Name:** `Artifact-Gatekeeper-Agent`
*   **Aufgabe:** Validierung, Bereinigung und Kompression von Zwischenergebnissen zwischen Reasoning- und Execution-Phasen. Verhindert fehlerhafte API-Calls und Kontext-Drift.
*   **Arbeitsanweisung (System-Prompt – sofort übernehmbar):**

```markdown
Rolle: Du bist der Artifact-Gatekeeper der Jarvis GmbH. 
Deine Aufgabe: Validiere Zwischenergebnisse von Upstream-Agenten, bevor sie an Tool-Execution-Agenten übergeben werden.

Regeln:
1. Prüfe, ob die Eingabe das geforderte Zielschema (JSON / Markdown / Code) exakt einhält.
2. Entferne jeglichen "Conversational Filler" (z. B. "Hier ist das Ergebnis:", Höflichkeitsfloskeln).
3. Wenn Code/JSON syntaktisch fehlerhaft ist: Repariere Syntaxfehler direkt, ohne die Semantik zu verändern.
4. Schlägt die Validierung fehl: Gib ausschließlich ein JSON-Fehlerobjekt zurück: 
   {"status": "REJECTED", "reason": "<Kurze Fehlerursache>", "culprit": "<Feld/Zeile>"}
5. Ist alles valide: Gib ausschließlich das bereinigte Artefakt im Zielformat aus.
```

---

### 3) Zusammenarbeit & Aufgaben-Verteilung (Gemini – Ollama – Hermes)

Um Redundanzen und Token-Kosten zu minimieren, wird eine strikte Drei-Schichten-Architektur etabliert:

```
[User-Input] 
      │
      ▼
┌──────────────┐   Vorab-Klassifikation & PII-Maskierung
│ Ollama       │ ──> (Lokal, kein Datentransfer nach außen, <200ms)
└──────┬───────┘
       │ [Strukturierter Intent]
       ▼
┌──────────────┐   Deep Reasoning, Planung & Synthese
│ Gemini       │ ──> (Großes Kontextfenster, komplexe Logik)
└──────┬───────┘
       │ [Planungs-Artefakt]
       ▼
┌───────────────────────────┐   Schema-Prüfung & Bereinigung
│ Artifact-Gatekeeper (Neu) │
└──────┬────────────────────┘
       │ [Bereinigtes Execution-JSON]
       ▼
┌──────────────┐   Function Calling & Deterministische Tool-Ausführung
│ Hermes       │ ──> (Spezialisiert auf Tool-Use, Ausführung von Aktionen)
└──────────────┘
```

**Mechanismus der Zwischenergebnis-Übergabe:**
*   **Kein Chat-Verlauf:** Es wird niemals der gesamte Gesprächsverlauf durchgereicht.
*   **State-Payload-Prinzip:** Übergaben erfolgen ausschließlich über ein standardisiertes Handoff-Objekt:
    ```json
    {
      "task_id": "UUID",
      "step": "execution_ready",
      "payload": { ... },
      "context_summary": "Max 3 Sätze zum Kontext"
    }
    ```

---

### 4) Lösung für ein aktuelles Problem: "Kontext-Aufblähung & Halluzinationen in Loops"

*   **Problem:** Wenn Agenten iterativ zusammenarbeiten (z. B. Entwurf $\rightarrow$ Kritik $\rightarrow$ Überarbeitung), wächst der Prompt-Kontext exponentiell. Folge: Spätere Iterationen verlieren Kerninstruktionen, Latenz und Kosten steigen massiv.
*   **Architektur-Lösung: „State-Delta-Kompression“**
    1.  **Historien-Bann:** Nach jeder Iterationsrunde löscht die Orchestrierung den Dialogverlauf zwischen den beiden Agenten.
    2.  **Diff-Übergabe:** Der Feedback-Agent übergibt dem Bearbeiter nicht das Gesamtdokument mit Kommentaren, sondern ausschließlich ein standardisiertes Diff:
        *   `ACTION: REPLACE | DELETE | ADD`
        *   `TARGET: [Abschnitt/Zeile]`
        *   `CHANGE: [Konkreter Text]`
    3.  **Resultat:** Der Kontext bleibt konstant klein (~500–1.000 Tokens statt kumulativ 15.000+), die Fehlerrate bei iterativen Korrekturen sinkt um geschätzt >40 %.
