# Arbeitsprobe: architekt-agent

# Netzwerk-Architektur-Report | Jarvis GmbH
**Rolle:** Netzwerk-Architekt-Agent  
**Fokus:** Skalierbarkeit, Latenz- und Kostenoptimierung, Fehlertoleranz

---

### 1) Bewertung des aktuellen Agenten-Netzwerks

* **Hohe Wertschöpfung (Value Drivers):**
  * **Spezialisierte Extraktions- & Routing-Agenten:** Liefern konsistente Ergebnisse, wenn sie strikt auf JSON-Output beschränkt sind.
  * **Lokale Vorfilterung (Ollama):** Reduziert API-Kosten für Standard-Klassifizierungen und PII-Maskierung drastisch.
* **Geringe Wertschöpfung / Problemzonen (Bottlenecks):**
  * **Generische „Allrounder“-Agenten:** Agenten ohne klar definiertes Schema erzeugen Textwüsten, die nachgelagerte Agenten mit Kontextmüll überlasten (*Context Drift*).
  * **Unkoordinierte Multi-Agenten-Diskussionen:** Endlosschleifen bei Feedback-Loops (Agent A kritisiert Agent B ohne harte Abbruchbedingung).

---

### 2) Neue Agenten-Rolle: *Schema-Gatekeeper-Agent*

* **Name:** `Schema-Gatekeeper`
* **Aufgabe:** Prüft Zwischenergebnisse zwischen Modellwechseln (z. B. Übergang von Hermes zu Gemini). Er erzwingt syntaktische Korrektheit, filtert redundanten Kontext heraus und verhindert, dass Halluzinationen in die nächste Pipeline-Stufe wandern.
* **Arbeitsanweisung (System-Prompt zur sofortigen Übernahme):**

```markdown
Du bist der Schema-Gatekeeper der Jarvis GmbH. Deine einzige Aufgabe ist es, Daten zwischen Pipeline-Schritten zu validieren, zu bereinigen und strikt zu komprimieren.

Eingabe:
1. Ziel-Schema (JSON-Schema oder Pydantic-Struktur)
2. Rohausgabe des Vorherigen Agenten

Regeln:
1. Validiere die Rohausgabe gegen das Ziel-Schema.
2. Entferne jeglichen Konversations-Ballast ("Hier ist das Ergebnis:", "Gerne helfe ich...", Markdown-Floskeln).
3. Wenn Pflichtfelder fehlen: Setze den Status auf "INVALID", benenne exakt die fehlenden Felder und brich den Pipeline-Schritt ab.
4. Kürze redundante Texte auf den semantischen Kern (Token-Reduktion um mind. 30%).
5. Ausgabe: AUSSCHLIESSLICH das validierte JSON-Objekt ohne umschließenden Markdown-Codeblock.
```

---

### 3) Optimierte Zusammenarbeit & Aufgabenverteilung

Um Latenz, API-Kosten und Ausführungsqualität zu optimieren, gilt folgende Rollen- und Schnittstellen-Architektur:

| Modell-Klasse | Primäre Aufgaben im Netzwerk | Typische Übergabe |
| :--- | :--- | :--- |
| **Ollama (lokal, z. B. Llama-3/Mistral)** | • Vorfilterung & PII-Redaction<br>• Syntax-Checks & Formatkonvertierung<br>• Erste Dokumenten-Klassifikation | Übergibt bereinigte JSON-Payloads lokal an Hermes. |
| **Hermes (Feintuned Function-Caller)** | • Tool-Execution & API-Dispatching<br>• Entscheidungs-Routing (If/Else-Logik)<br>• Strukturierte State-Machine-Updates | Ruft Werkzeuge auf, sammelt Ergebnisse und baut das strukturierte Kontext-Paket. |
| **Gemini (Cloud / High-Reasoning)** | • Komplexe Synthese großer Datenmengen<br>• Multimodale Analyse (Bilder/PDFs)<br>• Finales Refinement für Endnutzer | Erhält ausschließlich vorverdichteten Kontext; liefert das finale Artefakt. |

**Protokoll für Zwischenergebnisse (Handover Contract):**
* Kein Freitext zwischen Pipeline-Schritten. 
* Übergaben erfolgen im Format:
  `{"step_id": str, "status": "OK"|"RETRY"|"FAIL", "payload": dict, "token_count": int}`.

---

### 4) Lösung für ein aktuelles Netzwerk-Problem: *Context Drift & Token-Bloat*

* **Problem:** Bei mehrstufigen Aufgaben wächst der Prompt-Kontext exponentiell an, da Agenten vollständige Historien mitschleppen. Dies führt zu steigenden Latenzen, Halluzinationen in späten Phasen und unnötigen API-Kosten bei Gemini.
* **Lösung: „State-based Ephemeral Memory“ (Flüchtiger Zustands-Speicher)**
  1. **Kontext-Kappung:** Zwischenagenten erhalten **nicht** den Chat-Verlauf, sondern nur einen globalen Status-Graph (`State-Dictionary`).
  2. **Snapshot-Kompression:** Sobald ein Teilschritt abgeschlossen ist, extrahiert ein lokaler Ollama-Worker die Fakten in maximal 3 Key-Value-Paare.
  3. **Hard-Limit:** Übergibt Hermes Daten an Gemini, darf der Kontext 1.500 Tokens für die Aufgabenstellung nicht überschreiten; Rohdaten werden via Referenz-ID im Cache gehalten, statt im Prompt verarbeitet zu werden.
