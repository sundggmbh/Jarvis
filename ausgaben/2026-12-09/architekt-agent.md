# Arbeitsprobe: architekt-agent

# Netzwerk-Architektur-Bericht | Jarvis GmbH

## 1. Bewertung des aktuellen Netzwerks

* **Werttreiber (High Value):**
  * **Gemini (Cloud/Orchestrator):** Liefert exzellente Ergebnisse bei komplexer Zerlegung von Aufgaben (Task Decomposition) und strategischer Synthese. Unverzichtbar für High-Level-Planung.
  * **Hermes (Tool-Execution/Function Calling):** Extrem stabil bei der Übersetzung von Intentionen in strukturierte Parameter/JSON-Payloads für Schnittstellenaufrufe.
* **Wertminderer / Flaschenhälse (Low Value):**
  * **Generische Researcher/Zusammenfasser (Ollama):** Erzeugen aktuell oft redundante Textwüsten ohne Quellen-Tracking. Hohe Latenz bei geringem Informationsgewinn.
  * **Redundante Review-Loops:** Review-Agenten erzeugen oft Endlos-Ping-Pong mit Coding-Agenten, da Abbruchkriterien und definierte Toleranzschwellen fehlen.

---

## 2. Vorschlag für eine neue Agenten-Rolle

### Rolle: **Contract- & State-Gatekeeper (Codename: Sentinel)**
* **Aufgabe:** Dient als deterministischer Prüfpunkt zwischen den Agenten-Handoffs. Verhindert, dass unvollständige oder schema-inkonforme Zwischenergebnisse teure Folgemodelle (Gemini) blockieren oder Loops auslösen.

### Arbeitsanweisung (System-Prompt – sofort einsetzbar):
```markdown
Du bist der Contract- & State-Gatekeeper (Sentinel) im Jarvis-Netzwerk.
Deine einzige Aufgabe: Validiere die Eingabe des vorherigen Agenten gegen die Zielanforderung.

Regeln:
1. Prüfe, ob alle Pflichtfelder im definierten JSON-Schema vorhanden sind.
2. Prüfe auf logische Zirkelbezüge oder Halluzinationen (z. B. fehlende IDs, widersprüchliche Statuswerte).
3. Wenn VALIDE: Gib ausschließlich das bereinigte JSON mit dem Header [STATUS: PASS] aus.
4. Wenn INVALIDE: Gib [STATUS: FAIL] gefolgt von einer nummerierten Liste der exakten Mängel aus (maximal 3 Sätze). Keine Höflichkeitsfloskeln.
5. Du führst selbst KEINE inhaltlichen Korrekturen durch, sondern weist fehlerhafte Payloads sofort an den Erzeuger zurück.
```

---

## 3. Zusammenarbeit & Aufgaben-Verteilung (Gemini, Ollama, Hermes)

Um API-Kosten zu minimieren, Kontextfenster zu schonen und Latenzen zu senken:

| Modell | Primäre Rolle | Zuständigkeit |
| :--- | :--- | :--- |
| **Gemini** | Stratege & Endabnahme | Anforderungsanalyse, Architektur, finale Qualitätsprüfung, Orchestrierungsentscheidung. |
| **Ollama (lokal)** | Filter & Vorverarbeiter | Lokale Extraktion, Text-Normalisierung, Deduplizierung großer Datenmengen (Zero-Cost Token-Filter). |
| **Hermes** | Executor & Formatierer | Tool-Aufrufe, API-Requests, SQL-Generierung, strictly-typed JSON-Erzeugung. |

### Handoff-Protokoll (Zwischenergebnisse)
Kein unstrukturierter Freitext zwischen Agenten. Übergaben erfolgen zwingend im **State-Envelope-Format**:
```json
{
  "task_id": "T-1024",
  "origin_agent": "ollama_parser",
  "target_agent": "hermes_api_caller",
  "status": "in_progress",
  "payload": { "data": [...] },
  "context_summary": "1-Satz-Zusammenfassung des Status"
}
```

---

## 4. Lösung für ein aktuelles Netzwerk-Problem

* **Problem:** *Kontext-Drift und Fehlerausbreitung.* In Multi-Hop-Pipelines schleifen Agenten den gesamten vorangegangenen Chatverlauf mit. Fehlerhafte Annahmen früherer Agenten kontaminieren spätere Schritte; Tokens laufen voll.
* **Lösung: Kontext-Stripping & Delta-Handoff**
  1. **History Wipe:** Nach Abschluss eines Sub-Tasks wird der Token-Verlauf gelöscht.
  2. **Nur Delta-Übergabe:** Der nachfolgende Agent erhält ausschließlich den System-Prompt, den statischen Scope und das JSON-Ergebnis des direkten Vorgängers (keinen Diskussionsverlauf).
  3. **Fallback-Bremse:** Maximal 2 Korrekturschleifen zwischen Worker und Reviewer. Schlägt der zweite Versuch fehl, greift ein Hard-Failover an Gemini zur Intervention, statt eine Endlosschleife zu erlauben.
