## Rapporto tra Knowledge Base (V5) e manuale originale

Questa Knowledge Base (**KB V5**) è la rappresentazione strutturata e condensata del patrimonio di conoscenze contenuto nel manuale:  
**[⛓ Assurance del Software Assistito da LLM: Principi, Verifica, Evidenze e Governance](../README.md)**

È stata progettata per trasferire a un modello linguistico (LLM) le conoscenze sostanziali del manuale in una forma più compatta, organizzata e facilmente consultabile.

La compressione riguarda la forma espositiva e l'ampiezza didattica, preservando definizioni, assiomi, modelli, formule, vincoli, eccezioni, protocolli decisionali e tracciamento delle incertezze aperte (`[UNRESOLVED]`). Per l'indicizzazione agentica, la KB introduce inoltre una propria meta-tassonomia organizzativa (14 Unità di Estrazione, dipendenze a monte e tag epistemici di provenienza) distinta dalla struttura originaria del manuale.

Quando viene fornita a un LLM, la KB gli mette a disposizione il riferimento metodologico necessario per rispondere a domande, svolgere analisi e applicare i protocolli descritti senza richiedere la consultazione continua del testo originale. Restano invece esterni alla KB — e non eseguibili né verificabili dalla sola KB — i sorgenti integrali degli script CI/CD, gli schemi JSON, le policy YAML e i materiali completi del manuale (`EXT_COOKBOOK` / `NOT_VERIFIABLE`).

Questa KB è quindi concepita come un **trasferimento compatto, epistemologicamente qualificato e strutturato della conoscenza del manuale, destinato all'utilizzo diretto da parte degli LLM**.

La distinzione fondamentale, quindi, è: **la KB non è un semplice riassunto del manuale; è una sua rappresentazione conoscitiva e operativa ottimizzata per il recupero e l'applicazione da parte di un LLM, entro i confini dichiarati dei suoi estratti**.

**[KNOWLEDGE BASE V5](KB_LLM.md)**

