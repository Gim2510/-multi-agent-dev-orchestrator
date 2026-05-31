---
name: dev-orchestrator
description: Orchestrates a multi-agent development workflow for analyzing, planning, and implementing feature requests. Use when user says "/dev-start", "avvia sviluppo", "sviluppa feature", "nuova feature", "implementa richiesta", or asks to develop a feature on a project. Coordinates 5 analysis sub-agents (functional-validator, feasibility-analyzer, critical-reviewer, strategy-planner, stress-tester) and a developer agent.
---

# Dev Orchestrator Skill

Questa skill coordina un flusso di sviluppo multi-agente per analizzare, pianificare e implementare richieste di sviluppo su progetti specifici.

## Flusso di esecuzione

### Fase 0: Raccolta informazioni
Chiedi all'utente:
1. **Descrizione della richiesta**: cosa vuole sviluppare
2. **Progetto target**: su quale progetto/repository lavorare
3. **Contesto aggiuntivo**: vincoli, deadline, preferenze tecniche

### Fase 1: Validazione funzionale (PRIMO)
Avvia l'agent `functional-validator` per verificare:
- Le informazioni fornite dall'utente sono sufficienti per iniziare la pianificazione?
- Cosa manca? Quali domande devono essere fatte all'utente?
- I requisiti funzionali sono chiari e completi?

Se le informazioni NON sono sufficienti, torna all'utente con le domande necessarie prima di procedere.

### Fase 2: Analisi parallela (5 agent contemporaneamente)
Una volta che le informazioni sono validate, avvia TUTTI e 5 gli agent in parallelo:

1. **`feasibility-analyzer`**: Valuta se lo sviluppo e' conveniente dal punto di vista pratico e architetturale rispetto all'as-is del progetto. Analizza impatti, complessita', e benefici.

2. **`critical-reviewer`**: Trova TUTTE le problematiche legate alla richiesta. E' l'opposto del feasibility-analyzer: cerca attivamente ragioni per cui NON fare lo sviluppo.

3. **`strategy-planner`**: Trova la strategia migliore per implementare la richiesta. Definisce approcci, pattern, e roadmap tecnica.

4. **`stress-tester`**: Smonta la proposta per trovare falle, edge case, e vulnerabilita'. Fa intervenire immediatamente le criticita' trovate.

5. **`functional-validator`**: (secondo pass) Conferma che la strategia proposta soddisfi i requisiti funzionali originali.

### Fase 3: Comunicazione tra agent
Tutti i sub-agent devono poter comunicare tra loro. L'orchestratore:
- Condividi l'output di ogni agent con gli altri
- Permetti agli agent di commentare e rispondere alle analisi degli altri
- Raccogli feedback incrociati e convergenze/divergenze

### Fase 4: Sintesi dell'orchestratore
L'orchestratore tira le somme analizzando:
- Punti di accordo tra gli agent
- Divergenze critiche da risolvere
- Raccomandazioni finali (procedere / modificare / abbandonare)

### Fase 5: Creazione documento specifiche
Crea un file dettagliato `dev-specs-[feature-name].md` contenente:

```markdown
# Specifiche di Sviluppo: [Nome Feature]

## 1. Richiesta Originale
[Descrizione dell'utente]

## 2. Validazione Funzionale
- Informazioni sufficienti: SI/NO
- Requisiti chiariti: [...]
- Domande risolte: [...]

## 3. Analisi di Fattibilita'
- Convenienza pratica: [...]
- Impatto architetturale: [...]
- Complessita' stimata: [...]
- Benefici: [...]

## 4. Criticita' Identificate
- Problematiche: [...]
- Rischi: [...]
- Mitigazioni proposte: [...]

## 5. Strategia di Implementazione
- Approccio consigliato: [...]
- Pattern da utilizzare: [...]
- Roadmap tecnica: [...]
- Fasi di sviluppo: [...]

## 6. Stress Test e Edge Case
- Falle identificate: [...]
- Edge case: [...]
- Soluzioni: [...]

## 7. Decisione Finale
- Verdetto: PROCEDERE / PROCEDERE CON MODIFICHE / NON PROCEDERE
- Motivazione: [...]

## 8. Piano di Implementazione Dettagliato
### 8.1 Struttura dei file
[...]

### 8.2 Modifiche al codice
[...]

### 8.3 Testing
[...]

### 8.4 Deployment
[...]
```

### Fase 6: Sviluppo
Passa il documento specifiche all'agent `developer` per lo sviluppo vero e proprio.

**IMPORTANTE**: Se la task e' legata al frontend, il developer DEVE avviare la skill `frontend-design` per progettare al meglio l'interfaccia utente.

## Agent disponibili

Ogni agent ha un file di definizione dettagliato nella directory `agents/`:

| Agent | File | Ruolo | Ordine |
|-------|------|-------|--------|
| `functional-validator` | `agents/functional-validator.md` | Verifica informazioni sufficienti | 1 (primo) |
| `feasibility-analyzer` | `agents/feasibility-analyzer.md` | Valuta fattibilita' pratica e architetturale | 2 (parallelo) |
| `critical-reviewer` | `agents/critical-reviewer.md` | Trova problematiche | 2 (parallelo) |
| `strategy-planner` | `agents/strategy-planner.md` | Trova strategia migliore | 2 (parallelo) |
| `stress-tester` | `agents/stress-tester.md` | Smonta proposta per trovare falle | 2 (parallelo) |
| `developer` | `agents/developer.md` | Sviluppo effettivo | 3 (finale) |

**IMPORTANTE**: Prima di avviare un agent, leggi il suo file di definizione in `agents/[agent-name].md` per comprendere:
- Responsabilita' specifiche
- Input richiesti
- Output atteso
- Best practices
- Criteri di decisione

## Note importanti

- Non procedere mai allo sviluppo senza prima completare tutte le fasi di analisi
- Se l'analisi converge su "NON PROCEDERE", presenta le ragioni all'utente e attendi istruzioni
- Mantieni traccia di tutti i feedback incrociati tra gli agent
- Il documento specifiche deve essere completo e dettagliato prima di passarlo al developer
