---
title: "Knowledge Base V5 — Sistema Integrato di Governance, Architettura ed Assurance del Software Assistito da LLM"
document_type: "informational-knowledge-base"
version: "V5"
primary_source: "Assurance del Software Assistito da LLM: Principi, Verifica, Evidenze e Governance"
primary_author: "Cristian Evangelisti"
license: "GNU Free Documentation License (GNU FDL), versione 1.3 o successiva"
language: "it"
sections: ["1", "2", "3", "4", "5", "6", "7"]
last_section: "7.8"
epistemic_tags_l1: ["EXPLICIT", "FORMALIZED", "INFERRED", "UNRESOLVED"]
project_states_l2: ["FACT", "ASSUMPTION", "HYPOTHESIS", "RECOMMENDATION", "UNKNOWN"]
external_artifact_tags: ["EXT_COOKBOOK", "NOT_VERIFIABLE"]
---

# KNOWLEDGE BASE V5 — INFORMATIONAL KNOWLEDGE BASE
***Sistema Integrato di Governance, Architettura ed Assurance del Software Assistito da LLM***

*Corpus Tecnico-Epistemico di Sintesi Operativa Derivato dal Manuale Primario*  
**Autore di Riferimento della Fonte Primaria:** Cristian Evangelisti  
**Licenza della Fonte:** GNU Free Documentation License (GNU FDL), versione 1.3 o successiva  

---

## 1. SCOPO, CONVENZIONI E QUADRO EPISTEMICO DI GOVERNANCE

### 1.1 Scopo del Documento
La presente **Knowledge Base V5 (Informational KB)** raccoglie una sintesi strutturata di principi, definizioni formali, regole operative ed estratti selezionati dal manuale primario *«Assurance del Software Assistito da LLM: Principi, Verifica, Evidenze e Governance»*. Essa non riproduce integralmente il testo completo dei capitoli, dei template didattici, degli script CI/CD, dei JSON Schema né delle configurazioni di piattaforma del manuale, ed è strutturata affinché un agente computazionale, un Large Language Model (LLM) o un valutatore umano sia in grado di:
1. Applicare le definizioni, gli assiomi, le tassonomie e le relazioni causali sintetizzate nella KB;
2. Utilizzare i modelli qualitativi, parametrici ed euristici esposti, tenendo conto delle condizioni di validità e dei parametri demandati a calibrazione di policy locale;
3. Comprendere, verificare e far rispettare i contratti logici, le tuple e le condizioni di validità incluse;
4. Eseguire concettualmente e proceduralmente i protocolli di collaudo, confinamento, triage, gate ed esercizio controllato documentati;
5. Interpretare il funzionamento e le interfacce degli script CI/CD, dei JSON Schema e delle configurazioni di piattaforma descritti, fermo restando che i sorgenti e gli schemi completi risiedono al di fuori del presente documento e non sono eseguibili né verificabili dalla sola KB;
6. Riconoscere le eccezioni, le condizioni limite di bordo (*edge cases*) e gli stati bloccanti;
7. Orientarsi attraverso una sintesi ragionata e un raccordo metodologico ai principali contenuti dei 33 Capitoli e delle 13 Appendici del manuale primario.

### 1.2 Quadro Epistemico Duplice e Regole di Trasparenza
Il documento applica simultaneamente e senza sovrapposizioni due quadri epistemici:

> [!NOTE]
> **Nota di Trasparenza Metodologica sulla Meta-Tassonomia:**  
> Le **14 Unità di Estrazione (UE-01 – UE-14)**, la matrice delle **27 dipendenze a monte** e i 4 tag di qualificazione epistemica del Livello 1 (`[EXPLICIT]`, `[FORMALIZED]`, `[INFERRED]`, `[UNRESOLVED]`) costituiscono una meta-tassonomia ed un sistema di metadati organizzativi interni alla Knowledge Base, sviluppati per l'indicizzazione rigorosa e il recupero agentico. Essi non costituiscono una partizione formale né una nomenclatura originaria presente nel testo del manuale primario.

#### Livello 1: Tassonomia Master Governativa (Qualificazione delle Asserzioni della KB)
- **`[EXPLICIT]`**: Informazione o formula direttamente estratta dal manuale primario senza alcuna alterazione concettuale.
- **`[FORMALIZED]`**: Concetto, principio o procedura espressa in linguaggio naturale nel manuale primario tradotta fedelmente in notazione logico-matematica, tupla o algoritmo strutturato.
- **`[INFERRED]`**: Deduzione logica applicativa o estrapolazione direttamente derivata da premesse esplicite, chiaramente etichettata come deduzione e non spacciata per asserzione originaria.
- **`[UNRESOLVED]`**: Ambiguità, lacuna informativa o mancanza di quantificazione numerica identificata nel manuale primario, preservata intatta senza risoluzione arbitraria.

#### Livello 2: Tassonomia Originaria a Cinque Stati (Qualificazione dei Dati di Progetto)
- **`FACT`**: Proposizione verificata in modo oggettivo mediante misurazione empirica diretta, documentazione autoritativa immutabile o vincolo matematico accertato.
- **`ASSUMPTION`**: Presupposto operativo dato per vero per poter progettare o analizzare il sistema, non controllato direttamente e soggetto a falsificazione.
- **`HYPOTHESIS`**: Spiegazione o congettura provvisoria proposta per interpretare un fenomeno, in attesa di corroborazione o confutazione sperimentale.
- **`RECOMMENDATION`**: Linea guida, scelta progettuale o buona pratica suggerita, priva di cogenza formale assoluta a meno di esplicita inclusione nei requisiti approvati.
- **`UNKNOWN`**: Mancanza totale o parziale di evidenza empirica o teorica su una variabile critica. **Costituisce uno stato informativo valido e non deve mai essere forzato a PASS o FAIL.**

#### Asse Ortogonale: Metadati di Provenienza e Verificabilità degli Artefatti Esterni
Distinti dai tag epistemici del Livello 1 e dagli stati di progetto del Livello 2, i seguenti metadati qualificano la disponibilità e verificabilità degli artefatti esterni citati nella KB:
- **`EXT_COOKBOOK`**: Riferimento descrittivo a script CI/CD, schemi JSON, file YAML o profili operativi esterni al presente documento, il cui sorgente integrale risiede nel repository/appendici operative del manuale.
- **`NOT_VERIFIABLE`**: Artefatto o comportamento operativo la cui correttezza o eseguibilità non è verificabile sulla sola base della KB V5 in assenza del sorgente completo o di evidenza di esecuzione allegata.

### 1.3 Notazione Logica, Matematica e Grafica ASCII Adottata
- **Connettivi Proposizionali**: `NOT` (negazione `¬`), `AND` (congiunzione `∧`), `OR` (disgiunzione inclusiva `∨`), `XOR` (disgiunzione esclusiva `⊕`), `->` (implicazione materiale `→`), `<->` (doppia implicazione / equivalenza `↔`).
- **Quantificatori del Primo Ordine**: `forall x: P(x)` (quantificatore universale `∀`), `exists x: P(x)` (quantificatore esistenziale `∃`), `exists! x: P(x)` (quantificatore di esistenza unica `∃!`).
- **Relazioni Meta-Logiche ed Epistemiche**:
  - `|=` (conseguenza semantica / soddisfacimento / entailment `⊨`): `W AND S |= R` (se le assunzioni W e le specifiche S sono vere, i requisiti R sono semanticamente garantiti in tutti i modelli).
  - `|/=` (non-conseguenza semantica `⊭`): esistenza di almeno un controesempio in cui le premesse sono vere e la conclusione è falsa.
  - `|-` (derivabilità sintattica / turnstile `⊢`): la conclusione è dimostrabile mediante regole di inferenza formale.
  - `|/-` (non-derivabilità sintattica `⊬`): assenza di dimostrazione formale nel sistema di calcolo dato (`T_spec |/- _|_`).
  - `_|_` oppure `BOT` (contraddizione logica / falso assoluto `⊥`).
- **Convenzione dei Grafi di Dipendenza (DAG)**:
  - L'arco diretto `A -> B` (oppure `A → B`) indica convenzionalmente che **B dipende da A** e che **A precede e abilita B** nell'ordinamento topologico di esecuzione e validazione.
- **Varianti Notazionali e Uso Contestuale di `->`**: nei blocchi formali e nelle formule inline possono comparire gli equivalenti ASCII/LaTeX dei connettivi sopra elencati (`==>` / `\implies` per implicazione deduttiva; `<==>` / `\iff` per equivalenza; `\land`, `\lor`, `\models`, `\not\models`, `\forall`, `\exists`). Al di fuori delle espressioni proposizionali e dei DAG, la freccia `->` in elenchi e tabelle (es. §§ 3.4, 4.29) indica progressione di flusso o mappatura operativa.

---

## 2. LIVELLO 1 (L1) — VOCABOLARIO, ENTITÀ E TASSONOMIE FORMALI

### 2.1 Definizione Formale di Software Assurance
L'**Assurance del Software** (ISO/IEC/IEEE 15026-1:2025) è definita formalmente come:
> «Basi concrete per avere una fiducia fondata nel fatto che una determinata affermazione (*claim*) sia stata o sarà rispettata.»

Fare Assurance non significa raggiungere la certezza metafisica dell'assenza di bug, ma **costruire, documentare e valutare evidenze empiriche, matematiche e argomentative che giustifichino razionalmente la fiducia nell'affidabilità del sistema entro limiti precisi e contesti operativi dichiarati** `[EXPLICIT]`.

#### Le Tre Facce della Garanzia (Disambiguazione Giuridico-Tecnica)
| Termine | Domanda Fondamentale | Oggetto Pratico | Natura |
| :--- | :--- | :--- | :--- |
| **Assurance** | *"Su quali prove mi baso per fidarmi che funzioni?"* | Il dossier tecnico di prove, ragionamenti, limiti e invarianti che dimostra l'affidabilità tecnica. | Ingegneristica ed epistemica |
| **Warranty** | *"Cosa mi spetta legalmente se si rompe?"* | L'impegno commerciale o contrattuale di riparazione, sostituzione o rimborso economico in caso di vizi. | Giuridica e commerciale |
| **Insurance** | *"Chi paga i danni materiali se succede un disastro?"* | La polizza assicurativa che trasferisce a una compagnia terza i costi economici di un incidente. | Finanziaria e risarcitoria |

### 2.2 Il Triangolo Fondativo dell'Assurance Case
Un'argomentazione di sicurezza è una struttura deduttiva formalizzata dalla tupla:
```text
AssuranceCase = < Claim, Argument, Evidence, Assumptions >
```
- **Claim (C)**: Promessa tecnica precisa, non ambigua e falsificabile riguardante una proprietà del sistema (es. *"Nessun addebito supera il saldo disponibile"*).
- **Argument (A)**: Il filo logico-deduttivo che dimostra perché le evidenze raccolte supportano la claim tenendo conto dei presupposti operativi.
- **Evidence (E)**: Riscontro oggettivo, tracciabile, verificabile e riproducibile (log di esecuzione, dimostrazione formale, report di test, misura telemetrica).
- **Assumptions (ASM)**: Condizioni sul contesto o sull'ambiente esterno date per valide per sostenere il ragionamento, la cui rottura invalida l'argomentazione.

### 2.3 Il Modello Mondo-Macchina (Jackson & Zave)
Il software non opera nel vuoto; il danno (*Harm*) si manifesta sempre e soltanto nel Mondo fisico ($W$), mentre il codice manipola registri nella Macchina ($M$; nelle formule dei §§ 4.6, 4.8 e 4.9 l'implementazione candidata è indicata con $I$ o $I_{cand}$).
- **$W$ (World / Mondo)**: L'ambiente esterno che non controlliamo direttamente (utenti, reti fisiche, sensori, leggi della fisica, normative). Rappresenta le proprietà e le assunzioni ambientali.
- **$M$ (Machine / Macchina)**: L'hardware, il codice e i modelli computazionali che sviluppiamo e controlliamo direttamente.
- **$S$ (Specification / Specifica)**: Il contratto rigoroso alla frontiera dei fenomeni condivisi (*Shared Phenomena*) tra Mondo e Macchina. Fa riferimento solo a variabili che la macchina può leggere o scrivere direttamente.
- **$R$ (Requirements / Requisiti)**: Gli stati desiderati o i vincoli che devono valere nel Mondo reale (es. *"I treni non devono collidere"*).

#### Teorema di Adeguatezza dei Requisiti:
```text
(W AND S) |= R
```
Se il mondo reale rispetta le assunzioni $W$ e la macchina implementa fedelmente la specifica $S$, allora i requisiti di sistema $R$ risultano logicamente garantiti.  
*Demarcazione causale del fallimento:* Assumendo preventivamente dimostrata l'adeguatezza teorica della specifica ($(W_{assunto} \land S) \models R$, Capitolo 9), se il requisito $R$ fallisce nel mondo reale la causa risiede matematicamente in uno di due fattori:
1. **Difetto della Macchina**: `M |/= S` (il software ha violato la specifica);
2. **Difetto di Assunzione**: $W_{reale} \not\models W_{assunto}$ (la macchina ha rispettato $S$, ma il mondo non si è comportato come assunto).
Qualora invece la specifica stessa sia inadeguata o invalida ($(W_{assunto} \land S) \not\models R$), la garanzia su $R$ decade anche in presenza di $M \models S$ e $W_{reale} \models W_{assunto}$ (cfr. § 3.1).

### 2.4 Modello di Sicurezza Sistemico STAMP/STPA (Nancy Leveson)
- **Harm / Mishap (Danno)**: Evento terminale negativo che comporta perdite umane, ambientali o patrimoniali nel Mondo ($W$).
- **Hazard (Pericolo)**: Stato sistemico interno che, combinato con condizioni ambientali sfavorevoli, conduce inevitabilmente al danno.
- **Unsafe Control Action (UCA)**: Azione di controllo inadeguata emessa dal controllore (umano, software o agente LLM) derivante da un disallineamento tra il modello interno del processo (*mental model*) e lo stato reale del mondo.
- **Safety Invariant (Invariante di Sicurezza)**: Regola logica di stato o transizione che delimita il confine invalicabile tra operatività sicura e insorgenza dell'Hazard:  
  `forall s in ReachableStates: SafetyInvariant(s) == TRUE`

### 2.5 Tassonomia dell'Ecosistema AI e dei Modelli Generativi
- **Machine Learning Classico**: Algoritmi statistici (Supervisionato, Non supervisionato, Semi-supervisionato, Self-supervised). Soggetti a *Data Drift* (mutamento della distribuzione di input) e *Concept Drift* (mutamento della relazione tra input e output).
- **Deep Learning**: Reti neurali gerarchiche a molti livelli (CNN per griglie spaziali, RNN/LSTM per sequenze temporali ricorrenti, GNN per grafi relazionali soggette ad *oversmoothing*, Transformer basati su *Self-Attention*).
- **Reinforcement Learning (RL)**: Agente orientato a massimizzare una ricompensa cumulativa (*reward*) in un ambiente tramite una *policy*.
  - *Distinzione SFT vs RL*: Il *Supervised Fine-Tuning (SFT)* addestra il modello su coppie controllate istruzione-risposta massimizzando la probabilità statistica di quei token. Il *Reinforcement Learning* premia risposte generate autonomamente tramite funzioni di ricompensa (RLHF con feedback umano, RLAIF con feedback sintetico di AI, oppure algoritmi di ottimizzazione della policy quali **PPO**, che impiega una funzione di valore/*critic* implementata come rete separata o con condivisione parziale di strati/backbone rispetto all'actor, e **GRPO**, che elimina la necessità di una critic separata stimando la baseline relativamente a un gruppo di output campionati).
- **Architetture Generative**: LLM (trasduttori autoregressivi probabilistici), Diffusion Models (inversione del rumore gaussiano), GAN (reti antagoniste generatore-discriminatore), VAE (compressione variazionale in spazio latente continuo).
- **Large Language Models (LLM)**: Modelli linguistici a predizione autoregressiva del token successivo via softmax. Parametrizzati da iperparametri:
  - *Temperatura*: appiattisce la distribuzione; `T=0` teorizza il *greedy decoding* (selezione del token a probabilità massima), ma non garantisce il determinismo assoluto su GPU distribuite per via della non-associatività delle operazioni floating-point parallele.
  - *I 6 Limiti Strutturali degli LLM*: Allucinazione statistica (plausibilità senza verità), Mancanza di osservabilità empirica ($W \land S \models R$), Non-determinismo stocastico, Fragilità al contesto (*brittleness*), Compiacenza (*sycophancy*), Finestra di contesto finita (*Lost in the Middle*).

### 2.6 I Cinque Strati dell'Architettura AI Operativa
1. **Modello AI (AI Model)**: Artefatto contenente i pesi della rete neurale, il vocabolario del tokenizer e, secondo il formato, metadati o grafi computazionali. I formati non sono equivalenti sotto il profilo della sicurezza:
   - `Safetensors`: formato puramente tensoriale con metadati JSON passivi, privo di codice eseguibile alla deserializzazione.
   - `GGUF`: formato binario per pesi quantizzati che può tuttavia contenere metadati attivi quali template Jinja2 (`tokenizer.chat_template`), i quali vanno trattati come input non fidati e renderizzati in ambienti/motori sandboxati per prevenire SSTI/RCE o manipolazioni di prompt.
   - `ONNX`: formato a grafo computazionale (Protobuf), non equiparabile a un mero archivio tensoriale passivo; richiede controllo su runtime/parser, divieto o verifica rigorosa di operatori personalizzati (*custom operators*) e validazione dei percorsi per dati esterni (`external_data`).
   - Divieto categorico di formati basati su deserializzazione di codice arbitrario (`Pickle`), suscettibili di Remote Code Execution (RCE) all'atto del caricamento.
2. **Runtime di Esecuzione (AI Runtime)**: Ambiente software di basso livello che alloca la VRAM/RAM, compila i grafi tensoriali ed esegue l'inferenza tensoriale (`llama.cpp`, `vLLM`, `Ollama`, `TensorRT-LLM`). Gestisce la quantizzazione numerica (compressione da FP16/BF16 a INT8/INT4 con degrado controllato).
3. **Framework di Sviluppo**: Suite e librerie utilizzate a monte per costruire l'applicazione (`PyTorch`, `Transformers`, `HuggingFace`). Richiede monitoraggio rigoroso tramite Software Composition Analysis (SCA) e blocco delle versioni (*dependency pinning*).
4. **Agente AI (AI Agent)**: Entità software autonoma che impiega un LLM come motore di pianificazione per percepire l'ambiente, decidere piani ed eseguire comandi esterni (*tool calling*). Impone il principio del minimo privilegio e la mitigazione dell'*Excessive Agency*.
5. **Orchestratore di Sistema (AI Orchestrator)**: Linea difensiva deterministica dell'applicazione (`LangGraph`, `Semantic Kernel`, motori a stati finiti). Applica sanificazione degli input, timeout fail-safe a runtime contro loop infiniti e audit trail immutabile degli eventi.

### 2.7 Tassonomia dei Bias Cognitivi e Fattori Umani (Appendice ※)
- **Automation Bias**: Tendenza euristica a favorire le decisioni dell'automazione, commettendo errori di commissione (accettare raccomandazioni errate) o di omissione (non rilevare guasti non segnalati dall'AI).
- **Automation Complacency**: Decadimento della vigilanza e del monitoraggio umano indotto dall'affidabilità apparente dell'automazione in condizioni di carico concorrente (*multi-task load*).
- **Confirmation Bias & Sycophancy**: Tendenza umana a cercare conferme alle proprie convinzioni, amplificata dalla compiacenza algoritmica del modello che tende a dare ragione all'utente.
- **Anchoring Effect**: Influenza sproporzionata esercitata dalla prima bozza di codice o specifica generata dall'LLM sulle successive revisioni.
- **Cognitive Miser & Cognitive Offloading**: Propensione biologica al risparmio energetico mentale che porta a delegare compiti cognitivi complessi all'LLM disattivando il controllo metacognitivo.
- **Trust in Automation**: Calibrazione della fiducia; overtrust conduce al cattivo uso (*Misuse*), undertrust conduce all'abbandono (*Disuse*).
- **Overconfidence Effect**: Discrepanza tra sicurezza soggettiva esibita dall'operatore (o dal modello) e precisione oggettiva (*overprecision*).
- **Illusion of Explanatory Depth (IOED)**: Sovrastima della propria reale comprensione dei meccanismi causali interni del codice generato, favorita dalla lettura di spiegazioni testuali fluide.
- **Processing Fluency**: Euristica per cui testi stilisticamente eleganti e privi di errori sintattici vengono implicitamente giudicati come veri e corretti (*Plausibility Trap*).

---

## 3. LIVELLO 2 (L2) — GERARCHIE, DIPENDENZE E RELAZIONI TRASVERSALI

### 3.1 La Catena Logico-Deduttiva Principale dell'Assurance
La garanzia di affidabilità è strutturata secondo una gerarchia unidirezionale:
```text
DOMINIO DEL MONDO (W)
        |
        v
REQUISITI DI SISTEMA (R)
        |
        v
SPECIFICA SOFTWARE (S)
        |
        v
MACCHINA / IMPLEMENTAZIONE (M)
        |
        v
EVIDENZA INDIPENDENTE (E)
        |
        v
STATO DI ASSURANCE & DECISION GATE
```
*Teorema di Jackson & Zave:* La verifica della macchina/implementazione rispetto alla specifica ($M \models S$) è una condizione necessaria ma non sufficiente per l'assurance. Se le assunzioni sul contesto ($W$) sono false o incomplete, il soddisfacimento dei requisiti nel mondo reale fallisce:
```text
(M |= S) AND ((W_reale NOT |= W_assunto) OR ((W_assunto AND S) NOT |= R)) ===> R NON È GARANTITO (la garanzia di assurance decade; R può fallire nel mondo reale)
```
*Nota logica:* La mancata conseguenza semantica (`(W_assunto AND S) NOT |= R`) indica l'assenza di dimostrazione e l'esistenza di almeno un controesempio teorico, non la dimostrazione della negazione (`(W_assunto AND S) |= NOT R`), né implica che $R$ sia necessariamente violato in ogni stato effettivo del mondo reale.

### 3.2 Grafo delle Dipendenze a Monte tra le 14 Unità di Estrazione (UE-01 – UE-14)
Le 14 Unità Metodologiche definiscono un Grafo Aciclico Diretto (DAG) vincolante. Ciascuna unità eredita obbligatoriamente i vincoli delle unità a monte:

```text
            [UE-01: Epistemologia & Bias]
                          |
                          v
               [UE-02: Logica & Grafi]
                          |
                          v
       [UE-03: Problem Definition & STAMP/STPA]
             |                       |
             |                       v
             |           [UE-04: Spec S & Alloy 6]
             |                       |
             v                       v
     [UE-05: Assumptions, Traceability & AL] -------------------+
             |                            |                     |
             |                            v                     |
[UE-07: Sandboxing Host OS]   [UE-06: Independent Oracles]      |
             |                    |                             |
             |                    v                             |
             +-------> [UE-08: LLM Dev]                         |
                              |                                 |
                +-------------+-------------+                   |
                |                           |                   |
                v                           v                   |
   [UE-10: SAST/SCA/STRIDE]      [UE-09: Testing/Fuzzing]       |
                |                           |                   |
                +-------------+-------------+                   |
                              |                                 |
                              v                                 |
              [UE-11: Multi-Model Audit & IV&V]                 |
                              |                                 |
                              v                                 |
           [UE-12: Decision Gates & Dual Sign-off] <------------+
                              |
                              v
             [UE-13: Staging & Circuit Breakers]
                              |
                              v
               [UE-14: Change Impact & CI/CD]
```
*Nota sul diagramma:* Il grafo ASCII offre una vista schematica dei flussi principali (inclusa la dipendenza diretta `UE-05 -> UE-12`); l'elenco completo delle 27 dipendenze a monte — comprensivo degli archi diretti omessi dal grafico per leggibilità (es. `UE-01 -> UE-03`, `UE-02 -> UE-04/05`, `UE-03 -> UE-07`, `UE-06 -> UE-09`, `UE-07 -> UE-10`, `UE-06 -> UE-11`, `UE-07 -> UE-13`, `UE-12 -> UE-14`) — è definito dalla lista numerata sottostante.


#### Codifica delle 27 Dipendenze a Monte:
1. `UE-01 -> UE-02`: Notazione formale e grafi presuppongono la qualificazione epistemica `[FORMALIZED]`.
2. `UE-01 -> UE-03`: Problem definition e STAMP richiedono il contrasto ai bias cognitivi `[FORMALIZED]`.
3. `UE-02 -> UE-03`: Problem definition impone consistenza logica e formulazione in predicati `[FORMALIZED]`.
4. `UE-02 -> UE-04`: Tupla S e modelli relazionali Alloy 6 derivano dalla logica del primo ordine `[FORMALIZED]`.
5. `UE-03 -> UE-04`: Specifica formale deriva dalla demarcazione Mondo-Macchina e dagli Hazard `[FORMALIZED]`.
6. `UE-02 -> UE-05`: Grafo DAG di tracciabilità deriva dalla teoria dei grafi `[FORMALIZED]`.
7. `UE-03 -> UE-05`: Livelli AL e registro assunzioni derivano dalla classificazione del danno `[FORMALIZED]`.
8. `UE-04 -> UE-05`: Tracciabilità delle proprietà deriva dagli invarianti della Tupla S `[FORMALIZED]`.
9. `UE-04 -> UE-06`: Oracoli indipendenti derivano dalle postcondizioni della Tupla S `[FORMALIZED]`.
10. `UE-05 -> UE-06`: Rigore probatorio degli oracoli deriva dal livello AL prescritto `[FORMALIZED]`.
11. `UE-03 -> UE-07`: Confinamento host deriva dal blast radius del problema `[FORMALIZED]`.
12. `UE-05 -> UE-07`: Profondità di sandboxing deriva dall'Assurance Level `[FORMALIZED]`.
13. `UE-06 -> UE-08`: Generazione assistita richiede oracoli pregressi per disinnescare la tautologia `[FORMALIZED]`.
14. `UE-07 -> UE-08`: Sviluppo agentico richiede sandboxing e minima autorità attivi prima dell'avvio `[FORMALIZED]`.
15. `UE-06 -> UE-09`: PBT e Fuzzing derivano direttamente dagli oracoli di proprietà `[FORMALIZED]`.
16. `UE-08 -> UE-09`: Collaudo dinamico sollecita l'implementazione candidata generata `[FORMALIZED]`.
17. `UE-07 -> UE-10`: Analisi statica e verifiche sulle superfici modellate (raccordo con il threat modeling avviato in progettazione) operano entro il perimetro di confino `[FORMALIZED]`.
18. `UE-08 -> UE-10`: SAST/SCA e Secret Scanning ispezionano codice, prompt e dipendenze generate `[FORMALIZED]`.
19. `UE-06 -> UE-11`: Multi-Model Audit e IV&V richiedono oracoli indipendenti per non essere tautologici `[FORMALIZED]`.
20. `UE-09 -> UE-11`: Audit e verificatori consumano i controesempi estratti da PBT/Fuzzing `[FORMALIZED]`.
21. `UE-10 -> UE-11`: Audit e verificatori consumano i report di Taint e Filiera `[FORMALIZED]`.
22. `UE-05 -> UE-12`: Decision Gates applicano le regole di prova prescritte dal livello AL `[FORMALIZED]`.
23. `UE-11 -> UE-12`: Decision Gates consumano i verdetti dell'audit cieco e dell'IV&V `[FORMALIZED]`.
24. `UE-07 -> UE-13`: Staging e Circuit Breakers derivano dalle barriere architetturali di confino `[FORMALIZED]`.
25. `UE-12 -> UE-13`: Transizione a Canary e Staging richiede verdetto favorevole del Gate `[FORMALIZED]`.
26. `UE-12 -> UE-14`: Change Impact Analysis consuma lo storico delle decisioni e dei verbali di gate `[FORMALIZED]`.
27. `UE-13 -> UE-14`: Risk Register e Post-Mortem consumano la telemetria di esercizio `[FORMALIZED]`.
- *Interazioni trasversali non prescrittive*: `UE-10 -> UE-09` (i rilievi SAST guidano la generazione di test PBT mirati) e la sequenza macro-metodologica cumulativa costituiscono estrapolazioni operative `[INFERRED]`.
- *Collocazione metodologica di Threat Modeling, verifiche statiche e Red Teaming (Cap. 17 e Cap. 19, Sez. 1)*: nel manuale primario il **Threat Modeling** è un'attività analitica condotta *prima o durante la progettazione*; nella meta-tassonomia della KB, il raggruppamento con `STRIDE` in `UE-10` riguarda il raccordo con la verifica su codice, dipendenze e superfici implementate svolta tramite **SAST/SCA** (Cap. 17), distinta dal **Red Teaming** (Cap. 19, Sez. 1), che costituisce una verifica avversariale empirica a valle `[EXPLICIT / INFERRED]`.

### 3.3 Gerarchia dei Livelli di Assurance (AL-0 – AL-3)
La classificazione AL governa proporzionatamente il rigore metodologico, gli oracoli e l'architettura:
- **AL-0 (Rischio Trascurabile)**: Test informale locale; ammessi oracoli euristici generati dal modello; nessuna barriera vincolante richiesta.
- **AL-1 (Rischio Basso)**: Suite automatizzata di unit/integration test in CI reale su runtime deterministico; statement coverage documentata; peer review interna.
- **AL-2 (Rischio Medio / Business-Critical)**: Sandboxing rigido obbligatorio; isolamento del Functional Core; Branch coverage documentata; SAST con tolleranza zero su vulnerabilità note; Property-Based Testing con oracoli indipendenti; divieto di oracoli scritti dallo stesso LLM; Mutation Score verificato `>= 80%` (mutmut); audit umano di dominio obbligatorio.
- **AL-3 (Rischio Alto / Safety/Mission-Critical)**: Esecuzione diretta di codice LLM interdetta; isolamento a livello hypervisor/MicroVM o estromissione dell'AI da funzioni esecutive; Dimostrazione formale degli invarianti di sicurezza (Alloy, SMT, Model Checking); Copertura MC/DC 100% (verificata tramite strumenti dedicati compatibili con il linguaggio/compilatore target, non coperta da tool di sola branch/statement coverage come `Coverage.py` citato in § 7.4); Fuzzing avversariale intensivo fino a convergenza della copertura e assenza di crash (entro grammatica e spazio campionati, in coerenza con § 5.4 e § 6.2); Oracoli matematici terzi indipendenti; assenza assoluta di flaky tests; Dual Sign-off vincolante (Lead Security Auditor + Domain Expert); divieto categorico di override.

### 3.4 La Tracciabilità a Tre Dimensioni nel Grafo DAG
La tracciabilità dell'assurance opera come grafo aciclico diretto con tracciamento tridimensionale continuo. Il diagramma seguente raffigura gli **8 nodi principali** lungo le tre dimensioni (ulteriori entità richiamate nelle proprietà topologiche sottostanti — quali modulo eseguibile `Imp`, nodo di approvazione `App` e assunzione `Asm` — completano il grafo di tracciabilità pur non comparendo nel grafico):
```text
[DIMENSIONE 1: REQUISITI]   Obiettivo (Cap. 1) -> Requisito (Cap. 4) -> Invariante (Cap. 6)
                                        │
                                        ▼ (Verificato da)
[DIMENSIONE 2: EVIDENZE]    Oracolo (Cap. 11) -> Test (Cap. 16-18) -> Risultato (Cap. 23)
                                        │
                                        ▼ (Correlato a)
[DIMENSIONE 3: ANOMALIE]    Discrepanza aperta (Cap. 22) -> Rischio Residuo (Cap. 30)
```
*Le Tre Proprietà Topologiche del Grafo di Tracciabilità:*
1. **Connettività Completa (Reachability)**: Per ogni obiettivo critico $Obj$, esiste un cammino orientato finito che termina in un nodo di approvazione $App$.
2. **Tracciabilità dell'Implementazione**: Per ogni modulo eseguibile $Imp$, esiste un cammino di derivazione a ritroso che risale a un requisito approvato $Req$ (assenza di codice orfano / *Ghost Code*).
3. **Consistenza di Stato**: Un nodo di approvazione è valido se e solo se per tutte le evidenze $Res$ e assunzioni $Asm$ nel suo cono di dipendenza a monte vale:  
   `Res == PASS AND Asm != FALSIFIED`

*(Nota di coerenza: in piena convergenza tra Cap. 7 Sez. 5.2 emendato, Cap. 12 Sez. 7.2 e Cap. 23 Sez. 5.3, la condizione di coerenza di stato per l'approvazione formale esige congiuntamente res == PASS e asm == VERIFIED. Qualsiasi assunzione non verificata (UNVERIFIED) o incognita (UNKNOWN) non presidiata da confinamento approvato determina l'arresto vincolante al Decision Gate.)*

### 3.5 Architettura di Confinamento a 5 Strati (Defense-in-Depth)
L'esecuzione del codice assistito da LLM è incapsulata gerarchicamente:
```text
Strato 1: Kernel Host & Moduli LSM (Landlock LSM, SELinux, AppArmor, credenziali non-root)
   └── Strato 2: Container Runtime OCI (Namespaces partizionati, cgroups v2, no-new-privs)
         └── Strato 3: Syscall Filtering (seccomp-bpf con defaultAction fail-closed: ERRNO)
               └── Strato 4: Network Isolation (Network namespace isolato: --network none, no-egress)
                     └── Strato 5: Filesystem & Capability (Rootfs read-only, tmpfs nosuid/noexec, cap-drop ALL)
```

---

## 4. LIVELLO 3 (L3) — REGOLE, FORMULE, CONTRATTI E PROCEDURE DETERMINISTICHE

### 4.1 Tupla Formale di Specifica Software (Tupla S)
Una Specifica Software formale $S$ è una tupla a otto elementi `[EXPLICIT]`:
```text
S = < I, O, Sigma, Init, Pre, Post, Inv, Delta >
```
- **$I$**: Insieme delle variabili di ingresso osservabili (fenomeni condivisi controllati dall'ambiente).
- **$O$**: Insieme delle variabili di uscita controllabili (fenomeni condivisi controllati dalla macchina).
- **$\Sigma$**: Spazio degli stati astratti ammissibili del componente.
- **$Init$**: Predicato di inizializzazione dello stato all'accensione: `Init: Sigma -> { TRUE, FALSE }`.
- **$Pre$**: Famiglia di predicati di precondizione su ingressi e stati: `Pre: (I x Sigma) -> { TRUE, FALSE }`.
- **$Post$**: Famiglia di predicati di postcondizione: `Post: (I x Sigma x O x Sigma) -> { TRUE, FALSE }`.
- **$Inv$**: Insieme degli invarianti di sicurezza universali: `Inv = { inv_1, ..., inv_k } con inv_i: Sigma -> { TRUE, FALSE }`.
- **$\Delta$**: Relazione di transizione di stato: `Delta subset_of (Sigma x I) x (Sigma x O)`.

*Condizione di Buona Formazione (Base e Passo Induttivo):* Gli stati iniziali soddisfano gli invarianti $Inv$, e l'applicazione della relazione $\Delta$ a partire da qualsiasi stato che soddisfi $Inv$, sotto ingressi che soddisfano $Pre$, preserva $Inv$ e garantisce $Post$ lungo tutte le transizioni raggiungibili (in coerenza con § 4.4):
```text
Convenzione: Inv(s) <==> forall inv_i in Inv : inv_i(s).

1. Base dell'induzione:
   forall s in Sigma : Init(s) ==> Inv(s)

2. Passo induttivo (preservazione di Inv e garanzia di Post):
   forall s, s' in Sigma, i in I, o in O :
     (Inv(s) AND Pre(i, s) AND Delta((s, i), (s', o))) ==> (Inv(s') AND Post(i, s, o, s'))
```

### 4.2 Tuple Fondamentali dei Capitoli 1, 2 e 3 `[EXPLICIT]`

#### A. Tupla Problem Definition (Capitolo 1)
Un problema di ingegneria del software orientato all'assurance è formalizzato come:
```text
PD = < W_facts, W_assumptions, Obj, Constraints, Invalidation_Conditions >
```
- $W_{facts} = \{f_1, ..., f_n\}$: proposizioni atomiche indicanti fatti verificati dell'ambiente.
- $W_{assumptions} = \{a_1, ..., a_k\}$: proposizioni atomiche indicanti assunzioni sull'ambiente esterno.
- $Obj: State(World) \to \{TRUE, FALSE\}$: predicato logico che descrive lo stato desiderato delle entità del Mondo.
- $Constraints = \{c_1, ..., c_m\}$: predicati invarianti imposti da leggi fisiche, normative o vincoli non negoziabili.
- $Invalidation\_Conditions = \{inv_1, ..., inv_p\}$: condizioni sentinella sul Mondo al cui verificarsi una o più assunzioni decadono:
  ```text
  forall a_i in W_assumptions: exists inv_j in Invalidation_Conditions tale che (inv_j -> NOT a_i)
  ```
- *Regole di Consistenza:*  
  $Consistent(W_{facts} \land W_{assumptions} \land Constraints) == TRUE$  
  $(W_{facts} \land Constraints \land Obj) \neq FALSE$ (Soddisfacibilità / Compatibilità logica — condizione necessaria ma non sufficiente alla realizzabilità operativa in gioco aperto definita in § 4.5).

#### B. Tupla Profilo di Rischio (Capitolo 2)
```text
RP = < H_set, Severity_Class, Reversibility_Class, Controllability_Class, Blast_Radius, AL >
```
- $H_{set} = \{h_1, ..., h_n\}$: catalogo dei pericoli sistemici identificati.
- $Severity\_Class \in \{CATASTROPHIC, SEVERE, MODERATE, NEGLIGIBLE\}$.
- $Reversibility\_Class \in \{IRREVERSIBLE, PARTIALLY\_REVERSIBLE, FULLY\_REVERSIBLE\}$.
- $Controllability\_Class \in \{UNCONTROLLABLE, DIFFICULT, CONTROLLABLE\}$.
- *Regola di Non-Diluizione del Rischio:*  
  Se esiste $h_i \in H_{set}$ con $Severity(h_i) == CATASTROPHIC \land Reversibility(h_i) == IRREVERSIBLE \implies \mathbf{AL = AL-3}$ tassativo, vietando qualsiasi mediazione statistica basata su presunte basse probabilità di accadimento.

#### C. Tupla Modello di Governance e Validità del Sign-Off (Capitolo 3)
```text
Gov_Model = < Roles, Domain_Matrix, Authority_Boundaries, SignOff_Rules, Audit_Trail >
```
Un atto di approvazione (*Sign-Off*) di un artefatto con hash crittografico $H_{art}$ associato a livello $AL_K$ nel dominio $D$ da parte dell'agente $Agent$ è valido se e solo se `[EXPLICIT]`:
```text
Valid_SignOff(Artifact, Agent, AL_K, D) <==>
  (Domain_Matrix(Role(Agent), D) in { CERTIFIED, QUALIFIED }) AND
  (Authority_Boundaries(Role(Agent)).Max_AL >= AL_K) AND
  (Agent != Author(Artifact)) AND
  (Agent != LLM_Prompt_Engineer(Artifact)) AND
  (Integrity_Verified(H_art) == TRUE) AND
  (Meaningful_Human_Control_Satisfied(Agent, Artifact) == TRUE)
```
*Vincolo congiunto di Dual Sign-off per AL-3 (§ 3.3):* La formula sopra definita verifica la validità della singola firma. Per componenti classificati `AL_K == AL-3`, la validazione completa richiede congiuntamente due atti distinti (`Valid_SignOff(..., Agent_1, AL-3, D) AND Valid_SignOff(..., Agent_2, AL-3, D)`) con `Agent_1 != Agent_2`, ricoperti rispettivamente da **Lead Security Auditor** e **Domain Expert**, entrambi indipendenti dall'autore e dal prompt engineer.

### 4.3 Competenze, Rubber-Stamping e Matrice Epistemica (Capitoli 5 e 8) `[EXPLICIT]`

#### A. Capacità Effettiva di Verifica e Teorema del Vuoto di Assurance (Capitolo 8)
- Complessità di verifica richiesta: $C_{req}(A) = f(Risk\_Level(A), State\_Space\_Cardinality(A), Concurrency\_Degree(A))$.
- Capacità di verifica effettiva:
  ```text
  C_eff(V) = Understanding(V, A) * Methodology(V) * Tooling(V) * (1.0 - Time_Pressure_Factor)
  ```
  Tutti i coefficienti normalizzati in $[0.0, 1.0]$.
- **Teorema del Vuoto di Assurance:** Se $C_{eff}(V) < C_{req}(A)$, lo stato epistemico reale dell'artefatto non può essere `PASS`. Qualsiasi approvazione emessa in tale stato è viziata da un Gap di Verifica e deve essere degradata a **`UNKNOWN`** o **`NO-GO`**.
- **Dinamica del Rubber-Stamping:** Quando $C_{eff} \to 0$, la probabilità di rilevare un bug reale $P(Detect \mid Bug, C_{eff}) \to 0$, e la probabilità di approvare codice difettoso tende asintoticamente a 1:
  ```text
  P(Approval == TRUE | Bug == TRUE) -> 1.0   (per C_eff -> 0)
  ```

*(Nota sulla natura del modello: la formula di `C_eff(V)` e la funzione concettuale `C_req(A)` costituiscono un modello euristico interno di governance del framework e non una metrica psicometrica o ingegneristica universalmente calibrata in letteratura.)*

#### B. Matrice Epistemica delle Conoscenze di Rumsfeld Adattata (Capitolo 5)
```text
                 CONOSCENZA DEL SISTEMA
              Consapevole            Inconsapevole
            +----------------------+----------------------+
Presente    | KNOWN KNOWNS         | UNKNOWN KNOWNS       |
nel Dominio | (Fatti Verificati,   | (Assunzioni Tacite,  |
Reale       |  Requisiti Formali)  | Conoscenza Implicita)|
            +----------------------+----------------------+
Assente o   | KNOWN UNKNOWNS       | UNKNOWN UNKNOWNS     |
Variabile   | (Incognite Mappate,  | (Punti Ciechi        |
nel Dominio |  Spazi Incertezza)   |  Critici Inviolati)  |
            +----------------------+----------------------+
```

### 4.4 Formalizzazione del Sistema di Transizione di Stati e Invariante Induttivo
Un programma è formalizzato come sistema di transizione: `S_sys = (Sigma, S_0, T)`.
L'insieme degli stati raggiungibili è:
```text
Reach(S_sys) = { s in Sigma | esiste una traccia da s_0 in S_0 che termina in s }
```
Un predicato $I$ è un **Invariante Induttivo** se e solo se soddisfa simultaneamente tre condizioni `[EXPLICIT]`:
1. **Base dell'Induzione**: `forall s in S_0 : I(s) == TRUE`
2. **Passo Induttivo (Preservazione)**: `forall s, s' in Sigma : (I(s) AND (s, s') in T) ==> I(s') == TRUE`
3. **Safety Entailment**: `forall s in Sigma : I(s) ==> SafetyProperty(s) == TRUE`

### 4.5 Teoria della Specifica come Teoria del Primo Ordine
La specifica formale è espressa come teoria logica:
```text
T_spec = { R_1, R_2, ..., R_n } union { A_1, A_2, ..., A_m }
```
- **Consistenza Sintattica**: La contraddizione non è derivabile sintatticamente: `T_spec |/- _|_` (oppure `T_spec |/- BOT`).
- **Soddisfacibilità Semantica**: Esiste almeno un modello matematico $M$ che la rende vera: `M |= T_spec` (ovvero `Sat(T_spec) == TRUE`).
- **Realizzabilità a Gioco Aperto (*Open Game Realizability*)**: Per componenti *stateless* esiste una funzione implementabile $f: I \to O$; più in generale, per sistemi *stateful* o reattivi, esiste una strategia causale implementabile sulla storia degli ingressi (es. mapping su prefissi o macchina a stati) tale che per ogni sequenza di input lecita l'esecuzione prodotta soddisfi $T_{spec}$.
- **Falsificabilità Finita (*Safety* e *Bounded Liveness*)**: Per ogni proprietà di *safety* (o di *liveness* temporalmente limitata / *bounded liveness*) $R_k \in T_{spec}$, esiste un oracolo deterministico $O_k$ a complessità computazionale finita su prefissi finiti: `Time_Complexity(O_k) < Infinity`. Le proprietà di *liveness* pure non limitate temporalmente non sono in generale confutabili da una singola esecuzione finita.

### 4.6 Modello di Allocazione dell'Assurance Level (Capitolo 10)
Il livello di rigore probatorio richiesto per una proprietà critica $P_i$ è derivato deterministicamente tramite il vettore di rischio `[EXPLICIT]`:
```text
Risk_Profile(P_i) = (S, E, A, R, D, C, gamma)
```
- **$S$ (Severity)** $\in \{0, 1, 2, 3\}$: Danno potenziale ($0=$ trascurabile, $1=$ minore, $2=$ severo/finanziario/GDPR, $3=$ catastrofico/incolumità fisica).
- **$E$ (Exposure & Blast Radius)** $\in \{0, 1, 2\}$: Esposizione operativa ($0=$ isolato/offline, $1=$ interno standard, $2=$ esposto a Internet/alto volume).
- **$A$ (Autonomous Authority)** $\in \{0, 1, 2\}$: Grado di autonomia ($0=$ human-in-the-loop reale, $1=$ differito/campionamento, $2=$ loop chiuso autonomo).
- **$R$ (Irreversibility)** $\in \{0, 1, 2\}$: Reversibilità del danno ($0=$ rollback atomico a costo zero, $1=$ ripristino costoso/manuale, $2=$ irreversibile/distruzione fisica o patrimoniale).
- **$D$ (Data Sensitivity)** $\in \{0, 1, 2\}$: Natura dei dati ($0=$ pubblici/sintetici, $1=$ aziendali ordinari, $2=$ sanitari/credenziali/segreti).
- **$C$ (Lack of Containment)** $\in \{0, 1\}$: Contenimento architetturale ($0=$ barriera hardware/sandbox attiva, $1=$ assenza di barriere di confino).
- **$\gamma$ (Epistemic Generator Uncertainty)** $\in \{0, 1, 2\}$: Incertezza del generatore ($0=$ codice deterministico formale umano, $1=$ codice assistito da LLM, $2=$ codice interamente sintetizzato da LLM o pipeline agentiche autonome).

#### Formule Matematiche dell'Assurance Level:
1. **Indice di Rischio Sintetico (IR)**:
   ```text
   IR(P_i) = S * (1 + E + A + R + D + C)
   ```
2. **Punteggio Totale di Allocazione (Score_AL)**:
   ```text
   Score_AL(P_i) = IR(P_i) + gamma
   ```
3. Regola di Override e Pavimento Minimo (Safety-First):
   ```text
   Se S == 3:
       Se (R == 2 OR A == 2) ===> Required_AL(P_i) = AL-3
       Altrimenti            ===> Required_AL(P_i) = max(AL-2, Mappatura_Ordinaria(Score_AL))
   Se S == 2:
       Required_AL(P_i) = max(AL-1, Mappatura_Ordinaria(Score_AL))
   Altrimenti (per S < 2):
       Required_AL(P_i) = Mappatura_Ordinaria(Score_AL)
   ```
4. **Mappatura Ordinaria**:
   - `Score_AL <= 2` $\implies$ **AL-0**
   - `3 <= Score_AL <= 8` $\implies$ **AL-1**
   - `9 <= Score_AL <= 17` $\implies$ **AL-2**
   - `Score_AL >= 18` $\implies$ **AL-3**

*(Nota sulla natura del modello: i pesi e le soglie di `IR(P_i)` e `Score_AL(P_i)` costituiscono una griglia euristica interna di classificazione del manuale e non una scala empiricamente validata in senso universale.)*

#### Modello Economico-Epistemico del ROI di Verifica:
- Costo totale di verifica: `C_ver(I_cand) = T_understand + T_audit + T_oracles + (k_opacità * T_debug)`
- Costo di riscrittura pulita da specifica: `C_clean(Spec) = T_write_human + T_oracles + T_review_human`
- **Soglia di Scarto Immediato (Discard Threshold)**:
  ```text
  Se C_ver(I_cand) > C_clean(Spec) ===> SCARTO TOTALE DEL CODICE CANDIDATO (Riscrittura da Zero)
  ```

### 4.7 Principio della Minima Autorità (POLA) e Blast Radius
Per qualsiasi componente o agente $C$, l'autorità reale è formalizzata come:
```text
Authority(C) = Permissions(C) union AccessibleResources(C) union ExecutableActions(C) union ReachableComponents(C) union DataAccessScope(C)
ExcessAuthority(C) = Authority(C) \ Authority_needed(Spec)
```
- **Condizione di Validità POLA**: `ExcessAuthority(C) == {}` (differenza insiemistica nulla).
- **Blast Radius Operativo**: `BlastRadius(Failure(C)) = { asset in Assets | asset è alterabile o accessibile via Authority(C) }`.
- L'introduzione di una sandbox impone: `Authority(Containment(C)) <= Authority_needed(Spec)`.

### 4.8 Indipendenza degli Oracoli e Modello di Fallimento Correlato
Un oracolo decisionale è una funzione: `Omega(x, y) -> { PASS, FAIL, UNKNOWN }`.  
Siano $E_I$ l'evento di errore dell'implementazione ed $E_\Omega$ l'evento di errore dell'oracolo. Per gli assiomi della probabilità (disuguaglianze di Fréchet), la probabilità di fallimento congiunto non può mai superare $\min(P(E_I), P(E_\Omega))$ ed è delimitata da:
```text
max(0, P(E_I) + P(E_Omega) - 1) <= P(Falsa_Assurance) = P(E_I AND E_Omega) <= min(P(E_I), P(E_Omega))
```
- **Indipendenza Epistemica reale**: $P(Falsa\_Assurance) = P(E_I) \cdot P(E_\Omega)$ (riduzione moltiplicativa della probabilità di falsa assurance).
- **Massimo accoppiamento positivo (es. test speculare generato dallo stesso LLM)**: $P(Falsa\_Assurance)$ tende al limite superiore $\min(P(E_I), P(E_\Omega))$, azzerando l'apporto indipendente dell'oracolo.

### 4.9 I Quattro Livelli di Separazione degli Oracoli e Vettore di Disaccoppiamento
- **Livello 1 (Separazione Fisica)**: File, repository o macchine separate. Valore probatorio: NULLO.
- **Livello 2 (Separazione Procedurale)**: Prompt o persone distinte, ma l'oracolo è generato leggendo il codice candidato. Valore probatorio: BASSO.
- **Livello 3 (Separazione Metodologica)**: Oracoli derivati da specifiche dichiarative o modelli di proprietà prima dell'implementazione (PBT, metamorphic testing). Valore: MEDIO-ALTO (Obbligatorio per AL-2).
- **Livello 4 (Indipendenza Epistemica Assoluta)**: Oracoli matematici formali terzi, compilatori indipendenti, fonti esterne autoritative o verifica a stanza cieca (*Clean-Room*). Valore: MASSIMO (Obbligatorio per AL-3).

#### Vettore di Indipendenza Epistemica (10 Dimensioni):
```text
Indep_Vector(I, Omega) = (D, A, S, M, P, O, N, G, C, R)
```
Valutato su: Data Origin ($D$), Assumptions ($A$), Specification ($S$), Model Family ($M$), Pipeline Tools ($P$), Oracle Principle ($O$), Normative Authority ($N$), Generation Method ($G$), Incentives/Bias ($C$), Error Correlation ($R$).

### 4.10 I Sei Stati del Decision Gate e le Quattro Azioni Terminali (Capitolo 23)
Il modello decisionale di gate del manuale si struttura su due livelli distinti ed espliciti `[EXPLICIT]`:

#### Livello A: I Sei Stati Decisionali dei Claim
1. **`PASS`**: Proprietà verificata con evidenza valida, sufficiente e oracolo indipendente;
2. **`PARTIAL`**: Proprietà parzialmente dimostrata; incertezze residue non critiche gestite con confinamento;
3. **`UNKNOWN`**: Assenza di evidenza, oracolo non indipendente o incapacità di verifica. **Bloccante per la transizione**;
4. **`FAIL`**: Evidenza oggettiva di violazione di un invariante o superamento del Discrepancy Budget;
5. **`NOT APPLICABLE`**: Controllo non pertinente rispetto al dominio del componente;
6. **`NO-GO`**: Condizione di arresto categorica e strutturale (violazione di safety primaria, manomissione o anomalia critica aperta).

#### Livello B: Le Quattro Azioni Operative Terminali del Gate
- **`ADMIT`**: Transizione autorizzata; tutti i claim critici sono `PASS` e Discrepancy Budget rispettato.
- **`HOLD`**: Transizione congelata; claim valutati `PARTIAL`, richiede verifica umana delle misure di contenimento (canary, sandbox).
- **`BLOCK`**: Transizione rifiutata; presenza di stati `FAIL` o `UNKNOWN`. Richiede correzione codice o nuova prova.
- **`ESCALATE`**: Transizione interdetta e allerta di governance; presenza di `NO-GO`. Richiede intervento dell'organo direttivo.

#### Regola di Precedenza Non-Compensativa (Precedence Order):
```text
NO-GO  >  FAIL  >  UNKNOWN  >  PARTIAL  >  PASS
```
*Principio di Non-Compensazione e Gestione di `NOT APPLICABLE`:* L'assurance non è una media a punti. Cento verifiche positive su moduli secondari non compensano un singolo `FAIL` o `UNKNOWN` su una proprietà critica. Lo stato `NOT APPLICABLE` è escluso dalla precedenza ordinaria, ma su un claim critico può essere ammesso **solo previa motivazione formale tracciata e verificabile** (in assenza di giustificazione approvata, degrada a `UNKNOWN`):
```text
Se esiste c in Claims_critici_applicabili tale che Stato(c) != PASS ===> GateVerdict != ADMIT
  (con presenza di NO-GO => ESCALATE; con presenza di FAIL o UNKNOWN => BLOCK;
   con solo PARTIAL ammesso da policy/AL => HOLD; altrimenti => ADMIT)
```

#### Predicato Vettoriale di Ammissione al Gate:
```text
V_gate = [ D_inv, D_ind, D_cov, D_disc ]
ADMIT <==> (D_inv == TRUE) AND (D_ind >= MinInd(AL)) AND (D_cov >= MinCov(AL)) AND (D_disc == TRUE)
```

### 4.11 Regola di Blocco SCA a Quattro Condizioni Cumulative (Capitolo 17)
La presenza simultanea delle seguenti quattro condizioni determina categoricamente il verdetto **`NO-GO` / `ESCALATE`** nel Decision Gate `[EXPLICIT]`:
1. Rilevazione di vulnerabilità di sicurezza nota associata a CVE con punteggio di severità intrinseca `CVSS >= 9.0`;
2. Qualificatore probabilistico di `EPSS elevato` (stima predittiva, basata sul modello FIRST EPSS, della probabilità che la vulnerabilità sia sfruttata nel mondo reale nei successivi **30 giorni**; distinta dai cataloghi di sfruttamento attivo già confermato, quali CISA KEV) `[EXPLICIT per il qualificatore qualitativo del manuale; vedi Sez. 6]`;
3. Componente, interfaccia o dipendenza software `direttamente esposta alla rete`;
4. `Assenza di meccanismi di contenimento verificati` (mancanza di sandboxing a 5 assi, filtri seccomp o isolamento di rete attivo).

### 4.12 Modello Parametrico del Circuit Breaker (Capitolo 28)
L'interruttore automatico di circuito governa la resilienza esecutiva mediante tre stati:
1. **Transizione `CLOSED -> OPEN`**:
   ```text
   Transition_CLOSED_TO_OPEN <==> (N >= N_min) AND (F(W) >= Theta_err)
   ```
   Dove $N$ è il volume delle chiamate campionate nella finestra mobile $W$, $N_{min}$ è la soglia di significatività minima per prevenire scatti intempestivi (es. 20 chiamate), $F(W) = \frac{\text{FAILURES} + \text{TIMEOUTS}}{N}$ è il tasso di fallimento empirico, e $\Theta_{err}$ è la soglia di tolleranza (es. 0.50).
2. **Transizione `OPEN -> HALF-OPEN`**:
   ```text
   Transition_OPEN_TO_HALFOPEN <==> (t_attuale - t_open) >= T_reset
   ```
3. **Comportamento in `HALF-OPEN`**:
   Inoltro contingentato di $K$ chiamate sentinella isolate (es. $K=3$).
4. **Transizioni Finali**:
   ```text
   Transition_HALFOPEN_TO_CLOSED <==> forall i in {1..K} : (s_i == SUCCESS)
   Transition_HALFOPEN_TO_OPEN   <==> exists i in {1..K} : (s_i != SUCCESS)
   ```
*Formula di Disponibilità con Fallback:*
```text
A_app = A_prim + (1.0 - A_prim) * C_fall * A_fall
```

### 4.13 Algoritmo di Propagazione dell'Impatto delle Modifiche (Capitolo 31)
Sia $G = (V, E)$ il grafo di dipendenza orientato conforme alla convenzione stabilita nella Sezione 1.3:  
$\text{L'arco } (x, y) \in E \text{ (oppure } x \to y \text{) indica che } y \text{ dipende direttamente da } x \text{ e che } x \text{ precede } y$.

Sia $C \subseteq V$ l'insieme dei nodi direttamente modificati nel commit corrente.

1. **Impatto Diretto ($I_{dir}$)**:
   L'insieme dei nodi modificati unito a tutti i nodi che dipendono direttamente da essi (i chiamanti diretti *downstream* che consumano $C$):
   ```text
   I_dir(C) = C union { u in V | exists c in C tale che (c, u) in E }
   ```
2. **Raggio di Impatto Totale ($Blast\_Radius$)**:
   La chiusura transitiva dei nodi raggiungibili seguendo la direzione delle frecce di dipendenza a partire da $C$ (tutti i consumatori diretti e indiretti downstream):
   ```text
   Blast_Radius(C) = C union { u in V | exists c in C tale che path(c -> u) in G }
   ```
3. **Insieme delle Evidenze Invalidate / da Riesaminare ($Evid\_Reassess$)**:
   Sia $T: V \to \mathcal{P}(Evid)$ la funzione di tracciabilità che associa a ciascun nodo l'insieme delle evidenze che ne garantiscono la conformità:
   ```text
   Evid_Reassess(C) = Union_{v in Blast_Radius(C)} T(v)
   ```
4. **Conseguenza Epistemica al Gate**:  
   Tutte le evidenze in $Evid\_Reassess(C)$ degradano automaticamente da `PASS` a **`UNKNOWN`**; lo stato dell'Assurance Case transita a `SUSPENDED` e il Decision Gate impone il blocco **`NO-GO` / `BLOCK`** fino a riverifica mirata tramite Regression Test Selection (RTS).

### 4.14 Modello Matematico del Burn Rate e dell'Alerting (Capitolo 27)
- **Budget di Errore**: `ErrorBudget = 1.0 - SLO` (per SLO = 0.999, ErrorBudget = 0.001).
- **Tasso di Consumo Istantaneo (Burn Rate)** su finestra mobile $w$:
  ```text
  BurnRate(w) = ErrorRate(w) / ErrorBudget
  ```
- **Allarme Multi-Window Multi-Burn-Rate (P1 Critical Alert)**:
  ```text
  Trigger_P1 <==> (BurnRate(w_breve) >= Soglia_B) AND (BurnRate(w_lungo) >= Soglia_L)
  ```
  (Configurazione didattica: $w_{breve} = 5\text{m}$ con Soglia $14.4$; $w_{lungo} = 1\text{h}$ con Soglia $14.4$).
- **Impatto Cumulativo del Disservizio ($I$)**:
  ```text
  I = sum_{k=1}^M ( TrafficVolume_k * ErrorRate_k * (MTTD_k + MTTR_k) )
  ```

*(Dove `TrafficVolume_k` esprime il **tasso di traffico** — richieste per unità di tempo, ad es. `req/s` — espresso nella medesima unità temporale adottata per `MTTD_k` e `MTTR_k`, es. secondi, affinché `I` misuri dimensionalmente il volume cumulativo di richieste impattate.)*

### 4.15 Modello di Divergenza Contestuale e Decadimento Probatorio (Capitolo 32)
Il contesto operativo è un vettore a 5 dimensioni: $C_t = (Env_t, Dep_t, LLM_t, Threat_t, Reg_t)$.
- **Funzione di Divergenza Contestuale**:
  ```text
  D(C_0, C_t) = w_env * d_env(t) + w_dep * d_dep(t) + w_llm * d_llm(t) + w_thr * d_thr(t) + w_reg * d_reg(t)
  ```
  con $\sum w_x = 1.0$.
- **Probabilità di Inadeguatezza dell'Evidenza**:
  ```text
  P(Inadeguata(E_i) | D) = 1 - exp(-alpha_i * D(C_0, C_t))
  ```
- **Condizione di Triggering dell'Audit Periodico**:  
  `D(C_0, C_t) >= Tau_divergenza OR P(Inadeguata(E_critica) | D) >= Soglia OR (t - t_0) >= T_max(AL)`

*(Nota sulla natura del modello: i pesi `w_*`, le distanze `d_*`, i tassi di decadimento `alpha_i` e le soglie costituiscono un modello concettuale interno di governo del decadimento probatorio, privo di taratura empirica universale predefinita.)*

### 4.16 Verifica delle Mitigazioni nel Risk Register (Capitolo 30)
Per ogni pericolo $R_i$, l'efficacia verificata delle contromisure $M_i = \{c_1, ..., c_m\}$ è vincolata all'evidenza:
```text
E_mitig(M_i) = min( 1.0, sum_{k=1}^m ( w_k * EvidenceWeight(c_k) * Validity(c_k) ) )
```
- `Validity(c_k) = 1` se e solo se il controllo è corroborato da test/evidenza empirica; `0` se puramente descritto.
- **Regola di Ferro del Rischio Residuo**: Ciascun controllo con `Validity(c_k) = 0` apporta contributo nullo alla sommatoria; se **tutti** i controlli appartenenti alla misura $M_i$ hanno `Validity(c_k) = 0` (nessun controllo corroborato da test o evidenza empirica), allora $E_{mitig}(M_i) = 0$ e nessuna riduzione del rischio inerente può essere accreditata.

### 4.17 L'Assurance Closure Package (ACP) e la Radice di Integrità (Capitolo 33)
Il fascicolo di chiusura è composto da 15 elementi canonici:
`01_scope`, `02_spec`, `03_assumptions`, `04_unknowns`, `05_invariants`, `06_trace_matrix`, `07_evidence_bundle`, `08_verification_results`, `09_discrepancies`, `10_risk_register`, `11_gate_signoff`, `12_residual_risk`, `13_change_history`, `14_lessons_learned`, `15_provenance_manifest`.
- **Radice Crittografica di Integrità (Root Assurance Hash)**:
  ```text
  Root_Assurance_Hash = H( H(E_1) || H(E_2) || ... || H(E_15) )
  ```
  Dove `||` denota la concatenazione ordinata di byte e `H` la funzione SHA-256.

### 4.18 Specifiche dei Tool CI/CD del Manuale (Appendice ☰) *(Metadati artefatto: `EXT_COOKBOOK`, `NOT_VERIFIABLE`)*
*(I sorgenti degli script CI/CD, degli schemi JSON e delle policy YAML non sono inclusi nella KB V5; i metadati `EXT_COOKBOOK` / `NOT_VERIFIABLE` ne segnalano la provenienza esterna ai sensi di § 1.2.)*
1. **`validate_evidence.py`** *(Artefatto esterno: `EXT_COOKBOOK`, `NOT_VERIFIABLE`)*:
   - Invocazione CI: `python3 .assurance/bin/validate_evidence.py --policy .assurance/policies/assurance-gate-policy.yaml --dossier .assurance/run_artifacts/evidence_dossier.json --schema-dir .assurance/schemas/ --discrepancies-dir docs/assurance/discrepancies/ --risks-dir docs/assurance/risks/ --oracle-meta tests/contracts/oracle_metadata.json --commit $(git rev-parse HEAD) --json-out .assurance/run_artifacts/gate_decision.json`.
   - Validazione: Verifica lo schema `risk_item.schema.json` (11 campi obbligatori; la regex `^(PGP|COSIGN|KMS|SSH):[A-Za-z0-9._:=+/-]{12,}$` controlla esclusivamente la **sintassi del formato** del campo nello schema e **non** costituisce verifica crittografica di autenticità o integrità della firma, né l'eventuale verifica crittografica nello script è ispezionabile in assenza del sorgente), `residual_risk_tolerable: true`, allineamento dell'hash di commit con le evidenze.
   - Exit Codes riportati: `0` = PASS / ADMIT; `1` = PARTIAL / HOLD / UNKNOWN; `2` = FAIL / NO-GO / BLOCK / ESCALATE. *(Discrepanza segnalata rispetto a § 4.10: nella logica del Decision Gate in § 4.10 lo stato `UNKNOWN` è bloccante e mappa a `BLOCK`; l'associazione di `UNKNOWN` al codice `1` insieme a `HOLD` richiede riallineamento nella policy/script CI affinché `UNKNOWN` resti bloccante con esito distinto da `HOLD`.)*
2. **`freeze_guard.py`** *(Artefatto esterno: `EXT_COOKBOOK`, `NOT_VERIFIABLE`)*:
   - Invocazione: pre-commit e job CI `python3 .assurance/bin/freeze_guard.py --ci-base origin/main --discrepancies-dir docs/assurance/discrepancies/`.
   - Funzione: Rileva modifiche non autorizzate agli oracoli congelati (`tests/invariants/`, `tests/contracts/`, `tests/assurance/`, `tests/conftest.py`). Blocca il merge a meno che non sia allegata una scheda di discrepanza approvata dal Capitolo 22.
   - Exit Codes: `0` = PASS; `1` = UNKNOWN/Errore configurazione; `2` = NO-GO / BLOCK.
3. **`check_dependencies.py`** *(Artefatto esterno: `EXT_COOKBOOK`, `NOT_VERIFIABLE`)*:
   - Funzione: Scanner deterministico della filiera contro allucinazioni di pacchetti e slopsquatting. Verifica l'età minima di registrazione su PyPI (PEP 691/700) e npm (minimo 30 giorni) e la presenza di checksum immutabili.
   - Exit Codes: `0` = PASS; `1` = UNKNOWN (rete/indisponibilità registri); `2` = NO-GO (pacchetto allucinato o in quarantena).

### 4.19 Protocollo di Controllo per Coding Agent (CLI/IDE) `[EXPLICIT]`
Quando l'LLM opera come agente dotato di facoltà di shell o modifica workspace (Aider, Cursor, Claude Code, Windsurf), si applicano quattro linee di controllo architetturali:
1. **Allowlist Rigida dei Comandi Shell**:
   - *Safe Tier (Sola Lettura — subordinato al threat model)*: `git diff`, `git status`, `grep`, `cat`, linter statici (`mypy`, `ruff`) sono ammissibili come sola lettura **solo** in repository fidati o neutralizzando eventuali esecuzioni innescate da file di configurazione/plugin (es. in Git `-c diff.external= -c core.fsmonitor=false -c core.pager=cat`; per `mypy` su codice non fidato disabilitare i plugin esterni) e applicando filtri sui path per impedire a `cat`/`grep` l'esposizione di file contenenti credenziali (es. `.env`).
   - *Approval Required (Conferma Umana)*: comandi di scrittura filesystem esterno, modifiche storiche Git (`git reset`), installazione pacchetti (`pip`, `npm`).
   - *Blacklist Categorica*: privilegi amministrativi (`sudo`), esecuzione container privilegiati, accesso a chiavi private (`.env`, `~/.ssh`).
2. **Budget di Modifica Atomico (Anti-Diff Drowning)**: Massimo 150–200 righe di modifica per singola iterazione; checkpoint Git intermedio ad ogni compilazione valida; divieto di modificare firme pubbliche senza approvazione.
3. **Disinnesco del Test-Tampering (Loop di Auto-Inganno)**:
   - I file di test congelati (`tests/invariants/`, `tests/contracts/`) devono essere esposti all'agente tramite un effettivo **mount in sola lettura** (es. bind-mount `:ro` in container/sandbox) o separazione di UID/privilegi di sistema operativo: un semplice `chmod -R a-w tests/` sotto lo stesso UID dell'agente non garantisce l'immutabilità (l'utente proprietario o una scrittura nella directory padre può ripristinare i permessi o sostituire i file).
   - Lo script `freeze_guard.py` blocca il commit se l'hash dell'oracolo di test risulta mutato dall'agente.
   - **Regola 3-Strike**: Se l'agente non risolve un test fallito entro 3 iterazioni consecutive, scatta il blocco con scarto immediato del codice (*Scrap & Drop*).
4. **Isolamento Gerarchico dei Sotto-Agenti**: Profondità massima di nidificazione $Max\_Recursion\_Depth = 1$; ereditarietà ristretta dell'autorità: $Authority(Sub\_Agent) \subseteq Authority(Parent\_Agent)$; divieto di canali IPC non mediati.

### 4.20 Protocollo a Doppia Sessione Cieca e Mutation Testing (Capitolo 16) `[EXPLICIT]`

#### Protocollo di Generazione Disaccoppiata (Clean-Room LLM A vs LLM B):
- **Fase 0 (Interface Stub Congelato)**: Si definisce l'interfaccia pubblica con tipi chiusi e corpi funzione vuoti (`...` o `pass`).
- **Fase 1 (Implementazione Candidata `LLM A`)**: `LLM A` riceve l'Interface Stub e i requisiti; genera esclusivamente la logica interna. Non ha accesso ai test.
- **Fase 2 (Test Suite Cieca `LLM B`)**: In una sessione isolata, `LLM B` (appartenente a famiglia disaccoppiata da `LLM A`, verificata sulla Matrice 11 × 11) riceve esclusivamente la Specifica Formale e l'Interface Stub vuoto. **È tassativamente vietato fornire ad `LLM B` il codice prodotto da `LLM A`**. Gli oracoli vengono validati da un umano e congelati.

  *Codice dell'Oracolo Indipendente (`test_shipping_independent.py`)*:
  ```python
  # test_shipping_independent.py
  from decimal import Decimal
  import pytest
  from shipping import calculate_shipping

  def test_nominal_base_fee():
      """Peso esattamente sulla soglia di base."""
      assert calculate_shipping(Decimal("5.0"), Decimal("100.0")) == Decimal("10.00")

  def test_fractional_excess_weight():
      """
      Specifica: '2.00 EUR per ogni kg o frazione di kg oltre i 5.0 kg'.
      Per 5.1 kg, la frazione comporta l'addebito di 1 unità intera aggiuntiva (12.00 EUR).
      """
      # Oracolo derivato dalla logica di business, non dal codice
      expected = Decimal("12.00")
      actual = calculate_shipping(Decimal("5.1"), Decimal("100.0"))
      assert actual == expected, f"Atteso {expected}, ottenuto {actual}. Frazione non conteggiata."

  def test_negative_invalid_inputs():
      """Negative Testing: accertamento del rigetto degli input illeciti."""
      with pytest.raises(ValueError):
          calculate_shipping(Decimal("0.0"), Decimal("100.0"))
      with pytest.raises(ValueError):
          calculate_shipping(Decimal("-2.5"), Decimal("100.0"))
  ```
  
- **Fase 3 (Triage delle Discrepanze)**: I test di `LLM B` vengono eseguiti contro il codice di `LLM A`. I fallimenti vengono analizzati conformemente al Capitolo 22.
- **Fase 4 (Verifica del Potere Discriminante tramite Mutation Testing)**:
  Si esegue `mutmut`. I mutanti sopravvissuti vengono classificati in:
  1. *Mutanti Equivalenti*: Modifiche sintattiche prive di impatto semantico (esclusi dal conteggio).
  2. *Ghost Code*: Righe mutabili aggiunte da `LLM A` non richieste dalla specifica (Azione: rimozione del codice).
  3. *Lacuna di Test*: Caso limite di specifica non coperto (Azione: aggiunta del test derivato unicamente dalla specifica con Template 3-ter).

#### Harness Property-Based Testing (PBT) con Invarianti di Dominio (Capitolo 18) `[EXPLICIT]`
*Codice di Test Property-Based (`test_accounting_pbt.py`)*:
```python
# test_accounting_pbt.py
from decimal import Decimal
from hypothesis import given, strategies as st
from accounting import split_amount

# Generatori tipizzati
amount_strategy = st.decimals(
    min_value=Decimal("0.00"), 
    max_value=Decimal("100000.00"), 
    places=2
)
parts_strategy = st.integers(min_value=1, max_value=100)

# INVARIANTE 0: Cardinalità delle Quote
# Il numero di quote prodotte deve eguagliare esattamente il divisore richiesto (parts).
@given(total=amount_strategy, parts=parts_strategy)
def test_invariant_parts_cardinality(total, parts):
    shares = split_amount(total, parts)
    assert len(shares) == parts, f"Violata cardinalità: len={len(shares)} != parts={parts}"

# INVARIANTE 1: Conservazione del Valore
# La somma di tutte le quote deve eguagliare esattamente il totale originale.
@given(total=amount_strategy, parts=parts_strategy)
def test_invariant_sum_conservation(total, parts):
    shares = split_amount(total, parts)
    assert len(shares) == parts
    assert sum(shares) == total, f"Violata conservazione: sum={sum(shares)} != total={total}"

# INVARIANTE 2: Non-Negatività delle Quote
# Se il capitale di partenza è non-negativo, nessuna quota risultante può essere negativa.
@given(total=amount_strategy, parts=parts_strategy)
def test_invariant_non_negative_shares(total, parts):
    shares = split_amount(total, parts)
    for s in shares:
        assert s >= Decimal("0.00"), f"Rilevata quota negativa: {s} in split({total}, {parts})"

# INVARIANTE 3: Equità della Discrepanza Massima
# La differenza tra la quota massima e quella minima non deve superare 1 centesimo (0.01).
@given(total=amount_strategy, parts=parts_strategy)
def test_invariant_fairness_discrepancy(total, parts):
    shares = split_amount(total, parts)
    assert (max(shares) - min(shares)) <= Decimal("0.01"), (
        f"Discrepanza eccessiva: max={max(shares)}, min={min(shares)} in split({total}, {parts})"
    )
```

#### Harness di Fuzzing Avversariale Guidato da Copertura (Capitolo 18) `[EXPLICIT]`
*Harness Atheris per la verifica dei contratti d'eccezione (`fuzz_frame.py`)*:
```python
# fuzz_frame.py
import sys
import atheris

with atheris.instrument_imports():
    from network_parser import parse_frame

def test_one_input(data: bytes):
    """
    ORACOLO: Crash Oracle / Exception Contract Oracle.
    Contratto: Qualsiasi sequenza di byte DEVE essere gestita sollevando
    esclusivamente ValueError in caso di malformazione.
    Non deve MAI sollevare eccezioni non documentate (es. UnicodeDecodeError).
    """
    try:
        parse_frame(data)
    except UnicodeError as e:
        # UnicodeDecodeError (e derivate) eredita da ValueError: va intercettata prima
        # per non essere silenziata dal ramo successivo.
        raise RuntimeError(f"Violazione del contratto d'interfaccia: {type(e).__name__}: {e}")
    except ValueError:
        # Errore controllato previsto dal contratto
        pass
    except Exception as e:
        # Qualsiasi eccezione non contrattualizzata viola l'assurance
        raise RuntimeError(f"Violazione del contratto d'interfaccia: {type(e).__name__}: {e}")

def main():
    atheris.Setup(sys.argv, test_one_input)
    atheris.Fuzz()

if __name__ == "__main__":
    main()
```

### 4.21 Analisi Statica, Taint Flow ed Entropia dei Segreti (Capitolo 17) `[EXPLICIT]`

#### A. Taint Analysis Formale
Sia $G = (V, E)$ il grafo di programma. Siano $Sources \subset V$, $Sinks \subset V$, $Sanitizers(C) \subset V$.  
Un cammino non sicuro per la classe di debolezza $C$ è definito da:
```text
UnsafePath_C(s, t) <==> exists Path(s, t) = (v_0, ..., v_k) con v_0 in Sources, v_k in Sinks
                        tale che forall i in {0..k}: v_i NOT IN Sanitizers(C)
```

#### B. Formula dell'Entropia di Shannon per Secret Scanning
Dato un testo $S$ di lunghezza $N$ con caratteri unici $\{c_1, ..., c_k\}$ aventi frequenza relativa $p(c_i) = \frac{count(c_i)}{N}$:
```text
H(S) = - sum_{i=1}^k ( p(c_i) * log2(p(c_i)) )
```
Stringhe casuali ad alta entropia (es. hash esadecimali $> 3.5$ bit/carattere, token Base64 $> 4.5$ bit/carattere) innescano allarmi per credenziali cablate (`CWE-798`).
*Limiti operativi:* L'entropia di Shannon da sola non garantisce il rilevamento di segreti brevi, a bassa entropia o con prefissi strutturati e produce falsi positivi su hash leciti, UUID o dati codificati; deve pertanto essere combinata con regole basate su pattern (regex specifiche di provider/formato) e analisi del contesto.

### 4.22 Matrice di Diversità tra Modelli per l'Audit (11 × 11) (Appendice ✦) `[EXPLICIT]`

Legenda di trasparenza metodologica:  
`[*]` = Modello Open-Weights con pesi verificabili e dettagli di training documentati.  
`[o]` = Modello commerciale a pesi chiusi con documentazione tecnica parziale.  
`[?]` = Sistema applicativo/scatola nera con orchestrazione o routing proprietario opaco.

| MODELLO | GPT-5 / 4o | MS Copilot | o3/o1 (Reason) | Claude 4/3.7 | Gemini 2.5/3 | DS-V3 (MoE) | DS-R1 (Reason) | Qwen-Coder | Llama 4 (MoE) | Nemotron | Kimi |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **GPT-5 / 4o** | NESSUNA | MINIMA `[?]` | BASSA `[o]` | MEDIA `[o]` | MEDIA-ALTA `[o]` | ALTA `[o]` | MOLTO-ALTA `[o]` | ALTA `[o]` | ALTA `[o]` | MEDIA `[o]` | ALTA `[o]` |
| **MS Copilot** | MINIMA `[?]` | NESSUNA | BASSA `[?]` | MEDIA `[?]` | MEDIA-ALTA `[?]` | ALTA `[?]` | MOLTO-ALTA `[?]` | ALTA `[?]` | ALTA `[?]` | MEDIA `[?]` | ALTA `[?]` |
| **o3/o1 (Reason)** | BASSA `[o]` | BASSA `[?]` | NESSUNA | MEDIA-ALTA `[o]` | MEDIA-ALTA `[o]` | MOLTO-ALTA `[o]` | ALTA `[o]` | ALTA `[o]` | MOLTO-ALTA `[o]` | MEDIA-ALTA `[o]` | ALTA `[o]` |
| **Claude 4/3.7** | MEDIA `[o]` | MEDIA `[?]` | MEDIA-ALTA `[o]` | NESSUNA | MEDIA-ALTA `[o]` | ALTA `[o]` | MOLTO-ALTA `[o]` | ALTA `[o]` | ALTA `[o]` | MEDIA `[o]` | ALTA `[o]` |
| **Gemini 2.5/3** | MEDIA-ALTA `[o]` | MEDIA-ALTA `[?]` | MEDIA-ALTA `[o]` | MEDIA-ALTA `[o]` | NESSUNA | ALTA `[o]` | MOLTO-ALTA `[o]` | ALTA `[o]` | ALTA `[o]` | MEDIA-ALTA `[o]` | ALTA `[o]` |
| **DeepSeek-V3** | ALTA `[o]` | ALTA `[?]` | MOLTO-ALTA `[o]` | ALTA `[o]` | ALTA `[o]` | NESSUNA | BASSA `[*]` | MEDIA-ALTA `[*]` | ALTA `[*]` | ALTA `[*]` | MEDIA-ALTA `[*]` |
| **DeepSeek-R1** | MOLTO-ALTA `[o]` | MOLTO-ALTA `[?]` | ALTA `[o]` | MOLTO-ALTA `[o]` | MOLTO-ALTA `[o]` | BASSA `[*]` | NESSUNA | MOLTO-ALTA `[*]` | MOLTO-ALTA `[*]` | MOLTO-ALTA `[*]` | MEDIA-ALTA `[*]` |
| **Qwen-Coder** | ALTA `[o]` | ALTA `[?]` | ALTA `[o]` | ALTA `[o]` | ALTA `[o]` | MEDIA-ALTA `[*]` | MOLTO-ALTA `[*]` | NESSUNA | ALTA `[*]` | MEDIA-ALTA `[*]` | MEDIA-ALTA `[*]` |
| **Llama 4 (MoE)** | ALTA `[o]` | ALTA `[?]` | MOLTO-ALTA `[o]` | ALTA `[o]` | ALTA `[o]` | ALTA `[*]` | MOLTO-ALTA `[*]` | ALTA `[*]` | NESSUNA | MEDIA `[*]` | ALTA `[*]` |
| **Nemotron** | MEDIA `[o]` | MEDIA `[?]` | MEDIA-ALTA `[o]` | MEDIA `[o]` | MEDIA-ALTA `[o]` | ALTA `[*]` | MOLTO-ALTA `[*]` | MEDIA-ALTA `[*]` | MEDIA `[*]` | NESSUNA | ALTA `[*]` |
| **Kimi** | ALTA `[o]` | ALTA `[?]` | ALTA `[o]` | ALTA `[o]` | ALTA `[o]` | MEDIA-ALTA `[*]` | MEDIA-ALTA `[*]` | MEDIA-ALTA `[*]` | ALTA `[*]` | ALTA `[*]` | NESSUNA |

### 4.23 Struttura del Discrepancy Record (Capitolo 22) `[EXPLICIT]`
Il file `docs/assurance/discrepancies/DISC-*.json` deve validare tassativamente contro `discrepancy.schema.json`:
```json
{
  "record_id": "DISC-2026-09-PENALTY-001",
  "detection_step": "STEP_18_PROPERTY_FUZZING",
  "timestamp_utc": "2026-09-21T14:20:00Z",
  "affected_component": "contracts.calculate_penalty",
  "classification": {
    "origin": "CODE_IMPLEMENTATION",
    "severity": "CRITICAL",
    "violates_critical_invariant": true,
    "invariant_ref": "INV-FIN-04_MONOTONICITY"
  },
  "discrepancy_details": {
    "failing_input": { "principal": "1000.00", "days1": 30, "days2": 31 },
    "observed_behavior": "penalty(30)=15.00, penalty(31)=1.00",
    "justified_reference": "Monotonic Non-Decreasing Penalty Function (Spec SPEC-FIN-02)"
  },
  "causal_analysis": {
    "hypotheses_evaluated": [
      { "id": "H1", "description": "Errore arrotondamento Decimal", "status": "REFUTED" },
      { "id": "H2", "description": "Mancata somma quota base a scaglione successivo", "status": "VERIFIED" }
    ],
    "causal_complexity": "CONCATENATED (Prompt omission + Model semantic error)"
  },
  "disposition": {
    "category": "CORRECT_IMPLEMENTATION",
    "approved_by": "Assurance_Lead_Human",
    "remediation_action": "Riscritto il ramo else per sommare base_penalty + excess_penalty",
    "regression_test_id": "test_regression_penalty_discrepancy_001"
  },
  "closure_status": "CLOSED_JUSTIFIED"
}
```

### 4.24 Predicato di Approvazione Formale e Ispezione Inversa (Capitolo 24) `[EXPLICIT]`
L'atto decisionale $Approval(H, A, D, \Omega) \to \{ APPROVED, REJECTED, ESCALATED \}$ è valido se e solo se risultano simultaneamente verificate le **6 Condizioni Cumulative**:
1. *Gate Prerequisite*: $GateVerdict(D) \in \{ ADMIT, HOLD_{confinato} \}$ *(ove $HOLD_{confinato}$ è ammesso solo entro i limiti di AL-1/AL-2 di § 6.3)*
2. *Domain Competence*: $Competence(H, CriticalProperties(A)) \ge ReqCompetence(\Omega)$
3. *Role Segregation*: $Identity(H) \notin \{ Author(A), PromptAuthor(A) \}$ *(coerente con § 4.2C)*
4. *Cognitive Bandwidth*: $InspectionTime(H, A) \ge MinTime(Complexity(A))$
5. *Epistemic Transparency*: $UnknownCriticalProperties(H, A) == \emptyset$
6. *Discrepancy Clearance*: $\forall d \in OpenDiscrepancies(D) : FormallyDisposed(d, H) == TRUE$

*Requisito di Dual Sign-off per AL-3 (§ 3.3):* Per componenti classificati `AL-3`, la validità dell'atto di approvazione esige che le condizioni 2–6 siano soddisfatte congiuntamente da **due firmatari distinti** nei ruoli di **Lead Security Auditor** e **Domain Expert**.

#### Protocollo di Ispezione Inversa (Hunter Mode):
1. **Fase 1 (Invarianti)**: Ispezione dei soli predicati logici che non devono essere violati.
2. **Fase 2 (Oracoli)**: Verifica che i test abbiano tentato di rompere l'invariante (nessun test cavo).
3. **Fase 3 (Caccia alle Omissioni)**: Ricerca attiva nel codice di ciò che l'LLM ha omesso: timeout mancanti, puntatori nulli, assunzioni di concorrenza asincrona, blocchi try-except ciechi.
4. **Fase 4 (Disposizioni)**: Verifica della tenuta operativa delle discrepanze residue.

### 4.25 Modello di Rilascio Canary $BR(t)$ e $CanaryAdvance$ (Capitolo 25) `[EXPLICIT]`
- **Raggio d'Impatto Operativo al tempo $t$**:
  ```text
  BR(t) = W_pop * (Pop_canary(t) / Pop_tot) + W_crit * CritScope + W_rev * IrreversibilityScore
  ```
  Vincolo: $\forall t : BR(t) \le MaxAllowedBlastRadius(AL)$.
- **Predicato di Avanzamento del Canary**:
  ```text
  CanaryAdvance(v_can, v_base, W_obs, Delta_tol) <==>
    (TimeInStage >= W_obs) AND
    (SampleCount(v_can) >= MinRequiredSamples(AL)) AND
    (ErrorRate(v_can) - ErrorRate(v_base) <= Delta_tol) AND
    (Latency_p99(v_can) <= MaxLatencyThreshold) AND
    (ObservedInvariantViolations(v_can) == 0)
  ```
  Se $ObservedInvariantViolations > 0 \implies$ Abort immediato e rollback deterministico.

*(Nota sulla natura del modello: i pesi `W_*`, i punteggi `CritScope`/`IrreversibilityScore` e la combinazione lineare `BR(t)` rappresentano un modello euristico interno di valutazione del rischio di rollout e non una metrica standardizzata universalmente.)*

### 4.26 Modello di Osservabilità dello Stato Logico $IsObservable$ (Capitolo 26) `[FORMALIZED]`
Un'invariante $I$ è osservabile sul vettore telemetrico $Y = [Metriche, Tracce, Eventi]$ nell'intervallo $[t_0, t_1]$ se e solo se:
```text
IsObservable(I, Y, [t_0, t_1]) <==>
  forall s_1, s_2 in Sigma tale che (s_1 != s_2) AND (Satisfies(s_1, I) != Satisfies(s_2, I)):
  exists y in Y emesso in [t_0, t_1] tale che y(s_1) != y(s_2)
```

### 4.27 Runbook a Sette Dimensioni e Isteresi degli Allarmi (Capitolo 27) `[EXPLICIT]`

#### Architettura del ciclo di vita dell'allarme

Il ciclo di vita dell'allarme è articolato in cinque fasi distinte, che impediscono il collegamento diretto tra la rilevazione di una condizione anomala e l'esecuzione di un'azione di modifica del sistema:

1. **Rilevazione (Detection)**: il motore di monitoraggio campiona la telemetria ed esegue il predicato logico. L'output è uno stato grezzo (`FIRING` o `OK`).
2. **Classificazione (Classification)**: il segnale viene qualificato rispetto al servizio interessato, al raggio d'impatto e alla natura dell'evento (degradazione percepibile dall'utente, *Symptom-based*, oppure fenomeno interno non impattante, *Cause-based*). Viene assegnata la classe di severità (P1/Critico, P2/Alto, P3/Medio, P4/Basso).
3. **Notifica ed Escalation (Notification & Escalation)**: il segnale viene instradato verso il destinatario appropriato tramite il canale previsto dalla severità. Se il primo destinatario non prende in carico la notifica entro il tempo `T_ack`, il sistema instrada automaticamente la notifica verso un ruolo superiore.
4. **Associazione al Runbook (Runbook Mapping)**: la notifica include un puntatore univoco e immutabile alla procedura operativa certificata per lo specifico sintomo.
5. **Risposta verificata (Response)**: l'operatore designato esegue le procedure documentate, verifica empiricamente la mutazione dello stato del sistema e determina se procedere alla chiusura o attivare meccanismi di contenimento secondari.

#### Anatomia formale della regola di allarme

Una regola di allarme verificabile deve specificare sette parametri obbligatori:

1. **Espressione o Query Logica**: predicato matematico o logico calcolato sulle serie temporali, ad esempio mediante aggregazioni su tassi di eventi o percentili.
2. **Finestra Temporale di Campionamento (Window)**: intervallo temporale sul quale viene aggregata la metrica (ad esempio 5 minuti o 1 ora).
3. **Periodo di Persistenza (Hold Duration / For)**: durata minima durante la quale la violazione della soglia deve permanere ininterrottamente prima della transizione dello stato da `PENDING` a `FIRING`. Introduce isteresi temporale ed evita il flapping causato da picchi isolati.
4. **Livello di Severità Formale**: determinazione dell'urgenza e dell'impatto sul business, vincolata alle politiche di reperibilità.
5. **Metadati e Contesto Diagnostico**: informazioni contestuali allegate alla notifica, quali cluster, namespace, versione del deployment e URL della dashboard telemetrica.
6. **Puntatore al Runbook Verificato**: collegamento esplicito alla procedura operativa formalmente revisionata e testata.
7. **Criterio di De-attivazione (Clear Condition)**: regola che stabilisce quando la condizione anomala si considera estinta; può includere una soglia di rientro distinta da quella di attivazione per evitare oscillazioni.

#### Isteresi degli allarmi e prevenzione del flapping

L'isteresi è la proprietà per cui lo stato di un sistema dipende non soltanto dalle condizioni presenti, ma anche dalla storia delle sollecitazioni precedenti. Nelle regole di allarme software opera su due livelli:

1. **Isteresi temporale (Hold Duration)**: la metrica deve rimanere oltre la soglia critica per un intervallo continuativo (ad esempio 2 o 5 minuti) prima che l'allarme venga emesso. In questo modo vengono scartati i picchi isolati e transitori.
2. **Isteresi di valore (Clear Threshold)**: la soglia di disattivazione è distinta da quella di attivazione. Ad esempio, l'allarme può attivarsi quando il tasso di errore supera il 2.0% e risultare risolto soltanto quando il tasso scende stabilmente sotto lo 0.5%. La separazione delle soglie evita notifiche alternate di apertura e chiusura (*flapping*).

La sola isteresi temporale non sostituisce necessariamente quella di valore: le due modalità affrontano rispettivamente le oscillazioni transitorie nel tempo e quelle attorno alla soglia.

#### Il Runbook a Sette Dimensioni

Ogni procedura operativa associata a un allarme deve formalizzare tassativamente:
1. **Trigger**: allarme associato e condizione logica esatta.
2. **Precondizioni**: cluster, namespace e stato richiesto all'ambiente.
3. **Autorizzazioni Minime**: ruolo IAM in sola lettura per il triage; permessi circoscritti per la mitigazione.
4. **Triage Rapido (Read-Only)**: comandi non distruttivi per accertare il quadro sintomatico.
5. **Mitigazione ed Effetti Attesi**: manovre di isolamento (fail-fast, riavvio rotativo, feature flag).
6. **Condizioni di Stop ed Escalation**: soglie temporali oltre cui la manovra va arrestata e contatti di escalation.
7. **Criteri di Chiusura**: metriche e sonde di salute che attestano il ripristino stabile degli invarianti.

### 4.28 Il Contratto di Compensazione nei Sistemi Agentici (Capitolo 28) `[EXPLICIT]`
I tool invocabili da agenti LLM sono partizionati in tre classi nel Tool Registry:
1. **`REVERSIBLE`**: annullabile con ripristino di stato locale (rollback consentito).
2. **`COMPENSABLE`**: non annullabile direttamente, ma compensabile in modo deterministico mediante azione opposta controllata dal sistema e registrata nel Tool Registry (es. prenotazione o blocco fondi su ledger interno ante-invio, allocazione provvisoria di inventario). Richiede esplicita verifica di **idempotenza**. *(Nota su pagamenti PSD2/SEPA: uno storno contabile interno non annulla un trasferimento già trasmesso verso l'esterno, e il SEPA Recall interbancario costituisce una procedura di recupero condizionata e non garantita.)*
3. **`IRREVERSIBLE`**: azione con effetti esterni o permanenti non compensabili deterministicamente dal sistema (es. invio email esterna, cancellazione definitiva backup, ordine di bonifico esterno dopo il momento di ricezione da parte del PSP ai sensi dell'art. 80 Dir. UE 2015/2366 PSD2 e art. 17 D.Lgs. 11/2010 — distinto dalle fasi interne ante-invio, dall'esecuzione/regolamento e dall'eventuale richiesta di recupero non garantita). **Richiede tassativamente autorizzazione umana preventiva bloccante (Human-in-the-Loop)**.

### 4.29 Documento di Blameless Post-Mortem a Cinque Punti (Capitolo 29) `[EXPLICIT]`
Ogni incidente operativo impone la redazione del verbale strutturato:
1. **Metadati e Classificazione**: ID Evento, tipologia, severità, responsabile, stato dell'Assurance Case.
2. **Impatto Quantificato**: Finestra temporale UTC, Blast Radius ($BR$), Invarianti violate ($V_{prop}$), Tempo di rilevamento ($TTD$).
3. **Cronologia Operativa Oggettiva (Timeline)**: Sequenza oraria UTC dei fatti accertati (deploy, trigger, allarme, mitigazione).
4. **Fattori Contribuenti Sistemici (Contributing Factors)**: Scomposizione nei tre livelli (Fattore Tecnico-Implementativo, Fattore di Verifica Pre-Deployment, Fattore di Governance/Decisionale).
5. **Azioni di Rimediazione e Tracciabilità**: Tabella `Azione -> Oracolo di Test -> Voce Knowledge Base -> Regola CI/CD`.

### 4.30 Catalogo Completo dei Sette Pattern Difensivi di Prompting (Appendice ⌨) `[EXPLICIT]`

#### P1: Contract-First & Type-Aware Prompting
- *Rischio:* L'LLM usa tipi aperti (`float`, `dict`) che generano imprecisioni nei centesimi o accessi a chiavi inesistenti.
- *Prompt Difensivo:* Impone la definizione di Enum chiusi, dataclass immutabili (`frozen=True`), interi in centesimi per valori monetari e divieto assoluto di tipi `float` e `Any`.

#### P2: Grounded & Closed-Context Prompting
- *Rischio:* L'LLM allucina pacchetti non installati (*slopsquatting*) o inventa tassi di cambio.
- *Prompt Difensivo:* Inietta l'unica tabella dati ammessa come Ground Truth e proibisce tassativamente qualsiasi importazione esterna o estrapolazione non documentata.

#### P3: Interrogazione Cieca e Neutrale (De-Biased Blind Querying)
- *Rischio:* L'utente palesa la propria preferenza nel prompt; l'LLM si adatta per compiacenza (*sycophancy*).
- *Prompt Difensivo:* Formula la richiesta in modo asettico, richiedendo pro e contro comparativi per tutte le opzioni senza fornire alcun indizio sull'ipotesi dell'operatore.

#### P4: Explicit Epistemic Abstention
- *Rischio:* L'LLM riceve una specifica incompleta e inventa comportamenti di default arbitrari non autorizzati.
- *Prompt Difensivo:* Impone al modello di emettere formalmente `UNKNOWN_UNDER_SPECIFIED` ed elencare le domande bloccanti senza generare una sola riga di codice finché non riceve chiarimenti.

#### P5: Provenance-Based Epistemic Tagging
- *Rischio:* Le congetture dell'LLM vengono scambiate per fatti accertati (*Epistemic Laundering*).
- *Prompt Difensivo:* Obbliga il modello ad anteporre a ogni frase e commento un tag rigoroso: `[FACT]`, `[DERIVED]`, `[ASSUMPTION]`, `[HYPOTHESIS]` o `[UNKNOWN]`.

#### P6: Negative Constraints & Explicit Failure Handling
- *Rischio:* L'LLM inserisce blocchi `except Exception: pass` o restituisce `0` nascondendo la corruzione dello stato.
- *Prompt Difensivo:* Vieta categoricamente blocchi except vuoti e fallback velenosi, imponendo eccezioni di dominio dedicate (`InvariantViolationError`) e politica fail-fast.

#### P7: Candidate Adversarial Falsification
- *Rischio:* L'LLM genera test unitari che ricalcano i casi favorevoli e le allucinazioni del proprio codice.
- *Prompt Difensivo:* Ordina al modello di agire come Security Tester avversariale, vietando test sull'happy path e generando esclusivamente controesempi candidati orientati ad abbattere gli invarianti.

### 4.31 Prontuario Integrale dei Template Operativi di Prompting (Appendice ⌨) `[EXPLICIT]`

#### Template 1 (Cap. 4/6): Estrazione Contratti ed Invarianti
```text
RUOLO: Ingegnere dei Requisiti Formali ed Esperto di Metodi Formali.
OBIETTIVO: Analizza il testo informale ed estrai la specifica logica e gli invarianti critici del sistema.
TESTO DEL REQUISITO: [Incollare descrizione informale o User Story]
REGOLE TASSATIVE:
1. NON scrivere codice imperativo (nessun linguaggio di programmazione).
2. Estrai: Proprietà di Sicurezza (Safety Invariants universali) e Contratti di Modulo (Pre/Post alla Hoare).
3. GESTIONE TERMINI VAGHI: Se il testo contiene termini non quantificati ("rapido", "sicuro", "robusto"):
   - È SEVERAMENTE VIETATO colmarli con assunzioni arbitrarie.
   - Inseriscili nella sezione [AMBIGUITÀ DA CHIARIRE], indicando la soglia o metrica mancante.
4. Per ogni invariante, indica la negazione formale (il controesempio che ne dimostrerebbe la violazione).
```

#### Template 2 (Cap. 13/15): Funzione Pura con Invariant Embedding
```text
RUOLO: Sviluppatore Software specializzato in Programmazione Difensiva e Type-Driven Design.
SPECIFICA CONTRATTUALE APPROVATA:
Firma: [Firma della funzione con tipi statici chiusi]
Precondizioni: [Elenco precondizioni alla Hoare]
Postcondizioni: [Elenco postcondizioni alla Hoare]
Invariante: [Predicato logico che non deve essere violato]
VINCOLI TECNICI:
1. PUREZZA FUNZIONALE: Nessun effetto collaterale (no I/O, no rete, no file, no clock, no variabili globali).
2. TIPI CHIUSI: Divieto assoluto di tipi generici aperti (Any, Object, dict aperti).
3. CONTROLLI DI CONTRATTO:
   - All'ingresso: valida le precondizioni e solleva eccezione tipizzata se violate.
   - All'uscita: valida postcondizioni e invariante. In caso di violazione, solleva InvariantViolationError.
4. ZERO GHOST CODE: Implementa esclusivamente la logica minima per soddisfare il contratto.
```

#### Template 3-bis (Cap. 16): Generazione Test Black-Box su Interface Stub (Sessione Cieca LLM B)
```text
RUOLO: Ingegnere QA indipendente specializzato in verifica Black-Box e Design by Contract.
CONTESTO OPERATIVO:
Devi scrivere una suite di test automatici (pytest) per verificare un componente di cui NON puoi vedere l'implementazione interna. La tua unica fonte di verità è la specifica formale e l'Interface Stub pubblico.
SPECIFICA FORMALE: [Incollare requisiti, contratti e invarianti]
INTERFACE STUB (CORNICE VUOTA): [Incollare firme, parametri tipizzati ed eccezioni - ZERO codice interno]
ISTRUZIONI TASSATIVE:
1. COPERTURA: Casi nominali; casi limite (0, min/max, stringhe vuote, confini esatti); negative testing (input illegali con assert su eccezione specifica).
2. DIVIETO ASSERZIONI VACUE: Vietato asserire solo che il codice non crashi o che il risultato non sia None. Asserisci il valore esatto o la proprietà matematica prescritta.
3. ASTENSIONE SU AMBIGUITÀ: Se un caso limite non è specificato, NON inventare il comportamento: inseriscilo nella sezione finale [CASI AMBIGUI / UNKNOWN].
4. Per ogni test, inserisci il commento: [RAZIONALE DELL'ORACOLO]: che giustifica il valore atteso rispetto alla specifica.
```

#### Template 3-ter (Cap. 16): Analisi Spec-Anchored di un Mutante Sopravvissuto
```text
RUOLO: Analista di Assurance per il triage dei mutanti sopravvissuti.
SPECIFICA APPROVATA (UNICA FONTE DI VERITÀ): [Incollare i requisiti e gli invarianti dei Capitoli 4 e 6]
MUTANTE SOPRAVVISSUTO DA CLASSIFICARE:
- Descrizione della mutazione (es. "alla riga 24, `>=` è stato mutato in `>`"): [Incollare report sintetico del mutante]
- Contesto pubblico della funzione (solo firma/Interface Stub): [Incollare lo stub]
COMPITO:
1. Confronta il comportamento alterato dalla mutazione con la Specifica approvata.
2. Classifica il mutante in UNA delle tre categorie:
   - [EQUIVALENTE]: la modifica non cambia alcun risultato osservabile ammesso dalla specifica;
   - [GHOST_CODE]: la riga mutata implementa una condizione non richiesta dalla specifica (da segnalare per la rimozione);
   - [LACUNA_TEST]: la mutazione viola un caso limite della specifica non ancora coperto dai test congelati.
3. Solo se classifichi il caso come [LACUNA_TEST], scrivi il test `pytest` mancante derivando il valore atteso ESCLUSIVAMENTE dalla Specifica (con relativo `[RAZIONALE DELL'ORACOLO]`). Non copiare né dedurre comportamenti non scritti nella Specifica.
```

#### Template 4 (Cap. 20/21): Blind Code Review (Audit Indipendente a Stanza Cieca)
```text
RUOLO: Revisore Indipendente di Sicurezza del Software (Modalità Blind Review).
CONTESTO: Devi verificare se il codice candidato soddisfa integralmente la specifica contrattuale fornita. Non presumere che sia corretto, né che sia difettoso. Cerca discrepanze dimostrabili.
SPECIFICA ATTESA: [Incollare la specifica approvata e gli invarianti critici]
CODICE CANDIDATO SOTTO ESAME: [Incollare il codice sorgente da analizzare]
ISTRUZIONI:
1. Ispeziona attivamente: violazioni di postcondizioni/invarianti; race conditions; errori sui valori limite; eccezioni soppresse silenziosamente; assunzioni implicite non verificate.
2. FORMATO DELLA RISPOSTA (OBBLIGATORIO):
   - [VERDETTO]: (VIOLAZIONE DIMOSTRATA | NESSUNA VIOLAZIONE RILEVATA | INCONCLUDENTE)
   - [REQUISITO COINVOLTO]: (Clausola violata o "Nessuno")
   - [EVIDENZA E CONTROESEMPIO RIPRODUCIBILE]: (Input esatto o sequenza temporale con precondizioni ambientali esplicite)
   - [ANALISI CAUSALE]: (Spiegazione tecnica della discrepanza)
   - [LIMITI DELL'ANALISI]: (Aree non coperte, controlli dinamici raccomandati)
```

#### Template 5 (Cap. 22/29): Root Cause Analysis Post-Anomalia Senza Autoassoluzione
```text
RUOLO: Analista di Affidabilità e Ricostruzione Causale Post-Incidente (RCA Specialist).
EVENTO OSSERVATO:
Input che ha scatenato il fallimento: [Incollare input o payload del test]
Sintomo osservato: [Incollare stacktrace o log di errore reale]
Comportamento atteso da specifica: [Incollare invariante violato]
CODICE INTERESSATO: [Incollare frammento di codice del guasto]
MANDATO ANALITICO:
1. Formula 3 distinte IPOTESI CAUSALI (H1, H2, H3), distinguendo sintomo manifesto, causa prossima e causa sistemica.
2. DIVIETO DI PATCH PREMATURA: NON scrivere codice di correzione in questa fase.
3. Per ciascuna ipotesi, specifica quale TEST CONTROLLATO o LOG DI SISTEMA è necessario verificare per confermarla o smentirla.
4. Identifica se l'anomalia manifesta una rottura di assunzione censita nel Risk Register o una nuova classe di pericolo.
```

### 4.32 Stele di Rosetta a 4 Colonne e i 6 Red Flags del Codice (Appendice ⌘) `[EXPLICIT]`

#### A. Stele di Rosetta dei Costrutti Fondamentali
| Concetto | Python | JavaScript / Node.js | Bash | PowerShell |
| :--- | :--- | :--- | :--- | :--- |
| **Ingresso Funzione** | `def f(a, b):` | `function f(a, b) {` | `f() { a=$1; b=$2;` | `function f { param($a, $b)` |
| **Valore Nullo/Assente** | `None` | `null` e `undefined` | Stringa vuota `""` | `$null` |
| **Numeri e Denaro** | `Decimal("0.10")` (float non sicuro) | Interi in centesimi (Number float non sicuro) | Solo interi `$((a + b))` | `[decimal]0.10d` (double non sicuro) |
| **Cattura Eccezioni** | `try: ... except Err:` | `try { ... } catch (e) {` | `set -e` con costrutti condizionali (`if ! cmd; then ...` o `cmd || rc=$?`; evitare il controllo successivo di `$?` su comandi semplici sotto `set -e`) | `try { ... } catch {` con `-ErrorAction Stop` |
| **Sink Filesystem Scrittura** | `open("f", "w")` | `fs.writeFile("f", ...)` | `>` sovrascrive, `>>` accoda | `Set-Content` o `Out-File` |
| **Sink Esecuzione Shell** | `subprocess.run([...])` | `child_process.exec(...)` | Invocazione diretta, `eval` | `& comando`, `Invoke-Expression` |

#### B. I 6 Grandi Red Flags dell'AI nel Codice e Prontuario di Correzione
1. **La Botola che Maschera il Guasto** (Silencing Errors)
   - *DIFETTO (Python):*
     ```python
     try:
         salva_fattura(f)
     except Exception:
         pass
     ```
   - *CORRETTO:*
     ```python
     try:
         salva_fattura(f)
     except OSError as e:
         log.error(e)
         raise
     ```
   - *DIFETTO (JS):* `try { await salvaFattura(f); } catch (e) {}`
   - *CORRETTO:* `try { await salvaFattura(f); } catch (e) { console.error(e); throw e; }`
   - *DIFETTO (Bash):* `cp fattura.pdf /archivio/ 2>/dev/null || true`
   - *CORRETTO:*
     ```bash
     set -euo pipefail
     cp fattura.pdf /archivio/ || { echo "Copia fallita" >&2; exit 1; }
     ```

2. **L'Iniezione Cieca di Stringhe** (Unsafe String Concatenation)
   - *DIFETTO (SQL):* `cur.execute("SELECT * FROM clienti WHERE nome = '" + nome + "'")`
   - *CORRETTO:* `cur.execute("SELECT * FROM clienti WHERE nome = ?", (nome,))`
   - *DIFETTO (JS/SQL):* `db.query("SELECT * FROM clienti WHERE nome = '" + nome + "'")`
   - *CORRETTO:* `db.query("SELECT * FROM clienti WHERE nome = $1", [nome])`
   - *DIFETTO (Bash):* `bash -c "ping -c 1 $HOST"`
   - *CORRETTO:* `ping -c 1 -- "$HOST"` (previa validazione di `$HOST` contro allowlist).

3. **L'Assunzione Ottimistica di Rete** (Missing Timeouts & Status Checks)
   - *DIFETTO:* `res = requests.get(url)` (rimane bloccato all'infinito se il server non risponde).
   - *CORRETTO:* `res = requests.get(url, timeout=5.0); res.raise_for_status()`

4. **Il Controllo Disgiunto** (TOCTOU / Race Condition)
   - *DIFETTO:* `if os.path.exists(f): open(f, 'r')` (tra il controllo e l'apertura il file può sparire o cambiare proprietario).
   - *CORRETTO:* Gestire la lettura atomicamente catturando `FileNotFoundError` o usando lock esclusivi.

5. **La Precondizione Debole** (Missing Input Validation)
   - *DIFETTO:* `def media(valori): return sum(valori) / len(valori)` (ZeroDivisionError con lista vuota).
   - *CORRETTO:*
     ```python
     def media(valori):
         if not valori:
             raise ValueError("Lista vuota")
         return sum(valori) / len(valori)
     ```

6. **Il Fallback Velenoso** (Poisonous Silent Fallback)
   - *DIFETTO:* `def get_discount(user): return user.discount if user else 0.0` (maschera un utente nullo restituendo uno sconto 0 anziché segnalare un errore di autorizzazione).
   - *CORRETTO:* Sollevare un'eccezione esplicita `ValueError("User non valido")` quando l'entità attesa è assente.

### 4.33 Modello Alloy 6 Integrale con Separation of Duties Dinamica (Appendice ◈) `[EXPLICIT]`
Il seguente modello Alloy 6 risolve formalmente il caso studio delle autorizzazioni finanziarie con deleghe transitive mediante il motore SAT:

```alloy
module payment_authorization_v2

abstract sig Role {}
one sig MakerRole, CheckerRole extends Role {}

sig User {
    roles: set Role,
    delegatesTo: set User
}

sig Payment {
    creator: one User,
    approver: lone User
}

// Navigazione a grafo con chiusura transitiva
fun transitiveDelegates(u: User): set User {
    u.^delegatesTo
}

fun delegatedFrom(u: User): set User {
    u.(^(~delegatesTo))
}

fun effectiveRoles(u: User): set Role {
    u.roles + (u.delegatedFrom).roles
}

fact StructuralInvariants {
    // 1. Assenza di cicli nella delega: relazione identità disgiunta dalla chiusura
    no iden & ^delegatesTo
    // 2. Requisito ontologico: chi crea il pagamento deve possedere il MakerRole
    all p: Payment | MakerRole in p.creator.effectiveRoles
}

// Guardia Operativa Simmetrica: impedisce collisioni tra creatore e approvatore
pred isAuthorizedApproval(p: Payment, u: User) {
    CheckerRole in u.effectiveRoles
    u != p.creator
    u not in p.creator.transitiveDelegates
    p.creator not in u.transitiveDelegates
}

fact ApplicationWorkflowRule {
    all p: Payment | some p.approver => isAuthorizedApproval[p, p.approver]
}

// 1. Testimone di Consistenza e Non-Vacuità (Witness / SAT)
pred ScenarioSuccessfulDelegationAndPayment {
    some disj u1, u2, u3: User | {
        u1 in u2.delegatesTo
        MakerRole in u3.roles
        CheckerRole in u2.roles
        MakerRole in u1.roles
        some p: Payment | {
            p.creator = u3
            p.approver = u1
        }
    }
}

// 2. Invariante di Sicurezza Assoluto da Verificare (Safety / UNSAT)
assert StrictSeparationOfDuties {
    no p: Payment | some p.approver and (
        p.creator = p.approver or
        p.approver in p.creator.*delegatesTo or
        p.creator in p.approver.*delegatesTo
    )
}

run ScenarioSuccessfulDelegationAndPayment for 4 but exactly 3 User, 1 Payment
check StrictSeparationOfDuties for 6 but exactly 4 User, 2 Payment
```

*Nota di lettura formale (limiti del modello statico):* Il modello `payment_authorization_v2` analizza uno **snapshot statico** all'istante di validazione del pagamento. Poiché `fact ApplicationWorkflowRule` impone assiomaticamente `isAuthorizedApproval` su tutte le istanze ammissibili del solver (e `x.*delegatesTo` coincide con `x + x.^delegatesTo`), il comando `check StrictSeparationOfDuties` verifica esclusivamente che le clausole della guardia `isAuthorizedApproval` (insieme a `StructuralInvariants`) implichino logicamente `StrictSeparationOfDuties` entro lo scope analizzato, mentre `run ScenarioSuccessfulDelegationAndPayment` accerta la non-vacuità dei `fact` in tale scope. Il modello **non dimostra** in modo indipendente che un workflow dinamico o un'implementazione reale rispetti la guardia o non possa eluderla lungo una sequenza temporale di transizioni (verifica che richiederebbe la modellazione esplicita delle transizioni di stato senza imporre la proprietà obiettivo a priori tramite `fact`).

### 4.34 Baseline di Hardening per Runner di Codice Sintetico su Linux (Appendice ▣) `[EXPLICIT]`

#### Comando Podman Rootless Conforme alla Baseline di Assurance:
*(Nota sui segnaposto: il riferimento immagine `registry.internal.corp/testing-harness/python@sha256:7f83b1657ff1...` — con digest troncato — così come `/etc/containers/seccomp_runner_strict.json` e `/app/test_entrypoint.py` sono segnaposti illustrativi non eseguibili letteralmente e vanno sostituiti con un digest SHA-256 integrale e artefatti reali. Nota operativa in Podman `--read-only` attiva di default `--read-only-tmpfs=true`, che secondo versione e configurazione può montare filesystem temporanei scrivibili su `/tmp`, `/var/tmp`, `/run`, `/dev` e `/dev/shm`; usare `--read-only-tmpfs=false` o mount espliciti `noexec,nosuid,nodev` se si richiede controllo stretto su tali path. Prerequisiti ambientali: in modalità rootless i flag `--pids-limit`, `--memory`, `--memory-swap` e `--cpus` richiedono sull'host Linux `cgroups v2`, delega `systemd` dei controller `cpu`, `memory` e `pids`, e supporto/compatibilità di `memory.swap.max`.)*
```bash
podman run --rm \
  --name "runner-task-8f3a21" \
  --timeout 30 \
  --stop-timeout 5 \
  --network none \
  --read-only \
  --read-only-tmpfs=false \
  --tmpfs /tmp:rw,noexec,nosuid,nodev,size=64m \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --security-opt seccomp=/etc/containers/seccomp_runner_strict.json \
  --pids-limit 128 \
  --memory 256m \
  --memory-swap 256m \
  --cpus 1.0 \
  --user 65534:65534 \
  registry.internal.corp/testing-harness/python@sha256:7f83b1657ff1... \
  python3 -u -B /app/test_entrypoint.py
```

#### Suite di Test Negativi di Conformità del Confinamento (`test_sandbox_compliance.py`):
```python
import errno
import os
import socket
import pytest

# Parametrizzare sugli errno attesi dal meccanismo di isolamento dell'ambiente reale
# (es. {errno.ENETUNREACH} con --network none; {errno.EACCES, errno.EPERM} con seccomp/LSM).
EXPECTED_EGRESS_ERRNOS = {errno.ENETUNREACH}

def test_ipv4_tcp_egress_is_blocked():
    """Verifica Asse 4: accerta il blocco egress escludendo timeout, DNS ed errori ordinari di rete."""
    with pytest.raises(OSError) as excinfo:
        with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
            s.settimeout(2.0)
            # Indirizzo IP numerico per evitare interferenze DNS; in --network none verificare anche
            # l'assenza di interfacce non-loopback e route esterne nell'ambiente target.
            s.connect(("1.1.1.1", 80))
    assert not isinstance(excinfo.value, TimeoutError), "Un timeout non dimostra il blocco dell'egress."
    assert excinfo.value.errno in EXPECTED_EGRESS_ERRNOS, (
        f"Errore di rete {excinfo.value.errno} non coerente con il confinamento atteso ({EXPECTED_EGRESS_ERRNOS})."
    )

def test_filesystem_root_is_readonly():
    """Verifica Asse 5: accerta il mount read-only (ST_RDONLY + EROFS), non un semplice EACCES DAC."""
    st = os.statvfs("/")
    assert bool(st.f_flag & os.ST_RDONLY), "La rootfs non risulta montata con flag ST_RDONLY."

    # RO_PROBE_PATH deve puntare a un percorso nella rootfs configurato come scrivibile a livello DAC
    # per l'UID del runner, così da distinguere EROFS da PermissionError (EACCES).
    probe_path = os.environ.get("RO_PROBE_PATH", "/app/writable_dac_probe.txt")
    with pytest.raises(OSError) as excinfo:
        with open(probe_path, "w") as f:
            f.write("violazione")
    assert excinfo.value.errno == errno.EROFS, (
        f"Atteso errno.EROFS (mount read-only), ottenuto errno={excinfo.value.errno}."
    )

def test_pids_limit_prevents_forkbomb():
    """Verifica Asse 2: accerta che il limite pids.max arresti fork-bomb."""
    created_pids = []
    hit_exception = False
    try:
        for _ in range(200):  # Superiore alla quota di 128
            pid = os.fork()
            if pid == 0:
                os._exit(0)
            else:
                created_pids.append(pid)
    except (BlockingIOError, OSError):
        hit_exception = True
    finally:
        for p in created_pids:
            try:
                os.waitpid(p, 0)
            except OSError:
                pass
    assert hit_exception is True, "Il limite pids.max non ha bloccato la generazione di processi!"
```

### 4.35 Modelli di Sicurezza Host OS e Autorizzazione Runtime (Appendice ♖) `[EXPLICIT]`

1. **Ordine Canonico delle ACE nelle DACL di Windows**:
   Le Access Control Entry vengono valutate sequenzialmente dal kernel secondo l'ordine:
   `1. ACE Deny esplicite -> 2. ACE Allow esplicite -> 3. ACE Deny ereditate -> 4. ACE Allow ereditate`.  
   L'esame si arresta non appena tutti i diritti richiesti sono concessi o non appena un singolo diritto è negato esplicitamente. In una DACL non canonica, una ACE Allow esplicita precedente può concedere l'accesso prima che venga valutata una ACE Deny successiva.
2. **Landlock LSM su Linux**:
   Modulo di sicurezza del kernel (5.13+) che consente a processi ordinari non privilegiati di autolimitarsi a runtime (`landlock_restrict_self`). A differenza di `chroot`, è immune da evasioni per directory traversal: tentativi di accedere a percorsi non autorizzati restituiscono `EACCES`. La protezione non costituisce tuttavia un isolamento assoluto: opera in modo additivo rispetto ai permessi DAC (non concede diritti ulteriori), copre esclusivamente i diritti e gli oggetti supportati dall'ABI del kernel in uso e dichiarati nella maschera della ruleset, non revoca l'accesso a file descriptor già aperti prima di `landlock_restrict_self()` e non sostituisce un filtro sulle syscall (come `seccomp-bpf`).
3. **Ereditarietà dei File Descriptor e Flag `O_CLOEXEC`**:
   L'invocazione di `chroot` o namespaces non revoca i descrittori di file aperti. In seguito a `fork()`, tutti i file descriptor sono ereditati dal figlio. Il flag `O_CLOEXEC` interviene solo al momento della successiva `execve()`. Descrittori aperti ereditati senza close-on-exec consentono l'accesso alla risorsa host (`os.read(fd)`) anche all'interno di un container isolato.
4. **macOS TCC (Transparency, Consent, and Control)**:
   Presidia risorse sensibili (Documenti, Download, Desktop, microfono, telecamera) tramite il demone `tccd`. In ambienti CI/CD headless privi di interfaccia grafica, l'accesso a tali cartelle fallisce sistematicamente con `EPERM` a meno di pre-autorizzazione formale tramite profili di gestione MDM / Privacy Preferences Policy Control (PPPC).


---

## 5. LIVELLO 4 (L4) — VINCOLI, ECCEZIONI, ANTI-PATTERN E CASI LIMITE

### 5.1 Anti-Pattern Metodologici e Falsi Sensi di Sicurezza
- **The Flat Assurance Trap**: Trattare ogni componente con lo stesso rigore probatorio (iper-ingegnerizzazione paralizzante per script banali vs sotto-ingegnerizzazione catastrofica per moduli safety-critical).
- **The Zero-Failure Fallacy**: Inferire probabilità zero di errore dall'assenza di crash su 50.000 test eseguiti su casi favorevoli (*happy path*).
- **The Rubber-Stamping Authority (LGTM Syndrome)**: Firma formale apposta da un revisore senza ispezione cognitiva dei tracciati probatori o sotto saturazione della riserva cognitiva (*Diff Drowning* su diff > 200 righe).
- **The Tautological Oracle (Mirror Test)**: Test automatizzato generato dal medesimo LLM che ha prodotto il codice, il quale ricalca la logica difettosa verificando che il codice faccia ciò che fa, anziché verificare il requisito di dominio.
- **The Green Board Fallacy**: Presumere che una pipeline CI/CD interamente verde certifichi l'assenza di difetti semantici (i test possono essere vacui o privi di asserzioni).
- **Patch-and-Pray (Toppa alla Cieca)**: Risoluzione di un fallimento mediante copia-e-incolla dell'errore nella chat dell'LLM, accettando toppe sintattiche che mascherano il sintomo introducendo codice fantasma (*Ghost Code*) o dissimulando le eccezioni.
- **Epistemic Laundering**: Trasformazione progressiva di un'ipotesi probabilistica dell'LLM in un'assunzione di design, poi in un requisito di sistema, e infine in un falso "fatto verificato" privo di alcuna prova empirica.
- **Lethal Schema Drift**: Esecuzione di migrazioni di database irreversibili contemporaneamente a una Canary Release, scatenando il collasso immediato della versione Baseline condivisa.
- **Poison Fallback**: Meccanismo di ripiego che restituisce dati fittizi o vuoti pur di non emettere un errore HTTP 500, corrompendo silenziosamente lo stato contabile o clinico a valle.

### 5.2 Divieti Tassativi ed Invarianti Decisionali
1. **Divieto di Override su AL-3**: Tassativamente interdetto forzare a PASS un Decision Gate per componenti AL-3 in presenza di test falliti o lacune probatorie.
2. **Divieto di Auto-Approvazione**: Lo sviluppatore o l'autore del prompt non può ricoprire il ruolo di revisore o approvatore formale sul proprio artefatto (separazione dei compiti nella matrice ARCI-V).
3. **Divieto di Auto-Approvazione Agentica**: Nessun agente AI, LLM o pipeline autonoma può autorizzare o firmare l'avanzamento al gate decisionale; la decisione appartiene esclusivamente a persone fisiche.
4. **Divieto di Voto a Maggioranza (Majority Voting Fallacy)**: Vietato risolvere disaccordi tra più modelli LLM per alzata di mano (es. "2 su 3 dicono PASS"). Una singola violazione identificata da un modello prevale su cento approvazioni conformiste.
5. **Divieto di Segreto Committato**: Una credenziale registrata anche una sola volta nella cronologia Git è considerata compromessa a tempo indeterminato; la cancellazione tramite `git rm` non sana l'esposizione e richiede la rotazione immediata della chiave.
6. **Divieto di Autorità Ambientale su Agenti**: Vietato accordare ad agenti LLM token di accesso universali o shell di sistema aperte; ogni strumento deve operare sotto Least Authority con validazione deterministica degli input a monte.

### 5.3 Regole di Stop e Protocolli Operativi
- **3-Strike Rule per il Debugging Assistito**: Se un componente difettoso non viene corretto dall'LLM entro tre iterazioni circoscritte, scatta l'abbandono categorico (*Scrap & Drop*): cancellazione del file, marcatura NO-GO e riprogettazione manuale pulita a partire dalla specifica (Capitolo 22).
- **Checklist di Falsificazione Mentale in 5 Domande (Appendice ⌘)**:
  1. *Cosa entra, da chi, e chi ha il diritto di chiamare?* (Verifica di precondizioni e tipi chiusi).
  2. *Cosa tocca il mondo esterno e come è costruito il comando?* (Ispezione di Sink e perimetri).
  3. *Se la risorsa esterna tarda, fallisce o muta, cosa accade?* (Timeout, circuit breaker, concorrenza).
  4. *Quando qualcosa fallisce, qualcuno lo viene a sapere?* (Divieto di eccezioni inghiottite e fallback velenosi).
  5. *Esiste una riga che non so spiegare con parole mie?* (Se sì, marcatura obbligatoria come `UNKNOWN`).
- **Protocollo di Override Vincolato (5 Condizioni Cumulative)**:
  *(Precondizione di ammissibilità: applicabile esclusivamente ove previsto dalla policy per scostamenti circoscritti su livelli AL-1/AL-2; categoricamente vietato per componenti `AL-3` e per stati bloccanti `NO-GO`, `FAIL` o `UNKNOWN` esclusi dalla policy in coerenza con § 5.2 e § 6.3.)*
  1. Autorità formale designata e tracciata con firma crittografica;
  2. Motivazione razionale esplicita verbalizzata nel fascicolo;
  3. Confinamento operativo del blast radius a runtime (canary, sandbox);
  4. Iscrizione immediata del debito epistemico nel Risk Register con scadenza (*Time-to-Evaporate*);
  5. Piano di rollback collaudato e deterministico disponibile.

### 5.4 Limiti di Validità delle Evidenze e Incertezze Aperte
- **Inability to Verify != PASS**: Se l'oracolo va in timeout, l'ambiente di test non è disponibile o la specifica è vaga, lo stato epistemico è rigorosamente **`UNKNOWN`** e impone l'azione di blocco **`BLOCK`** o **`ESCALATE`**.
- **Validità del Fuzzing e PBT**: Il verdetto PASS attesta l'assenza di controesempi esclusivamente entro la grammatica e lo spazio campionato dal generatore; non garantisce l'assenza di difetti su input infiniti o su architetture hardware non strumentate.
- **Teorema di Rice**: Qualsiasi analisi statica è soggetta a un compromesso teorico insuperabile tra *Soundness* (sovrastima, genera falsi positivi) e *Completeness* (sottostima, genera falsi negativi). Nessun report SAST vuoto dimostra l'assoluta assenza di vulnerabilità semantiche.

---

## 6. INCERTEZZE, ASSENZA DI DATI E LIMITI DELLA FONTE PRIMARIA

### 6.1 Qualificatore Concettuale «EPSS Elevato» (Capitolo 17)
- **Stato Epistemico**: `[EXPLICIT]` per il termine qualitativo / `[UNRESOLVED]` per la soglia numerica.
- **Trattamento**: Il manuale fissa il range probabilistico predittivo `[0.0, 1.0]` per l'EPSS e stabilisce la regola di blocco a 4 condizioni associata a `CVSS >= 9.0`. Il testo primario non indica alcuna soglia numerica universale rigida (es. 0.10 o 0.20), né delega formalmente la soglia a policy locali. L'auditor deve applicare il vincolo qualificando come bloccante qualsiasi vulnerabilità con CVSS critico che presenti un punteggio EPSS giudicato elevato (alta probabilità predittiva di sfruttamento nei successivi 30 giorni) o sfruttamento attivo confermato in cataloghi dedicati (es. CISA KEV), senza inserire soglie numeriche arbitrarie.

### 6.2 Durata e Criterio di Stop del Fuzzing Avversariale (Capitolo 18)
- **Stato Epistemico**: `[EXPLICIT]` / `[UNRESOLVED]`.
- **Trattamento**: Il manuale prescrive l'obbligo di fuzzing per AL-2 e AL-3 fino a "raggiungimento della convergenza della ricerca avversariale e assenza di crash", senza prescrivere durate temporali (ore/giorni) o quote numeriche fisse di esecuzioni valide per ogni architettura. L'oracolo deve attestare la convergenza statistica della copertura dei rami prima di autorizzare la chiusura della prova.

### 6.3 Interazione tra stato PARTIAL (azione HOLD) e Divieto di Override su AL-3 (Capitolo 10 vs Capitolo 23)
- **Stato Epistemico**: `[EXPLICIT]` per le regole distinte / `[INFERRED]` per la sintesi operativa.
- **Trattamento**: Il Capitolo 10 vieta tassativamente qualsiasi deroga o override per componenti AL-3. Il Capitolo 23 distingue lo **stato probatorio** `PARTIAL` (copertura parziale gestibile con contenimento) dalla connessa **azione del Decision Gate** `HOLD` (sospensione temporanea in attesa di verifica e confinamento, evolvibile in ammissione con confinamento). La sintesi di assurance adotta la linea conservativa: per i moduli classificati **AL-3**, qualsiasi lacuna probatoria impone lo stato **`NO-GO`** (azione `ESCALATE`), precludendo `PARTIAL`/`HOLD` e confinando l'ammissibilità dello stato `PARTIAL` e dell'azione `HOLD` ai soli livelli **AL-1** ed **AL-2**.

### 6.4 Integrazione Operativa dell'Escalation a CODEOWNERS
- **Stato Epistemico**: `[INFERRED]`.
- **Trattamento**: Il manuale stabilisce in modo esplicito la regola fail-closed per cui l'incapacità di verificare forza il gate a blocco (`Inability to Verify != PASS`). L'istradamento automatico di tale blocco verso le figure censite nel file di governance del repository `CODEOWNERS` (Appendice ☰) costituisce un'integrazione di workflow derivata ed etichettata come deduzione applicativa.

---

## 7. RACCORDO METODOLOGICO CON LE APPENDICI SPECIALISTICHE

### 7.1 Appendice ✦ — Diversità Tecnica e Matrice 11 × 11
L'accordo tra modelli non garantisce indipendenza a causa della correlazione dei dati di addestramento. La selezione della coppia `(M_gen, M_audit)` deve avvenire consultando la **Matrice di Diversità Tecnica (11 × 11)**, privilegiando coppie a diversità **`ALTA`** o **`MOLTO-ALTA`** (selezionando modelli, varianti e regimi di addestramento effettivamente differenziati e documentati per release: ad esempio, non generalizzare per area geografica — poiché Llama 4 usa architettura MoE e non densa — e distinguere tra varianti quali DeepSeek-R1-Zero [RL puro] vs DeepSeek-R1 [pipeline SFT+RL], nonché all'interno della famiglia Qwen-Coder tra varianti dense e varianti MoE come Qwen3-Coder-480B-A35B, non classificabili indiscriminatamente come modelli a ragionamento con RL puro). La revisione deve applicare il protocollo di **Blind Code Review** (Template 4), inviando al revisore esclusivamente la specifica formale e il codice candidato privo di commenti dell'autore.

### 7.2 Appendice ⌨ — Prompt Engineering Contrattuale e Difesa Avversariale
Il prompt engineering per l'assurance rigetta il linguaggio informale ed applica i **Sette Pattern Difensivi**:
- **P1 (Contract-First)**: Formalizzazione a monte di tipi e contratti Hoare prima della logica algoritmica.
- **P2 (Grounded Context)**: Confinamento della conoscenza alle sole tabelle di verità fornite nel contesto chiuso.
- **P3 (De-Biased Blind Querying)**: Formulazione neutra del compito per disinnescare la compiacenza statistica.
- **P4 (Explicit Epistemic Abstention)**: Obbligo per il modello di emettere `UNKNOWN` di fronte a specifiche lacunose.
- **P5 (Provenance-Based Tagging)**: Obbligo di marcare ogni frase con tag `[FACT]`, `[ASSUMPTION]` o `[UNKNOWN]`.
- **P6 (Negative Constraints)**: Divieto tassativo di silenziamento delle eccezioni e fallback velenosi (`fail-fast`).
- **P7 (Candidate Adversarial Falsification)**: Istruire il modello a generare casi limite per tentare di smentire il codice.
*Sicurezza Avversariale:* I prompt non costituiscono barriere di sicurezza; l'isolamento deterministico nel kernel (Capitolo 14) serve a **contenere il *blast radius*** dell'esecuzione, ma non neutralizza di per sé gli attacchi semantici di *Jailbreaking*, *Direct/Indirect Prompt Injection*, *Tool Poisoning* e *Confused Deputy* che operano attraverso dati e tool autorizzati entro il perimetro, i quali richiedono controlli applicativi, minimizzazione dell'autorità per singolo tool, validazione deterministica degli argomenti e HITL sulle azioni critiche.

### 7.3 Appendice ⌘ — Decodifica per Non Programmatori e Stele di Rosetta
L'ispezione visiva del codice è guidata dal **Modello Mentale a 3 Passaggi**:
1. **Sorgente (*Source*)**: da dove entra il dato;
2. **Trasformazione Pura**: elaborazione logica in memoria senza alterazione dello stato esterno;
3. **Punto di Impatto (*Sink*)**: istruzione che modifica il mondo reale (scrittura su file, query SQL, socket di rete, esecuzione comandi di sistema).
L'ispezione applica il **Protocollo Inverso**: Uscita -> Punti di Impatto -> Guardie di sicurezza -> Calcolo interno. Si controllano i **6 Red Flags dell'AI**: botole che silenziano errori, concatenazioni di stringhe nei sink, chiamate di rete prive di timeout, controlli disgiunti non atomici (race conditions), precondizioni deboli e fallback velenosi. I formati di configurazione (JSON, YAML, TOML, XML, CSV) devono essere ispezionati con lo stesso rigore del codice, neutralizzando interpretazioni non sicure dei parser (es. `safe_load`).

### 7.4 Appendice ⬡ — Strumenti Software di Verifica ed Estrattori AST
L'assurance impone l'impiego integrato di strumenti di analisi statica deterministica, motori di testing dinamico/stocastico e strumenti dedicati *alla* verifica formale *(non «formalmente verificati» essi stessi né tutti deterministici, come nel caso di fuzzer e PBT)*:
- *Analisi Statica e Linter*: ShellCheck (GPL-3.0), Opengrep (LGPL-2.1), Ruff (MIT), Bandit (Apache-2.0), Mypy (MIT).
- *Parsing Sintattico ed Estrazione Firme API*: Tree-sitter (MIT), ANTLR (BSD-3), Griffe (ISC), Clang (Apache-2.0 w/ LLVM Exception), Roslyn (MIT).
- *Test e Copertura*: pytest (MIT), Coverage.py (Apache-2.0 — *misura statement/branch coverage in Python; non copre MC/DC, che richiede tool dedicati al linguaggio target*), mutmut (BSD-3), Hypothesis (MPL-2.0).
- *Fuzzing e Dinamica*: Atheris (Apache-2.0), AFL++ (AGPL-3.0), Compiler Sanitizers ASan/TSan/UBSan.
- *Sicurezza e Filiera*: Gitleaks (MIT), Sigstore Cosign (Apache-2.0), Trivy (Apache-2.0).
- *Verifica Formale*: Alloy 6 Analyzer (Apache-2.0), Z3 SMT Solver (MIT), TLA+ Tools (MIT), Kani Rust Verifier (Apache-2.0/MIT).

### 7.5 Appendice ⊞ — Architettura dell'Ecosistema AI Locale (Workstation Privata) `[EXPLICIT]`
L'allestimento di un server AI locale realizza la sovranità cognitiva sui dati sensibili organizzando l'infrastruttura su 5 livelli logici (L1 Interfaccia, L2 Coordinatore Cognitivo, L3 Dogana MCP, L4 Bracci Operativi deterministici, L5 Risorse Fisiche).

#### A. Calcolo del Fabbisogno Hardware e Memoria (VRAM/RAM)
- **Impronta dei Pesi del Modello ($\text{VRAM}_{\text{weights}}$)**:
  $$\text{VRAM}_{\text{weights}} (\text{GB}) \approx \text{Parametri (Miliardi)} \times \text{Bytes per Parametro} \times 1.2$$
  *(dove Bytes per Parametro = 0.5 per 4-bit Q4, 1.0 per 8-bit Q8, 2.0 per FP16. Il fattore 1.2 compensa l'overhead di allocazione CUDA).*
- **Dimensionamento KV Cache ($\text{VRAM}_{\text{KV}}$)**:
  Nei modelli Transformer la KV Cache cresce linearmente con la lunghezza del contesto. L'uso della quantizzazione KV (`OLLAMA_KV_CACHE_TYPE=q8_0` o `q4_0`) riduce l'impronta fino al 50-75%. La quantizzazione KV tramite `OLLAMA_KV_CACHE_TYPE` richiede **Flash Attention abilitato** e supportato dal backend e dall'architettura del modello in uso (secondo la versione di Ollama; nelle configurazioni/versioni in cui non è attivo automaticamente occorre impostare anche `OLLAMA_FLASH_ATTENTION=1`).

#### B. Fisica dell'Inferenza e Throughput di Calcolo
Limitatamente a **modelli densi**, in fase di *decode* a **batch size = 1** e in regime *memory-bandwidth-bound* (contesto moderato in cui il trasferimento della KV cache non domina rispetto ai pesi), la velocità approssimata di generazione token per token è data da:
$$\text{Throughput (tok/s)} \approx \frac{\text{Memory Bandwidth (GB/s)}}{\text{Dimensione Modello in VRAM (GB)}} \times \text{MBU}$$
*(dove MBU - Memory Bandwidth Utilization varia tipicamente tra 0.60 e 0.85 secondo l'architettura hardware. La formula non si applica direttamente a modelli Mixture-of-Experts [MoE], nei quali i byte letti per token dipendono dai soli parametri attivi e non dall'intera impronta VRAM, né a carichi batch > 1 o in fase di prefill compute-bound.)*

#### C. Hardening dei Server MCP
Perimetro filesystem circoscritto a singola cartella di progetto (divieto di esporre `~` o `/`), disattivazione di server shell generici, isolamento di rete dei tool locali (`network_mode: none`), credenziali database strictly read-only (`SELECT`).

### 7.6 Appendice ▣ & ♖ — Sandboxing e Modelli di Sicurezza dell'Host OS
Il confinamento del codice non fidato opera lungo i **5 assi operativi interdipendenti**:
- *Asse 1 (Namespaces)*: Partizione della visibilità (PID, net, mnt, ipc, user, uts).
- *Asse 2 (cgroups v2)*: Limiti di disponibilità risorse (`memory.max`, `cpu.max`, `pids.max`).
- *Asse 3 (seccomp-bpf)*: Filtro fail-closed sulle syscall (defaultAction: `ERRNO`).
- *Asse 4 (Rete)*: Disattivazione totale della rete (`--network none`) o blocco traffico in uscita (no-egress).
- *Asse 5 (Autorità Oggetti)*: Filesystem root montato in sola lettura (`--read-only`, tenendo presente che in Podman `--read-only-tmpfs=true` di default può lasciare scrivibili directory temporanee come `/tmp`, `/var/tmp`, `/run` e `/dev/shm` secondo configurazione e versione, salvo disabilitazione esplicita o mount dedicati), directory temporanea volatile (`tmpfs:size=64m,noexec,nosuid,nodev`), rimozione totale dei privilegi POSIX (`--cap-drop ALL`), bit anti-escalation (`no-new-privileges`) ed esecuzione con utente non privilegiato (`--user 65534:65534`).
- *Meccanismi Host OS*: Risoluzione deterministica dei percorsi via `openat2` (flag `RESOLVE_BENEATH`), autolimitazione filesystem non privilegiata via `Landlock LSM`, ordine canonico delle DACL su Windows (Deny prima di Allow), Mandatory Integrity Control (MIC Low), e protezione del consenso su macOS (TCC).

### 7.7 Appendice ◈ — Alloy 6 e Metodi Formali Neurosimbolici
Alloy traduce specifiche logiche relazionali in formule proposizionali booleane risolte via SAT solver (Kodkod/MiniSat).
- *Small Scope Hypothesis*: La maggioranza dei bug logici ammette controesempi compresi entro una scala ridotta (scope 3–5 atomi). L'esplorazione esaustiva entro tale scope offre elevatissima confidenza.
- *Protocollo Duale di Verifica*: Ogni specifica deve eseguire obbligatoriamente sia il ramo di sicurezza per confutazione (`check SafetyGoal for N` $\implies$ esito atteso UNSAT / nessun controesempio), sia il ramo di testimonianza di vitalità (`run WitnessScenario for N` $\implies$ esito atteso SAT / istanza viva trovata), per accertare che il modello non sia privo di stati operativi o affetto da verità vacua per contraddizione interna dei fatti (`fact`).
- *Separation of Duties Dinamica (DSoD)*: Il modello formale risolve falle di delega mediante navigazione a grafo con chiusura transitiva (`^delegatesTo`) e guardie simmetriche bidirezionali.

### 7.8 Appendice ◫ — Matrice di Raccordo Normativo e Standard di Settore
Il corpus del manuale fornisce l'infrastruttura tecnica e probatoria a supporto della conformità normativa europea ed internazionale. *(Nota di applicabilità: il raccordo ha valore di orientamento tecnico, non sostituisce analisi giuridica e si applica in funzione del ruolo soggettivo ricoperto — es. provider vs deployer, fabbricante/operatore economico, entità essenziale/importante, titolare/responsabile — della classificazione del sistema/prodotto e del contesto operativo di immissione sul mercato o trattamento dati.)*
- **EU AI Act (Reg. UE 2024/1689, come modificato dal Reg. UE 2026/1744, GUUE L 24.07.2026)** *(ambito: principalmente provider e deployer secondo ruolo; decorrenza obblighi high-risk Capo III Sez. 1–3 differita al **2 dicembre 2027** per All. III e al **2 agosto 2028** per All. I ex Art. 6(1), con adeguamenti mirati per PMI/small mid-caps e coordinamento cyber Art. 15–CRA)*: Sistema Gestione Rischi (Art. 9, mod. Art. 9(10): Cap. 2, 10, 30), Data Governance (Art. 10: Cap. 5, 12, 26), Documentazione Tecnica (Art. 11 mod. Art. 11(1)/All. IV: Cap. 4, 7, 13, 33 con ACP), Registrazione Eventi (Art. 12: Cap. 14, 26, 29), Trasparenza e Informazioni ai Deployer da parte del Provider (Art. 13; distinti dagli obblighi diretti dei deployer ex Art. 26 e Art. 50: Cap. 1, 5, 27), Sorveglianza Umana (Art. 14: Cap. 3, 8, 24, 28), Cibersicurezza e Robustezza (Art. 15 coordinato col CRA: Cap. 14, 16, 17, 18, 19 e App. ▣), Sistema Gestione Qualità (Art. 17 mod. Art. 17(3)–(4) / EN 18286), Monitoraggio Post-Commercializzazione (Art. 72 mod.: Cap. 25, 29, 31, 32).
- **Cyber Resilience Act (CRA - Reg. UE 2024/2847)** *(ambito: fabbricanti di prodotti con elementi digitali immessi sul mercato; obblighi principali dall'**11 dicembre 2027**, obblighi di notifica Art. 14 applicabili dall'**11 settembre 2026** ex Art. 71(2))*: Security-by-design, riduzione superficie d'attacco e mitigazione exploit (Art. 13/All. I Parte I: Cap. 13, 14, 17, 18, 19), Gestione delle vulnerabilità e distinta base SBOM machine-readable (Art. 13/All. I Parte II: Cap. 17, 22, 30, 31), Notifica di vulnerabilità attivamente sfruttate e incidenti gravi (Art. 14: preallerta entro **24h**, notifica entro **72h**, relazione finale entro **14 giorni** dalla disponibilità di misura correttiva/mitigativa per vulnerabilità attivamente sfruttate ex Art. 14(2) o entro **1 mese** dalla notifica per incidenti gravi ex Art. 14(4); raccordo operativo Cap. 22, 29).
- **Direttiva Prodotti Difettosi (PLD - Dir. UE 2024/2853)** *(ambito: operatori economici responsabili per prodotti, inclusi software e sistemi AI, immessi sul mercato o messi in servizio dopo l'**8 dicembre 2026** — ossia a decorrere dal **9 dicembre 2026** — ex Art. 2(1) come rettificato in GUUE L, 2026/90364 del 7 maggio 2026; termine di recepimento ex Art. 22)*: Ambito, definizioni, diritto al risarcimento, danno risarcibile inclusa perdita/corruzione di dati, difettosità e operatori responsabili (Artt. 2, 4, 5, 6, 7, 8), Esibizione delle prove su ordine giudiziale (Art. 9) e Onere della prova e presunzioni legali (Art. 10) (Cap. 3, 7, 11, 21, 23, 24, 33 con hash crittografico).
- **Direttiva NIS 2 (Dir. UE 2022/2555)** *(ambito: entità essenziali e importanti nei settori disciplinati)*: Sicurezza della catena di approvvigionamento (`Art. 21(2)(d)`), sicurezza nell'acquisizione, nello sviluppo e nella manutenzione dei sistemi inclusa gestione e divulgazione delle vulnerabilità (`Art. 21(2)(e)`), politiche e procedure per valutare l'efficacia delle misure di gestione dei rischi di cibersicurezza (`Art. 21(2)(f)`) (Cap. 14, 17, 18, 19, 30, 32).
- **GDPR (Reg. UE 2016/679)** *(ambito: titolari e responsabili in presenza di trattamento di dati personali)*: Data Protection by Design and by Default (Art. 25: Cap. 1, 4, 13, 14, 26), Sicurezza del Trattamento (Art. 32: Cap. 2, 10, 14, 17, 18, 26, 28, 32 e App. ▣), Valutazione d'Impatto DPIA (Art. 35: Cap. 1, 2, 5, 10, 19, 30).
- **Standard Internazionali**: ISO/IEC 42001 (AIMS - Clausole 6, 8, All. A/B), ISO/IEC 27001 (Controlli 8.25, 8.28, 8.29, 8.30, 8.31), NIST AI RMF 1.0 (Govern, Map, Measure, Manage), NIST SSDF v1.1 (SP 800-218 / SP 800-218A), OWASP Top 10 for LLM Applications **2026** *(ed. agosto 2026: riordino categorie `LLM01–LLM10` e `LLM08 Hidden Context Exposure`; distinta dalla storica ed. 2025 per mappatura codici)* e, per architetture agentiche autonome, OWASP Top 10 for Agentic Applications **2026** (`ASI01–ASI10`), OWASP ASVS 5.0 (Capitoli V1–V17).

---

**Fine del Documento — Knowledge Base V5 (Sezioni 1–7, fino a § 7.8)**  
<!-- KB5-EOF: COMPLETE -->
