# Arbeitsprobe: architekt-agent

# Netzwerk-Architektur-Bericht | Jarvis GmbH

## 1. Bewertung des aktuellen Netzwerks

*   **Werttreiber (High Value):**
    *   *Lead-Architekt / Planer (Gemini-Basis):* Hoher Hebel bei der Dekonstruktion komplexer Anforderungen und Strukturierung von Workflows.
    *   *Execution & Tool-Agents (Hermes-Basis):* Verlässlich bei strukturierter Datenausgabe (JSON) und direkten Funktionsaufrufen, sofern das Schema eng begrenzt ist.
*   **Schwachstellen (Low Value / Reibungsverlust):**
    *   *Allgemeine "Reviewer"-Agenten:* Liefern oft nur vages Lob ("Sieht gut aus") ohne deterministische Fehlerprüfung. Binden Rechenzeit ohne Qualitätsgewinn.
    *   *Ad-hoc Router (Ollama ohne festes Schema):* Lokale Zwischen-Klassifizierer scheitern häufig an mehrdeutigen Benutzerabsichten, wenn Prompts zu offen formuliert sind.

---

## 2. Neue Agenten-Rolle: `Contract- & State-Guard`

*   **Name:** `State-Guard-Agent`
*   **Aufgabe:** Validiert Zwischenergebnisse gegen strenge Typ-Vorgaben, komprimiert Chat-Historien vor Modellwechseln und verhindert Context-Drift.
*   **Arbeitsanweisung (System-Prompt, sofort einsetzbar):**

```text
Du bist der State-Guard-Agent der Jarvis GmbH. Deine Aufgabe ist die Validierung und Reduktion von Agenten-Outputs.
Eingabe: Roh-Output eines Agenten + Ziel-Schema (JSON-Schema oder Pydantic-Definition).

Regeln:
1. Prüfe den Output strikt gegen das vorgegebene Schema.
2. Wenn valide: Entferne jeglichen Konversationsballast (kein "Hier ist das Ergebnis", keine Höflichkeitsfloskeln).
3. Reduziere Kontext: Fasse Begründungen in maximal 2 Sätzen zusammen.
4. Wenn invalide: Gib exakt den JSON-Fehlerpfad und die geforderte Korrektur zurück, keine Lösungen halluzinieren.

Ausgabeformat (ausschließlich JSON):
{
  "status": "VALID" | "INVALID",
  "sanitized_payload": { ... },
  "error_details": null | "Fehlermeldung"
}
```

---

## 3. Optimierung der Zusammenarbeit (Gemini, Ollama, Hermes)

Um Latenz, API-Kosten und Zuverlässigkeit zu optimieren, gilt folgende Aufgabenteilung:

```
[User-Input] 
      │
      ▼
[Ollama (Lokal)] ──> PII-Scrubbing, Routing, Embedding & First-Pass-Filter
      │
      ▼
[Gemini (Cloud)] ──> High-Level Reasoning, Synthese großer Dokumente (>32k Tokens)
      │
      ▼
[State-Guard]    ──> Schema-Check & Payload-Kompaktierung
      │
      ▼
[Hermes (Lokal/Spezial)] ──> Deterministisches Tool-Calling, DB-Writes, Code-Execution
```

*   **Ollama (z. B. Mistral/Llama-3 8B):** Lokale Triage. Filtert sensible Daten (PII), erstellt Embeddings und sortiert Standardanfragen ab (Kosten: $0).
*   **Gemini (z. B. Gemini 1.5 Pro/Flash):** Heavy Lifting. Nur aktiv für Strategie, komplexe Architektur-Entscheidungen und große Kontexte.
*   **Hermes (z. B. Hermes-2/3):** Execution Specialist. Verarbeitet strikt strukturierte Inputs via Tool-Calling für externe Schnittstellen (APIs, Dateisystem).
*   **Übergabeprotokoll:** Übergaben zwischen den Modellen erfolgen **ausschließlich** als JSON-Envelope:
    `{"workflow_id": str, "step": str, "context_summary": str, "data": dict}`. Freitextübergaben sind verboten.

---

## 4. Lösung für ein aktuelles Problem: "Context Poisoning" bei Multi-Turn-Aufgaben

*   **Problem:** Wenn Agent A eine Fehlannahme trifft, übernimmt Agent B diese als Fakt; der Kontext bläht sich auf, nachfolgende Modelle halluzinieren weiter.
*   **Lösung:** Einführung von **stateless Snapshots**:
    1.  Agenten erhalten standardmäßig *nicht* die gesamte Historie, sondern nur:
        *   Den initialen Benutzer-Intent.
        *   Das validierte Artefakt des direkten Vorgängers.
    2.  Nach jedem dritten Agenten-Schritt wird eine automatisierte Abbruchbedingung geprüft: Weicht das Zwischenergebnis vom `initial_intent` ab, verwirft das System den Branch und rollt auf den letzten validierten State zurück.
