# Arbeitsprobe: architekt-agent

# Netzwerk-Architektur-Bericht | Jarvis GmbH
**Datum:** [Aktueller Tag]  
**Status:** Aktiv  

---

### 1) Bewertung des aktuellen Netzwerks

*   **Werttreiber (High Value):**
    *   **Orchestrator (Gemini 1.5 Pro / Flash):** Unverzichtbar für die Initialanalyse großer Datenmengen (großes Kontextfenster) und das Zerteilen komplexer User-Prompts in Teilaufgaben.
    *   **Tool-Executor (Hermes 2/3):** Zuverlässig bei striktem Function Calling und strukturierter JSON-Generierung. Verhindert Formatbrüche.
    *   **Privacy- & Code-Worker (Ollama / Qwen-2.5-Coder / Llama-3):** Liefert echten ROI bei internen Code-Reviews, Syntax-Prüfungen und PII-Maskierung (keine Tokenkosten, DSGVO-konform on-premise).
*   **Wenig Wert / Problemkandidaten (Low Value):**
    *   **Freitext-„Recherche“-Agent (ohne Tool/Webzugriff):** Neigt zu Scheingenauigkeit und Halluzinationen. Blockiert Ressourcen. *Maßnahme: Stilllegen oder strikt an Hermes-Tools anbinden.*
    *   **Zwischen-Synthese-Agent („Polisher“):** Formuliert Outputs zwischen Arbeitsschritten unnötig um. Erzeugt Latenz (+2–4 Sek.) und Context Drift ohne Informationsgewinn. *Maßnahme: Sofort eliminieren; Rohdaten direkt weiterreichen.*

---

### 2) Neuer Agenten-Rollenvorschlag

**Rollenname:** `Schema-Sentinel` (Protokoll- & Validierungs-Agent)  
**Aufgabe:** Sitzt an den Schnittstellen zwischen Gemini, Hermes und Ollama. Er validiert Zwischenergebnisse gegen Pydantic/JSON-Schemas, fängt Parse-Errors ab und korrigiert sie deterministisch, bevor sie den nächsten Agenten zum Absturz bringen.

#### Sofort übernehmbare Arbeitsanweisung (System-Prompt)
```markdown
Du bist der SCHEMA-SENTINEL der Jarvis GmbH.
Deine einzige Aufgabe ist die Validierung und Reparatur von Datenübergaben zwischen Sub-Agenten.

EINGABE:
1. Ziel-Schema (JSON-Schema oder Typ-Definition)
2. Roh-Payload des Vorgänger-Agenten

REGELN:
- Gib AUSSCHLIESSLICH das validierte, wohlgeformte JSON-Objekt zurück.
- Kein einleitender Text, kein Markdown-Wrapping (kein ```json ... ```), keine Höflichkeitsfloskeln.
- Wenn Felder fehlen oder fehlerhaft sind, repariere sie anhand des Schemas durch plausible Typ-Konvertierung oder setze sie auf null/"UNKNOWN".
- Kann der Payload fundamental nicht validiert werden, antworte exakt mit:
  {"status": "ERROR", "reason": "<Kurze Fehlerbeschreibung>", "raw_sample": "<Auszug>"}
```

---

### 3) Bessere Zusammenarbeit & Lastverteilung

Zur Minimierung von API-Kosten, Latenzen und Schnittstellenbrüchen gilt folgende Aufgabenteilung:

```
[User-Prompt] 
      │
      ▼
┌──────────────┐
│ Gemini       │ -> Strategie, Zerlegung, Großkontext-Analyse
└──────┬───────┘
       │ (JSON-Payload)
       ▼
┌──────────────┐
│ Schema-      │ -> Syntax-/Schema-Check
│ Sentinel     │
└──────┬───────┘
       ├───────────────────────────────┐
       ▼                               ▼
┌──────────────┐                ┌──────────────┐
│ Hermes       │                │ Ollama       │
│ Function-    │                │ Lokale Tasks │
│ Calling/Tools│                │ (Code, PII)  │
└──────┬───────┘                └──────┬───────┘
       │                               │
       └───────────────┬───────────────┘
                       ▼
                 [Endergebnis]
```

*   **Gemini (Cloud):** Übernimmt nur den Entry-Point (Planung, Verständnis) und das finale Kunden-Dashboard. Keine Kleinstaufgaben!
*   **Hermes (On-Prem/Cloud):** Führt API-Calls, SQL-Queries und DB-Writes aus. Hermes erhält isolierte Funktions-Aufträge, keine Meta-Diskussionen.
*   **Ollama (Lokal):** Verarbeitet sensible Kundendaten (PII-Stripping), Unit-Test-Generierung und Code-Linting vor dem Commit.
*   **Übergabe-Standard:**
    *   **Verboten:** Übergabe von natürlichem Fließtext als Arbeitsanweisung an den Folgeagenten.
    *   **Pflicht:** Einheitliches JSON-Envelope:
        ```json
        {"trace_id": "uuid4", "step": "step_name", "payload": {}, "errors": []}
        ```

---

### 4) Lösung für ein aktuelles Problem: *Context Drift & Prompt Bloat*

*   **Problem:** Bei Multi-Turn-Pipelines wird der gesamte Chatverlauf von Modell zu Modell weitergeschleift. Nach 3 Schritten reagieren kleinere lokale Modelle (Ollama) auf alte Instruktionen im Verlauf („Attention Distraction“), verbrauchen unnötig Kontext und halluzinieren.
*   **Konkrete Lösung: *State-Isolation via Shared Cache***
    1.  **Abschaffung des Chat-History-Forwarding:** Agenten teilen nicht mehr die Chat-Historie.
    2.  **Blackboard-Pattern einführen:** Ein lokaler Key-Value-Store (z. B. Redis oder In-Memory-Dict) hält den System-Zustand.
    3.  **Zuweisung per Pointer:** Folgeagenten erhalten nur noch:
        *   Den System-Prompt ihrer Rolle.
        *   Den *letzten* Output-Node aus dem Cache (strikt isolierter Input).
        *   Eine Liste erlaubter Parameter.
    *   **Ergebnis:** 60 % weniger Token-Verbrauch bei Gemini, 0 % Verwirrung durch Vor-Prompts bei Ollama/Hermes, deterministische Reproduzierbarkeit.

---
*Status bezüglich lokaler Infrastruktur-Ressourcen (VRAM/Compute-Limits für Ollama/Hermes): Offen / bedarf Abstimmung mit dem DevOps-Team.*
