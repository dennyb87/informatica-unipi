## Espressivita' del calcolo proposizionale

Nel calcolo proposizionale la maggior parte dei problemi puo' essere risolta dimostrando tautologie, poiche' e' possibile "internalizzare" i concetti semantici a livello sintattico:

* **Equivalenza logica:** $P \equiv Q$ se e solo se $P \Leftrightarrow Q$ e' una tautologia.
* **Conseguenza logica:** $\Gamma \models Q$ se e solo se $(P_1 \land \dots \land P_n) \Rightarrow Q$ e' una tautologia, dove $\Gamma = \{P_1, \dots, P_n\}$ rappresenta l'insieme delle ipotesi.

Per verificare la correttezza di un'inferenza in linguaggio naturale, si formalizzano le premesse e la conclusione in formule proposizionali e si verifica se l'implicazione risultante e' sempre vera (una tautologia).

### Esempi di inferenze in linguaggio naturale

**Esempio 1 (Inferenza corretta):**
> *"Studio oggi oppure domani, ma domani non studio, quindi studio oggi"*

Formalizziamo usando $SO$ ("studio oggi") e $SD$ ("studio domani"):  
$$((SO \lor SD) \land \neg SD) \Rightarrow SO$$  

Possiamo dimostrare che e' una tautologia tramite equivalenze logiche (in due modi equivalenti):

* *Metodo 1 (Modus Ponens):*  
  $$((SO \lor SD) \land \neg SD) \Rightarrow SO \equiv ((\neg(\neg SD) \lor SO) \land \neg SD) \Rightarrow SO \equiv ((\neg SD \Rightarrow SO) \land \neg SD) \Rightarrow SO$$  
  Questa forma corrisponde esattamente allo schema del Modus Ponens $((P \Rightarrow Q) \land P) \Rightarrow Q$, che e' una tautologia.

* *Metodo 2 (Passaggi algebrici):*  
  $$((SO \lor SD) \land \neg SD) \Rightarrow SO \equiv \neg((SO \lor SD) \land \neg SD) \lor SO \equiv (\neg(SO \lor SD) \lor \neg(\neg SD)) \lor SO \equiv (\neg SO \land \neg SD) \lor SD \lor SO \equiv T$$  
  (Applicando eliminazione di $\Rightarrow$, De Morgan, doppia negazione e terzo escluso su $\neg SO \lor SO$).

**Esempio 2 (Inferenza scorretta):**
> *"Se studio oggi allora domani non studio, ma oggi non studio, quindi domani studiero'"*

Formalizzazione:  
$$((SO \Rightarrow \neg SD) \land \neg SO) \Rightarrow SD$$  

Questa formula **non** e' una tautologia. Basta trovare un'interpretazione (un controesempio) che la renda falsa: assegnando $SO \mapsto F$ e $SD \mapsto F$, le ipotesi $(F \Rightarrow T) \land T$ risultano vere ($T$), mentre la tesi $SD$ risulta falsa ($F$), rendendo l'intera implicazione falsa ($T \Rightarrow F \equiv F$).

---

## Proof system per il calcolo proposizionale

Un sistema di dimostrazioni (*proof system*) $\mathcal{S}_\Leftrightarrow$ sull'insieme delle equivalenze proposizionali $Prop_\Leftrightarrow = \{P \Leftrightarrow Q \mid P, Q \in Prop\}$ e' definito da un insieme di assiomi (le leggi logiche note) e da due regole di inferenza proprie:

* **Principio di sostituzione [PDS]:** permette di sostituire una sottoformula $Q$ con una formula equivalente $R$ all'interno di una formula piu' grande $P$.  
  $$\frac{Q \Leftrightarrow R}{P \Leftrightarrow P[^R/_Q]} \text{ [PDS]}$$  

* **Transitivita' [TR]:** permette di concatenare due equivalenze.  
  $$\frac{P \Leftrightarrow Q \quad Q \Leftrightarrow R}{P \Leftrightarrow R} \text{ [TR]}$$  

### Correttezza di $\mathcal{S}_\Leftrightarrow$

Il sistema $\mathcal{S}_\Leftrightarrow$ e' **corretto**: per ogni insieme di premesse $\Gamma \subseteq Prop_\Leftrightarrow$ e per ogni formula $P \Leftrightarrow Q \in Prop_\Leftrightarrow$, se esiste una dimostrazione sintattica ($\Gamma \vdash_{\mathcal{S}_\Leftrightarrow} P \Leftrightarrow Q$), allora vale anche la conseguenza semantica ($\Gamma \models P \Leftrightarrow Q$).

La correttezza di un proof system si dimostra per **induzione sulla lunghezza delle dimostrazioni** (ovvero sul numero di passi/formule derivati a partire dalle premesse in $\Gamma$).

### Esempio di dimostrazione formale completa

Vogliamo dimostrare la legge del complemento $P \lor (\neg P \land Q) \Leftrightarrow P \lor Q$ esplicitando ogni singolo passo secondo le regole di $\mathcal{S}_\Leftrightarrow$:

1. $P \lor (\neg P \land Q) \Leftrightarrow (P \lor \neg P) \land (P \lor Q)$ — *([PDS], distributivita')*
2. $(P \lor \neg P) \land (P \lor Q) \Leftrightarrow T \land (P \lor Q)$ — *([PDS], terzo escluso)*
3. $P \lor (\neg P \land Q) \Leftrightarrow T \land (P \lor Q)$ — *([TR], passi 1 e 2)*
4. $T \land (P \lor Q) \Leftrightarrow (P \lor Q) \land T$ — *([PDS], commutativita')*
5. $P \lor (\neg P \land Q) \Leftrightarrow (P \lor Q) \land T$ — *([TR], passi 3 e 4)*
6. $(P \lor Q) \land T \Leftrightarrow P \lor Q$ — *([PDS], unita')*
7. $P \lor (\neg P \land Q) \Leftrightarrow P \lor Q$ — *([TR], passi 5 e 6)*

---

## Tecniche di dimostrazione

Per dimostrare un teorema nella forma $Ipotesi \models Tesi$, si possono adottare diverse strategie logiche:

* **Dimostrazione diretta:** si dimostra direttamente che l'implicazione $Ipotesi \Rightarrow Tesi$ e' una tautologia.
* **Dimostrazione con ipotesi non tautologiche:** si dimostra la $Tesi$ assumendo le $Ipotesi$ come vere e usandole per giustificare i passaggi intermedi. Completata la derivazione, si ottiene $Ipotesi \vdash Tesi$ e si conclude $Ipotesi \models Tesi$ grazie alla correttezza del sistema.
* **Dimostrazione per assurdo:** si assume che le $Ipotesi$ siano vere e contemporaneamente la $Tesi$ sia falsa, mostrando che cio' porta a una contraddizione ($F$). Formalmente, la tecnica si basa sull'equivalenza:  
  $$(Ipotesi \Rightarrow Tesi) \Leftrightarrow ((Ipotesi \land \neg Tesi) \Leftrightarrow F)$$  
  *Verifica della correttezza della tecnica:*  
  $$(Ipotesi \land \neg Tesi) \Leftrightarrow F \equiv ((Ipotesi \land \neg Tesi) \land F) \lor (\neg(Ipotesi \land \neg Tesi) \land \neg F) \equiv F \lor \neg(Ipotesi \land \neg Tesi) \equiv \neg Ipotesi \lor Tesi \equiv Ipotesi \Rightarrow Tesi$$  
* **Dimostrazione per contrapposizione:** per dimostrare $Ipotesi \models Tesi$, si dimostra che se la $Tesi$ e' falsa allora anche le $Ipotesi$ devono essere false. Si basa sulla legge della contronominale:  
  $$(Ipotesi \Rightarrow Tesi) \Leftrightarrow (\neg Tesi \Rightarrow \neg Ipotesi)$$  

---

## Logica dei predicati (*o logica del primo ordine*)

Il calcolo proposizionale non e' sufficiente per esprimere ragionamenti che coinvolgono singoli oggetti, le loro proprieta' o le relazioni tra di essi (ad esempio: *"Se Anna e' la mamma di Bruno e Bruno ha figli, allora Anna e' nonna"*). Inoltre, non permette di trattare insiemi infiniti come i numeri naturali $\mathbb{N}$.

La **logica dei predicati** (o logica del primo ordine) estende il calcolo proposizionale introducendo elementi di un dominio, funzioni, predicati e quantificatori.

```mermaid
flowchart LR
    subgraph Sintassi ["Sintassi (Alfabeto A)"]
        C["Costanti C"]
        F["Funzioni F"]
        P["Predicati P"]
        V["Variabili V"]
    end
    subgraph Semantica ["Semantica (Interpretazione I)"]
        D["Dominio D (es. N)"]
        Bool["Valori di verita' Bool = {T, F}"]
    end
    Sintassi -->|"I (mappa simboli)"| D
    P -->|"I (valuta enunciati)"| Bool
```

### Quantificatori e variabili

Le variabili ($x, y, z, \dots$) rappresentano generici elementi del dominio di riferimento. I quantificatori permettono di esprimere proprieta' su tali elementi:

* **Quantificazione universale ($\forall x . P$):** 
  > si legge "per ogni $x$ vale $P$". Esprime che la proprieta' $P$ e' vera per tutti gli elementi del dominio, eg. "Tutti gli uomini sono mortali": $\forall x . mortale(x)$.
* **Quantificazione esistenziale ($\exists x . P$):**
  > si legge "esiste almeno un $x$ tale che $P$ vale". Esprime che c'e' almeno un elemento nel dominio che soddisfa $P$, eg. "Qualcuno e' piu' alto di suo padre": $\exists z . altezza(z) > altezza(padre(z))$

### Alfabeto del primo ordine

Un alfabeto del primo ordine e' una quadrupla $\mathcal{A} = (\mathcal{C}, \mathcal{F}, \mathcal{P}, \mathcal{V})$ dove:

1. $\mathcal{C}$ e' l'insieme dei **simboli di costante** (rappresentano elementi specifici, entita' sintattiche che l'interpretazione assocera' a elementi del dominio).
2. $\mathcal{F} = \lbrace \mathcal{F}_n \rbrace _{n \in \mathbb{N}^+}$ e' una famiglia di insiemi di **simboli di funzione** di arieta' $n \ge 1$ (prendono $n$ argomenti e restituiscono un elemento del dominio).
3. $\mathcal{P} = \lbrace \mathcal{P}_n \rbrace _{n \in \mathbb{N}}$ e' una famiglia di insiemi di **simboli di predicato** di arieta' $n \ge 0$ (prendono $n$ argomenti e restituiscono un valore di verita' in $Bool$).
4. $\mathcal{V}$ e' l'insieme delle **variabili**.

**Esempio (Alfabeto dei naturali $\mathcal{A}_\mathbb{N}$):**
* Costanti: $\mathcal{C}_\mathbb{N} = \lbrace 0, 1, 2, \dots\rbrace$ (simboli sintattici che corrispondono ai numeri).
* Funzioni: $\mathcal{F}_\mathbb{N} = \lbrace succ(\cdot), +, \times, \dots\rbrace$.
* Predicati: $\mathcal{P}_\mathbb{N} = \lbrace =, \le,\gt, primo(\cdot), pari(\cdot), \dots\rbrace$.
* Variabili: $\mathcal{V}_\mathbb{N} = \lbrace x, y, n, m, \dots\rbrace$.

### Sintassi della logica dei predicati

La grammatica della logica dei predicati distingue tra **termini** (che denotano oggetti del dominio) e **formule** (che denotano affermazioni vere o false):

$$\begin{aligned}
\langle Term \rangle &::= \langle Var \rangle \mid \langle Const \rangle \mid \langle Fide_n \rangle(\langle Term \rangle, \dots, \langle Term \rangle) \quad (n \in \mathbb{N}^+) \\
\langle Atom \rangle &::= T \mid F \mid (\langle Pred \rangle) \mid \langle Pide_0 \rangle \mid \langle Pide_n \rangle(\langle Term \rangle, \dots, \langle Term \rangle) \quad (n \in \mathbb{N}^+) \\
\langle Pred \rangle &::= \langle Atom \rangle \mid \neg \langle Atom \rangle \mid \langle Pred \rangle \langle OpB \rangle \langle Pred \rangle \mid (\forall \langle Var \rangle . \langle Pred \rangle) \mid (\exists \langle Var \rangle . \langle Pred \rangle)
\end{aligned}$$

> **Nota sintattica:** Un predicato di arieta' zero $\langle Pide_0 \rangle$ equivale a $\langle Pide_0 \rangle() \in Bool$ (cioe' una semplice proposizione). Per comodita' (*syntactic sugar*) si scrive senza parentesi tonde.

**Esempi sui naturali:**
* *Termini:* $5$, $x$, $x + 5$, $succ(succ(4 + 5))$
* *Formule atomiche:* $primo(x)$, $pari(y + 1)$, $y \% 2 = 0$
* *Predicati:* $(\forall x . \neg primo(x) \Leftrightarrow (\exists y . \neg(y = 1 \lor y = x) \land (x \% y = 0)))$

### Quantificazione ristretta

Quando si formalizzano frasi in linguaggio naturale restringendo il campo a un sottoinsieme del dominio, e' fondamentale abbinare correttamente il quantificatore al connettivo logico:

* **Il quantificatore universale ($\forall$) usa l'implicazione ($\Rightarrow$):**
  > *"Tutti i numeri naturali dispari sono maggiori di zero"*  $\longrightarrow \forall x . (dispari(x) \Rightarrow x > 0)$  
  *(Se usassimo $\land$, staremmo affermando falsamente che tutti i numeri naturali sono dispari).*

* **Il quantificatore esistenziale ($\exists$) usa la congiunzione ($\land$):**
  > *"Esiste un numero naturale dispari che e' minore o uguale a zero"* $\longrightarrow \exists x . (dispari(x) \land x \le 0)$
  *(Nota: questa formula e' falsa su $\mathbb{N}$, come deve essere. Se usassimo erroneamente l'implicazione $\exists x . (dispari(x) \Rightarrow x \le 0)$, la formula diventerebbe vera scegliendo un numero pari come $x=2$, poiche' l'antecedente $dispari(2)$ sarebbe falso e renderebbe vera l'implicazione!)*