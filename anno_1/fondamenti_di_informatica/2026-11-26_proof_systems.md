## Perche' servono i sistemi di dimostrazione

Il problema principale e' capire **come dimostrare una conseguenza logica** ($\Gamma \models P$):

* **Dalla definizione semantica (tavole di verita' / modelli):**
  * E' computazionalmente **costoso** gia' per il calcolo proposizionale (cresce esponenzialmente con il numero di variabili).
  * E' **impossibile** per altre logiche piu' espressive (come la logica dei predicati, dove i modelli possono essere infiniti).
* **Con dimostrazioni sintattiche:** si usano manipolazioni simboliche delle formule. Per farlo in modo rigoroso occorre:
  1. Definire con precisione il concetto di dimostrazione.
  2. Identificare quali sono le assunzioni legittime (assiomi e regole).
  3. Discutere la **correttezza** e la **completezza** del sistema rispetto alla semantica.

---

## Sistemi di dimostrazioni (proof systems)

Fissato un insieme di formule $\Delta$ (ad esempio formule proposizionali, formule predicative, equazioni, ecc.), un **sistema di dimostrazioni** $\mathcal{R}$ su $\Delta$ e' un insieme di **regole di inferenza** e **assiomi**.

Una regola di inferenza generica $r$ si scrive nella forma:

$$\frac{P_1 \quad P_2 \quad \dots \quad P_m}{P} \; [r]$$

* **Premesse ($P_1, \dots, P_m$):** le formule sopra la linea orizzontale (con $m \ge 0$).
* **Conseguenza ($P$):** la formula sotto la linea orizzontale.
* **Come si legge:** *"Se ho gia' dimostrato $P_1, P_2, \dots, P_m$, allora posso dedurre $P$ applicando la regola $r$"*.

### Principio di sostituzione (esempio)

* (Principio di Sostituzione - $[PdS]$):
  $$\frac{Q \iff R}{P \iff P[R/Q]} \; [PdS]$$
  Se $Q$ e' equivalente a $R$ (premessa), allora $P$ e' equivalente alla formula ottenuta sostituendo $Q$ con $R$ in $P$ (conseguenza).
* **Assiomi ($m = 0$):** se il numero di premesse e' zero, la regola non dipende da nulla ed e' sempre valida. Si indica semplicemente scrivendo la formula $P$ (oppure $\frac{}{P}$) e rappresenta un **assioma** del sistema.

---

## Definizione formale di dimostrazione

Sia $\Gamma \subseteq \Delta$ un insieme di formule (le premesse o ipotesi) e $Q \in \Delta$ una singola formula (l'obiettivo).

Una **dimostrazione** in $\mathcal{R}$ di $Q$ da $\Gamma$ e' una sequenza finita di formule:

$$R_1, R_2, \dots, R_k$$

tale che l'ultima formula coincida con l'obiettivo ($R_k = Q$) e, per ogni passo $i \in \{1, \dots, k\}$, valga almeno una delle due condizioni seguenti:

1. **$R_i \in \Gamma$:** la formula e' una delle premesse iniziali (oppure e' un assioma del sistema $\mathcal{R}$).
2. **Derivazione tramite regola:** esiste una regola di inferenza $\frac{P_1, \dots, P_m}{P}$ in $\mathcal{R}$ tale che tutte le sue premesse compaiono gia' nei passi precedenti della sequenza ($\{P_1, \dots, P_m\} \subseteq \{R_1, \dots, R_{i-1}\}$) e la conseguenza e' proprio la formula attuale ($P = R_i$).

Quando esiste una tale sequenza, scriviamo:

$$\Gamma \vdash_{\mathcal{R}} Q$$

Che si legge: *"$Q$ e' dimostrabile da $\Gamma$ nel sistema $\mathcal{R}$"* (dove $\Gamma$ e' un insieme di formule e $Q$ e' una singola formula).

```mermaid
flowchart LR
    R1["R1 (in Gamma o assioma)"] --> R2["R2 (deriva da R1)"]
    R2 --> dots["..."]
    dots --> Rk["Rk = Q (formula dimostrata)"]
```

---

## Correttezza e completezza di un proof system

Per collegare il piano **sintattico** (dimostrabilita' $\vdash_{\mathcal{R}}$, basata su regole meccaniche) con il piano **semantico** (conseguenza logica $\models$, basata sul significato e sui modelli), si definiscono due proprieta' fondamentali di un proof system:

* **Conseguenza logica ($\Gamma \models P$):** $P$ e' conseguenza logica di $\Gamma$ se ogni modello che rende vere tutte le formule in $\Gamma$ rende vera anche $P$.
* **Correttezza:**
  $$\Gamma \vdash_{\mathcal{R}} P \implies \Gamma \models P$$
  *Significato intuitivo:* il sistema non dice bugie. Tutto cio' che riesco a dimostrare meccanicamente con le regole e' effettivamente vero dal punto di vista logico. E' una proprieta' **irrinunciabile**.
* **Completezza:**
  $$\Gamma \models P \implies \Gamma \vdash_{\mathcal{R}} P$$
  *Significato intuitivo:* il sistema e' abbastanza potente. Tutto cio' che e' vero dal punto di vista logico puo' essere effettivamente dimostrato usando le regole del sistema.
