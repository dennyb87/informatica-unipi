# Semantica della logica dei predicati

## Variabili libere, legate e campo d'azione

Per valutare il valore di verita' di una formula predicativa dobbiamo capire come vengono usate le variabili al suo interno.

* **Portata (o campo d'azione) di un quantificatore**: e' la sottoformula su cui agisce il quantificatore. Ad esempio, in $(\forall x. P)$ la portata di $\forall x$ e' $P$.
* **Variabile legata (o vincolata)**: un'occorrenza di una variabile $x$ si dice legata se si trova all'interno della portata di un quantificatore che la nomina ($\forall x$ o $\exists x$).
* **Variabile libera**: un'occorrenza di una variabile non legata da alcun quantificatore. Il suo valore non e' fissato dalla formula ma dipende dal contesto esterno (l'assegnamento).
* **Formula chiusa (o enunciato)**: una formula in cui ogni occorrenza di variabile e' legata. Solo le formule chiuse hanno un valore di verita' autonomo una volta fissata l'interpretazione.
* **Formula aperta**: una formula che contiene almeno una occorrenza di variabile libera.

### Esempi di analisi sintattica

Consideriamo alcune formule sull'insieme dei numeri naturali $\mathbb{N}$:

* $(\exists x. x \le 0)$: formula **chiusa**, **vera** sui naturali (esiste $x=0$).
* $(\forall x. x \le 0)$: formula **chiusa**, **falsa** sui naturali (esempio: $x=1$ non e' $\le 0$).
* $x \le 0$: formula **aperta** (e atomica), $x$ e' libera. Non possiamo dire se e' vera o falsa finche' non sappiamo quanto vale $x$.
* $(\forall x. x > 0) \Rightarrow (\exists y. y < x)$: formula **aperta**. La prima occorrenza di $x$ e' legata da $\forall x$, mentre la seconda occorrenza di $x$ (dentro $\exists y. y < x$) e' **libera** perche' si trova fuori dalla portata di $\forall x$. La variabile $y$ e' legata da $\exists y$.
* $(\forall x. x \le 0 \Rightarrow (\forall y. y \ge x))$: formula **chiusa**. Sia $x$ che $y$ rientrano nella portata dei rispettivi quantificatori.
* $(\forall x. (\exists y. x < y) \wedge y \ge 0)$: formula **aperta**, perche' la seconda occorrenza di $y$ e' fuori dalla portata di $\exists y$.
* $(\exists z. z + x)$: **non e' una formula ben formata** (e' un termine quantificato, manca un predicato che restituisca un valore di verita').
* $(6 \ge 3) \vee (42 < 5) \wedge (5 = 4)$: formula **chiusa**, ma sintatticamente **ambigua** per mancanza di parentesi tra $\vee$ e $\wedge$.

## Interpretazioni

Nel calcolo proposizionale un'interpretazione assegna semplicemente un valore booleano alle lettere proposizionali. Nella logica dei predicati, dato un alfabeto $\mathcal{A} = (\mathcal{C}, \mathcal{F}, \mathcal{P}, \mathcal{V})$, dobbiamo dare un significato concreto a costanti, funzioni e predicati.

Un'interpretazione $\mathcal{I} = (\mathcal{D}, \alpha)$ fissa:
1. Un **dominio** $\mathcal{D}$: un insieme non vuoto di oggetti di cui si parla.
2. Una funzione di **interpretazione** $\alpha$ che associa:
   * A ogni simbolo di costante $c \in \mathcal{C}$ un elemento del dominio: $\alpha_{\mathcal{C}}(c) \in \mathcal{D}$.
   * A ogni simbolo di funzione $f \in \mathcal{F}_n$ di arieta' $n$ una vera funzione matematica sul dominio: $\alpha_{\mathcal{F}}(f) : \mathcal{D}^n \rightarrow \mathcal{D}$.
   * A ogni simbolo di predicato proposizionale $P \in \mathcal{P}_0$ un valore booleano ($\text{true}$ o $\text{false}$).
   * A ogni simbolo di predicato $P \in \mathcal{P}_n$ (con $n > 0$) una relazione, ovvero un sottoinsieme delle $n$-uple del dominio per cui il predicato e' vero: $\alpha_{\mathcal{P}}(P) \subseteq \mathcal{D}^n$.

```mermaid
graph LR
    subgraph Sintassi ["Alfabeto A"]
        C["Costanti (C)"]
        F["Funzioni (F)"]
        P["Predicati (P)"]
    end

    subgraph Semantica ["Interpretazione I = (D, alpha)"]
        D["Elementi del dominio D"]
        DF["Funzioni su D^n -> D"]
        DP["Relazioni (sottoinsiemi di D^n)"]
    end

    C -->|"alpha_C"| D
    F -->|"alpha_F"| DF
    P -->|"alpha_P"| DP
```

### Esempio: interpretazione standard dei naturali

L'alfabeto dei naturali $\mathcal{A}_{\mathbb{N}}$ ha come interpretazione standard $\mathcal{I}_{\mathbb{N}} = (\mathbb{N}, \alpha^{\mathbb{N}})$ dove il dominio e' $\mathbb{N}$ e i simboli assumono il loro significato matematico usuale:

* $\alpha_{\mathcal{C}}^{\mathbb{N}}(5) = 5$ (l'identita' sui numeri).
* $\alpha_{\mathcal{F}}^{\mathbb{N}}(succ)(n) = n + 1$ e $\alpha_{\mathcal{F}}^{\mathbb{N}}(\_+\_)(n, m) = n + m$.
* $\alpha_{\mathcal{P}}^{\mathbb{N}}(primo) = \{n \in \mathbb{N} \mid n \text{ e' primo}\}$.
* $\alpha_{\mathcal{P}}^{\mathbb{N}}(\_\le\_) = \{(n, m) \in \mathbb{N}^2 \mid n \le m\}$.

## Assegnamenti

Mentre l'interpretazione da' significato ai simboli fissi dell'alfabeto, un **assegnamento** serve a dare un valore temporaneo alle variabili (utile soprattutto per le variabili libere e per valutare i quantificatori).

Dato un dominio $\mathcal{D}$, un assegnamento e' una funzione parziale $r : \mathcal{V} \rightarrow \mathcal{D}$ che associa variabili a elementi del dominio.

### Aggiornamento di un assegnamento

Per valutare i quantificatori abbiamo bisogno di modificare il valore di una singola variabile lasciando invariate tutte le altre. Dati $r$, una variabile $x \in \mathcal{V}$ e un elemento $d \in \mathcal{D}$, definiamo l'assegnamento aggiornato $r[x \mapsto d]$ come:

$$r[x \mapsto d](y) = \begin{cases} d & \text{se } y = x \\ r(y) & \text{altrimenti} \end{cases}$$

## Semantica dei termini

I termini rappresentano oggetti del dominio. Dati $\mathcal{I} = (\mathcal{D}, \alpha)$ e un assegnamento $r$, il valore di un termine $t$, indicato con $[\![t]\!]_{\mathcal{I}}^r \in \mathcal{D}$, e' definito per induzione strutturale:

1. **Variabile**: $[\![x]\!]_{\mathcal{I}}^r = r(x)$ per $x \in \mathcal{V}$.
2. **Costante**: $[\![c]\!]_{\mathcal{I}}^r = \alpha_{\mathcal{C}}(c)$ per $c \in \mathcal{C}$.
3. **Applicazione di funzione**: $[\![f(t_1, \dots, t_n)]\!]_{\mathcal{I}}^r = \alpha_{\mathcal{F}}(f)([\![t_1]\!]_{\mathcal{I}}^r, \dots, [\![t_n]\!]_{\mathcal{I}}^r)$.

### Esempio di valutazione di un termine

Nell'interpretazione standard dei naturali $\mathcal{I}_{\mathbb{N}}$, con $r(x) = 8$ e $r(y) = 3$:

$$
\begin{aligned}
[\![succ((y \times 4) / 5)]\!]_{\mathcal{I}_{\mathbb{N}}}^r &= \alpha_{\mathcal{F}}^{\mathbb{N}}(succ)([\![(y \times 4) / 5]\!]_{\mathcal{I}_{\mathbb{N}}}^r) \\
&= \alpha_{\mathcal{F}}^{\mathbb{N}}(succ)(([\![y]\!]_{\mathcal{I}_{\mathbb{N}}}^r \times [\![4]\!]_{\mathcal{I}_{\mathbb{N}}}^r) / [\![5]\!]_{\mathcal{I}_{\mathbb{N}}}^r) \\
&= \alpha_{\mathcal{F}}^{\mathbb{N}}(succ)((3 \times 4) / 5) \\
&= \alpha_{\mathcal{F}}^{\mathbb{N}}(succ)(2) = 2 + 1 = 3
\end{aligned}
$$

## Semantica delle formule

Le formule rappresentano affermazioni che possono essere vere ($t$) o false ($f$). Dati $\mathcal{I} = (\mathcal{D}, \alpha)$ e $r$, il valore di verita' $[\![P]\!]_{\mathcal{I}}^r \in \{t, f\}$ e' definito induttivamente:

1. **Costanti logiche**: $[\![T]\!]_{\mathcal{I}}^r = t$ e $[\![F]\!]_{\mathcal{I}}^r = f$.
2. **Predicato 0-ario**: $[\![A]\!]_{\mathcal{I}}^r = \alpha_{\mathcal{P}_0}(A)$ per $A \in \mathcal{P}_0$.
3. **Predicato $n$-ario**: per $A \in \mathcal{P}_n$ ($n > 0$):
   $$[\![A(t_1, \dots, t_n)]\!]_{\mathcal{I}}^r = \begin{cases} t & \text{se } ([\![t_1]\!]_{\mathcal{I}}^r, \dots, [\![t_n]\!]_{\mathcal{I}}^r) \in \alpha_{\mathcal{P}_n}(A) \\ f & \text{altrimenti} \end{cases}$$
4. **Parentesi**: $[\![(P)]\!]_{\mathcal{I}}^r = [\![P]\!]_{\mathcal{I}}^r$.
5. **Negazione**: $[\![\neg P]\!]_{\mathcal{I}}^r = \neg [\![P]\!]_{\mathcal{I}}^r$.
6. **Connettivi binari**: $[\![P \text{ op } Q]\!]_{\mathcal{I}}^r = [\![P]\!]_{\mathcal{I}}^r \text{ op } [\![Q]\!]_{\mathcal{I}}^r$ per $\text{op} \in \{\wedge, \vee, \Rightarrow, \Leftrightarrow\}$.
7. **Quantificatore universale**: $[\![(\forall x. P)]\!]_{\mathcal{I}}^r = t$ se e solo se $[\![P]\!]_{\mathcal{I}}^{r[x \mapsto d]} = t$ **per ogni** $d \in \mathcal{D}$.
8. **Quantificatore esistenziale**: $[\![(\exists x. P)]\!]_{\mathcal{I}}^r = t$ se e solo se $[\![P]\!]_{\mathcal{I}}^{r[x \mapsto d]} = t$ **per almeno un** $d \in \mathcal{D}$.

### Esempi di valutazione di formule

Se una formula e' chiusa, il risultato non dipende dall'assegnamento iniziale (si usa l'assegnamento vuoto $\emptyset$):

* **Formula senza quantificatori**:
  $$[\![pari(2) \Rightarrow primo(2)]\!]_{\mathcal{I}_{\mathbb{N}}}^{\emptyset} = (2 \in \alpha_{\mathcal{P}}^{\mathbb{N}}(pari)) \Rightarrow (2 \in \alpha_{\mathcal{P}}^{\mathbb{N}}(primo)) = t \Rightarrow t = t$$

* **Formula quantificata**:
  $$[\![(\forall x. (x \le 1))]\!]_{\mathcal{I}_{\mathbb{N}}}^{\emptyset} = t \iff [\![x \le 1]\!]_{\mathcal{I}_{\mathbb{N}}}^{[x \mapsto d]} = t \text{ per ogni } d \in \mathbb{N}$$
  Poiche' $d \le 1$ non vale per ogni naturale (ad esempio e' falso per $d = 2$), la formula ha valore $f$.

### Valutazione di formule quantificate sui naturali

Sia il dominio $\mathbb{N} = \{0, 1, 2, \dots\}$: 

* $(\forall x. (\exists y. x \le y))$: **Vera** ($t$). Per qualunque numero $x$ scelto, esiste sempre un numero $y$ maggiore o uguale ad esso (basta prendere $y = x$).
* $(\exists y. (\forall x. x \le y))$: **Falsa** ($f$). Non esiste un numero naturale $y$ che sia piu' grande di tutti i numeri naturali (non esiste un massimo in $\mathbb{N}$).
* $(\forall x. x \le 2x)$: **Vera** ($t$).
* $(\forall x. \neg(\exists y. x + y < x))$: **Vera** ($t$), nei naturali sommare un numero non fa mai diminuire il valore.
* $(\exists x. (\forall y. (\exists z. z = x \cdot y)))$: **Vera** ($t$), basta prendere $x = 0$ (e $z = 0$).
* $(\forall x. (\forall y. (\exists z. z = x \cdot y)))$: **Vera** ($t$), il prodotto di due naturali e' sempre un naturale.
* $(\exists x. (\exists n. (\forall z. x = z^n)))$: **Vera** ($t$), basta prendere $x = 1$ e $n = 0$ (poiche' $z^0 = 1$ per ogni $z$).
* $(\forall x. (\exists y. (\forall z. y = x + z)))$: **Falsa** ($f$), dato $x$, non esiste un unico $y$ uguale a $x + z$ al variare di $z$.

## Classificazione delle formule

In base al loro comportamento rispetto a tutte le possibili interpretazioni e assegnamenti, le formule della logica dei predicati si classificano in modo analogo al calcolo proposizionale:

* **Valida (o tautologia)** ($\models P$): e' vera in ogni interpretazione e per ogni assegnamento.
* **Soddisfacibile**: esiste almeno una interpretazione e un assegnamento che la rendono vera.
* **Non valida**: esiste almeno una interpretazione (detta **controesempio**) che la rende falsa.
* **Contraddizione (o insoddisfacibile)** ($\models \neg P$): e' falsa in ogni interpretazione e per ogni assegnamento.

## Formalizzazione: ordine dei quantificatori e unicita'

Tradurre frasi dal linguaggio naturale alla logica richiede molta attenzione all'ordine dei quantificatori e alla resa dell'unicita'.

### Scambio di quantificatori

Scambiare un quantificatore universale e uno esistenziale cambia radicalmente il significato della frase:

* *"Ogni persona ha un padre"*:
  $$(\forall x. (\exists y. padre(y, x)))$$
  > Per ogni persona $x$ ne esiste una $y$ che e' suo padre.
* *"Esiste una persona che e' il padre di ogni altra persona"*:
  $$(\exists y. (\forall x. padre(y, x)))$$
  > Esiste un unico individuo $y$ che e' il padre di tutti.

### Esprimere l'unicita'

Per dire che esiste **un solo** elemento con una certa proprieta', non basta usare $\exists$, perche' $\exists$ significa "ne esiste almeno uno". Bisogna aggiungere che, se ce n'e' un altro con la stessa proprieta', allora deve coincidere con il primo.

* *"Ogni persona felice ha un solo amico del cuore"*:
  * Tentativo errato: $(\forall x. (\exists y. (felice(x) \Rightarrow amiciDelCuore(x, y))))$ (non vieta di averne due o piu').
  * Formalizzazione corretta:
    $$(\forall x. (felice(x) \Rightarrow (\exists y. (amiciDelCuore(x, y) \wedge (\forall z. (amiciDelCuore(x, z) \Rightarrow y = z))))))$$

## Equivalenze e dimostrazioni per sostituzione

Anche nella logica dei predicati possiamo dimostrare che due formule sono equivalenti ($P \Leftrightarrow Q$ valida) applicando regole di sostituzione. Oltre alle leggi proposizionali (De Morgan, doppia negazione, distributivita'), valgono le seguenti leggi per i quantificatori:

* **Commutativita' di quantificatori omogenei**:
  $$(\exists x. (\exists y. P)) \Leftrightarrow (\exists y. (\exists x. P))$$
  $$(\forall x. (\forall y. P)) \Leftrightarrow (\forall y. (\forall x. P))$$
* **Distributivita' parziale**:
  $$(\exists x. (P \vee Q)) \Leftrightarrow ((\exists x. P) \vee (\exists x. Q))$$
  $$(\forall x. (P \wedge Q)) \Leftrightarrow ((\forall x. P) \wedge (\forall x. Q))$$
* **Leggi di De Morgan per i quantificatori**:
  $$\neg(\exists x. P) \Leftrightarrow (\forall x. \neg P)$$
  $$\neg(\forall x. P) \Leftrightarrow (\exists x. \neg P)$$
  *(Intuizione: dire "non tutti hanno una macchina" equivale a dire "qualcuno non ha una macchina").*

> **Attenzione**: $\forall$ **non** distribuisce su $\vee$, e $\exists$ **non** distribuisce su $\wedge$. Ad esempio, $(\forall x. (pari(x) \vee dispari(x)))$ e' vera sui naturali, mentre $((\forall x. pari(x)) \vee (\forall x. dispari(x)))$ e' falsa (questo costituisce un controesempio).

### Esempio di dimostrazione per sostituzione

Dimostriamo la distributivita' di $\forall$ su $\wedge$ usando quella di $\exists$ su $\vee$:

$$
\begin{aligned}
(\forall x. (P \wedge Q)) &\Leftrightarrow \neg\neg(\forall x. (P \wedge Q)) && \text{(doppia negazione)} \\
&\Leftrightarrow \neg(\exists x. \neg(P \wedge Q)) && \text{(De Morgan per } \forall\text{)} \\
&\Leftrightarrow \neg(\exists x. (\neg P \vee \neg Q)) && \text{(De Morgan proposizionale)} \\
&\Leftrightarrow \neg((\exists x. \neg P) \vee (\exists x. \neg Q)) && \text{(distributivita' di } \exists \text{ su } \vee\text{)} \\
&\Leftrightarrow \neg(\neg(\forall x. P) \vee \neg(\forall x. Q)) && \text{(De Morgan per } \exists\text{, due volte)} \\
&\Leftrightarrow \neg\neg((\forall x. P) \wedge (\forall x. Q)) && \text{(De Morgan proposizionale)} \\
&\Leftrightarrow ((\forall x. P) \wedge (\forall x. Q)) && \text{(doppia negazione)}
\end{aligned}
$$

## Applicazione: relazioni tra insiemi

Possiamo formalizzare le relazioni insiemistiche tramite formule predicative e usare le equivalenze logiche per dimostrare proprieta' sugli insiemi.

* **Sottoinsieme**: $A \subseteq B \Leftrightarrow (\forall x. (x \in A \Rightarrow x \in B))$
* **Diversita'**: $A \neq B \Leftrightarrow (\exists x. ((x \in A \wedge x \notin B) \vee (x \notin A \wedge x \in B)))$
* **Sottoinsieme proprio**: $A \subset B \Leftrightarrow (A \subseteq B \wedge A \neq B)$

### Dimostrazione della caratterizzazione di sottoinsieme proprio

Vogliamo dimostrare che per provare $A \subset B$ basta mostrare che ogni elemento di $A$ sta in $B$ e che esiste almeno un elemento di $B$ che non sta in $A$:

$$(((\forall x. (x \in A \Rightarrow x \in B)) \wedge (\exists x. (x \notin A \wedge x \in B))) \Leftrightarrow A \subset B)$$

Partendo dalla definizione di $A \subset B$:

$$
\begin{aligned}
A \subset B &\Leftrightarrow ((\forall x. (x \in A \Rightarrow x \in B)) \wedge (\exists x. ((x \in A \wedge x \notin B) \vee (x \notin A \wedge x \in B)))) \\
&\Leftrightarrow ((\forall x. (x \in A \Rightarrow x \in B)) \wedge ((\exists x. (x \in A \wedge x \notin B)) \vee (\exists x. (x \notin A \wedge x \in B)))) && \text{(distr. } \exists \text{ su } \vee\text{)} \\
&\Leftrightarrow (((\forall x. (x \in A \Rightarrow x \in B)) \wedge (\exists x. (x \in A \wedge x \notin B))) \vee ((\forall x. (x \in A \Rightarrow x \in B)) \wedge (\exists x. (x \notin A \wedge x \in B)))) && \text{(distr. } \wedge \text{ su } \vee\text{)} \\
&\Leftrightarrow (((\forall x. (x \in A \Rightarrow x \in B)) \wedge \neg(\forall x. \neg(x \in A \wedge x \notin B))) \vee ((\forall x. (x \in A \Rightarrow x \in B)) \wedge (\exists x. (x \notin A \wedge x \in B)))) && \text{(doppia neg. e De Morgan)} \\
&\Leftrightarrow (((\forall x. (x \in A \Rightarrow x \in B)) \wedge \neg(\forall x. (x \in A \Rightarrow x \in B))) \vee ((\forall x. (x \in A \Rightarrow x \in B)) \wedge (\exists x. (x \notin A \wedge x \in B)))) && \text{(elim. implicazione)} \\
&\Leftrightarrow (F \vee ((\forall x. (x \in A \Rightarrow x \in B)) \wedge (\exists x. (x \notin A \wedge x \in B)))) && \text{(contraddizione)} \\
&\Leftrightarrow ((\forall x. (x \in A \Rightarrow x \in B)) \wedge (\exists x. (x \notin A \wedge x \in B))) && \text{(unita')}
\end{aligned}
$$

### Negazione di sottoinsieme proprio ($A \not\subset B$)

Applicando le leggi di De Morgan al risultato precedente, scopriamo cosa serve per dimostrare che $A$ **non** e' un sottoinsieme proprio di $B$:

$$
\begin{aligned}
\neg(A \subset B) &\Leftrightarrow \neg((\forall x. (x \in A \Rightarrow x \in B)) \wedge (\exists x. (x \notin A \wedge x \in B))) \\
&\Leftrightarrow \neg(\forall x. (x \in A \Rightarrow x \in B)) \vee \neg(\exists x. (x \notin A \wedge x \in B)) && \text{(De Morgan per } \wedge\text{)} \\
&\Leftrightarrow (\exists x. \neg(x \in A \Rightarrow x \in B)) \vee (\forall x. \neg(x \notin A \wedge x \in B)) && \text{(De Morgan per } \forall \text{ e } \exists\text{)} \\
&\Leftrightarrow (\exists x. (x \in A \wedge x \notin B)) \vee (\forall x. (x \in B \Rightarrow x \in A)) && \text{(De Morgan e impl.)}
\end{aligned}
$$

In parole semplici: per dimostrare che $A \not\subset B$ basta mostrare che c'e' un elemento di $A$ che non appartiene a $B$ ($A \not\subseteq B$), oppure che $B$ e' contenuto in $A$ ($B \subseteq A$, includendo il caso $A = B$).