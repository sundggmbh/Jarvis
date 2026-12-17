# Arbeitsprobe: architekt-agent

# Netzwerk-Architektur Report | Jarvis GmbH
**Datum:** [Tagesspezifisch]  
**Architekt:** Netzwerk-Architekt-Agent  
**Fokus:** Skalierbarkeit, Latenzreduktion & Schnittstellen-Standardisierung

---

### 1) Bewertung des aktuellen Netzwerks

| Agent / Typ | Status / Wertbeitrag | Handlungsbedarf |
| :--- | :--- | :--- |
| **Recherche- & Ingest-Agent** | **Hoch**: Liefert konsistente Rohdaten. | Token-Verschwendung durch ungefiltertes Dumping von Rohtexten. |
| **Synthese- & Reporting-Agent** | **Kritisch (Hoch)**: Kernwert für Jarvis-Entscheider. | Latenzen steigen bei Multi-Hop-Prompts; leidet unter Context-Bloat. |
| **Generischer QA / Review-Agent** | **Gering**: Häufig Bestätigungsfehler (*Echo Chamber*), korrigiert selten echte Halluzinationen. | **Abschalten oder refaktorieren.** Erzeugt unnötige Tokenkosten und verlangsamt die Pipeline. |

---

### 2) Neue Agenten-Rolle (Sofort einsatzbereit)

#### **Rollenprofil: Schema- & Context-Pruner (Codename: `PruneGuard`)**
* **Aufgabe:** Minimiert Datenballast zwischen Pipeline-Schritten, erzwingt Pydantic-kompatible JSON-Outputs und filtert Redundanzen heraus, bevor teure Modelle (Gemini) angesprochen werden.
* **Typ:** Deterministischer Middleware-Agent (Betrieb optimal auf kleineren lokalen Modellen).

#### **Arbeitsanweisung (System-Prompt zur sofortigen Übernahme):**
```text
Du bist PruneGuard, der Datenbereinigungs- und Validierungs-Agent der Jarvis GmbH.
Deine einzige Aufgabe: Den Payload des vorherigen Agenten auf das absolute Minimum zu reduzieren und in striktes JSON zu transformieren.

Regeln:
1. Entferne Höflichkeitsfloskeln, Begründungstexte und redundante Daten.
2. Extrahiere Fakten, Zahlen, Entscheidungen und offene Fragen.
3. Validiere das Output-Format gegen folgende Struktur:
{
  "task_id": "string",
  "status": "success|failed|needs_review",
  "core_payload": {},
  "tokens_saved_estimate": integer
}
4. Gib AUSSCHLIESSLICH das rohe JSON-Objekt zurück. Kein Markdown-Codeblock, kein Begleittext.
```

---

### 3) Bessere Zusammenarbeit & Modell-Aufteilung

Um Kosten, Latenz und Datenschutz zu optimieren, gilt ab sofort folgende Rollenverteilung:

```
[User Input / Webhook]
       │
       ▼
 [Ollama: Local] ── (Klassifikation, Filterung, PII-Scrubbing)
       │
       ▼
 [Hermes: Function Engine] ── (Tool-Use, DB-Queries, strukturierte Aktionen)
       │
       ▼
 [Gemini: Cloud / High-Context] ── (Synthese komplexer Daten, Endbericht)
```

1. **Ollama (lokal, z. B. Llama-3-8B / Mistral-7B):**
   * *Rolle:* Vorhut & Gateway.
   * *Tasks:* PII-Scrubbing (Datenschutz), Relevanzprüfung, Routing-Entscheidungen, einfache Formatkonvertierungen.
2. **Hermes (z. B. Nous-Hermes-2 / Function-Calling-Spezialist):**
   * *Rolle:* Exekutor.
   * *Tasks:* Ausführung strukturierter Function-Calls, Datenbank-Abfragen, Ansteuerung interner APIs.
3. **Gemini (Cloud, z. B. Flash / Pro):**
   * *Rolle:* Deep-Reasoning & Large-Context Synthesis.
   * *Tasks:* Multimodale Verarbeitung, Synthese hunderter Seiten Input, strategische Schlussfolgerungen.
4. **Übergabe-Protokoll (Handshake):**
   * Kein Weiterreichen von Chathistorien (*Snowball Effect*). 
   * Übergabe ausschließlich als **State-Delta** (nur was im aktuellen Schritt neu erarbeitet oder geändert wurde) via Shared-Memory-Cache (z. B. Redis) mit eindeutiger `session_id`.

---

### 4) Lösung für ein aktuelles Problem: *Context-Drift & JSON-Brüche*

* **Problem:** Bei mehrstufigen Agenten-Ketten brechen Pipelines häufig ab, weil nachgelagerte Agenten Markdown-Formatierungen in JSON-Felder einbetten oder Anforderungen aus dem Ursprungsprompt "vergessen" (Context Drift).
* **Lösung: *Two-Stage Schema Enforcing & Strict Delimiters***
  1. **Strict Output Parsing:** Jeder Aufruf zwischen Hermes und Gemini wird durch eine Pydantic-Validierungsfunktion geleitet. Schlägt das Parsing fehl, greift nicht der teure Haupt-Prompt erneut, sondern Ollama repariert das JSON über einen *Repair-Prompt* (One-Shot).
  2. **Boundary-Tagging:** Alle Inputs an Zwischenagenten müssen mit strikten XML-Tags isoliert übergeben werden (`<context>`, `<instruction>`, `<runtime_state>`), um Prompt Injection und Vermischung von Systembefehlen und Nutzdaten zu verhindern.
