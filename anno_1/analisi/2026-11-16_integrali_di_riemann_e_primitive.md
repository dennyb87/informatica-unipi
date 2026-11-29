## Suddivisione di un intervallo

**Definizione:** Una suddivisione di un intervallo $[a, b]$ e' un insieme finito di punti $x_j$ ordinati come:  

$$a = x_0 < x_1 < x_2 < \dots < x_n = b$$  

**Osservazione:** La somma delle ampiezze di tutti i sotto-intervalli restituisce l'ampiezza totale dell'intervallo $[a, b]$:  

$$\sum_{j=1}^n (x_j - x_{j-1}) = b - a$$  

## Somme inferiori e superiori

**Definizione:** Data una funzione $f: [a, b] \to \mathbb{R}$ **limitata** (ipotesi fondamentale affinche' estremo inferiore e superiore siano finiti) e una suddivisione $A = \{x_0, x_1, \dots, x_n\}$:

* Si dice **somma inferiore** di $f$ relativa ad $A$ la quantita':  

$$s'(f, A) = \sum_{j=1}^n \left( \inf_{x \in [x_{j-1}, x_j]} f(x) \right) (x_j - x_{j-1})$$  

* Si dice **somma superiore** di $f$ relativa ad $A$ la quantita':  

$$s''(f, A) = \sum_{j=1}^n \left( \sup_{x \in [x_{j-1}, x_j]} f(x) \right) (x_j - x_{j-1})$$  

> **Nota:** Geometricamente, se $f(x) \ge 0$, $s'(f, A)$ rappresenta l'area dei rettangoli inscritti sotto il grafico della funzione (approssimazione per difetto), mentre $s''(f, A)$ rappresenta l'area dei rettangoli circoscritti (approssimazione per eccesso).

**Definizione:** Considerando tutte le possibili suddivisioni $A$ dell'intervallo $[a, b]$, definiamo:

* **Somma inferiore di $f$:**  

$$s'(f) = \sup \{ s'(f, A) : A \text{ suddivisione di } [a, b] \}$$  

* **Somma superiore di $f$:**  

$$s''(f) = \inf \{ s''(f, A) : A \text{ suddivisione di } [a, b] \}$$  

<img src="./assets/riemann-sup-inf.jpg" width="480px" />  

---

# Integrale di Riemann

**Definizione:** Se $s'(f) = s''(f)$, allora $f$ si dice **integrabile secondo Riemann** su $[a, b]$. Il valore comune $s'(f) = s''(f)$ si dice **integrale di $f$** su $[a, b]$ e si scrive:  

$$\int_a^b f(x) \, dx = s'(f) = s''(f)$$  

> **Intuizione:** L'integrale puo' essere pensato come una somma infinita di rettangoli infinitesimi $\sum f(x_j) \cdot \Delta x_j$.

**Osservazioni importanti:**
* Non serve che sia $f(x) \ge 0$. Se $f(x) < 0$ su $[a, b]$, allora $\int_a^b f(x) \, dx \le 0$ (l'integrale calcola un'area con segno).
* **Non si richiede la continuita'** della funzione per essere integrabile (ad esempio, una funzione a gradini con salti finiti e' integrabile).

## Condizioni di integrabilita' e funzioni generalmente continue

```mermaid
flowchart TD
    A["f: [a, b] -> R"] --> B{"f e' continua?"}
    B -- "Si" --> C["f e' integrabile secondo Riemann"]
    B -- "No" --> D{"f e' generalmente continua? (limitata + max un numero finito di discontinuita')"}
    D -- "Si" --> C
    D -- "No" --> E["Non e' garantita l'integrabilita'"]
```

## Teorema - Funzioni generalmente continue

Se $f: [a, b] \to \mathbb{R}$ e' **continua**, allora e' integrabile secondo Riemann.

**Definizione:** Una funzione $f: [a, b] \to \mathbb{R}$ si dice **generalmente continua** se e' **limitata** e ha al massimo un **numero finito di punti di discontinuita'**.

**Esempi:**

1. Consideriamo la funzione definita su un intervallo contenente lo $0$:  

$$f(x) = \begin{cases} \frac{1}{x} & \text{se } x \neq 0 \\ 0 & \text{se } x = 0 \end{cases}$$  

Questa funzione **non e' generalmente continua** perche' vicino a $0$ esplode a $\pm \infty$, quindi **non e' limitata**.

2. Consideriamo la funzione:  

$$f(x) = \begin{cases} \sin\left(\frac{1}{x}\right) & \text{se } x \neq 0 \\ 0 & \text{se } x = 0 \end{cases}$$  

Nonostante oscilli infinitamente vicino a $0$, resta compresa tra $-1$ e $1$ (e' limitata) e ha un solo punto di discontinuita' in $x = 0$. Quindi **e' generalmente continua**.

**Teorema:** Se $f: [a, b] \to \mathbb{R}$ e' **generalmente continua**, allora e' integrabile secondo Riemann.

**Controesempio (Funzione di Dirichlet):**  

$$f(x) = \begin{cases} 1 & \text{se } x \in \mathbb{Q} \\ 0 & \text{se } x \notin \mathbb{Q} \end{cases} \quad \text{con } f: [0, 1] \to \mathbb{R}$$  

In ogni sotto-intervallo cadono sia numeri razionali che irrazionali, quindi ci sono **infiniti punti di discontinuita'**. Di conseguenza:
* $s'(f) = 0$
* $s''(f) = 1$

Poiche' $s'(f) \neq s''(f)$, la funzione **non e' integrabile** secondo Riemann.

## Proprieta' dell'integrale

**Teorema:** Siano $f, g$ integrabili su $[a, b]$ e $k \in \mathbb{R}$. Allora $f + g$, $k \cdot f$ e $|f|$ sono integrabili e valgono le seguenti proprieta':

1. **Additivita' rispetto alla funzione:**  

$$\int_a^b (f + g)(x) \, dx = \int_a^b f(x) \, dx + \int_a^b g(x) \, dx$$  

2. **Omogeneita' (costante moltiplicativa):**  

$$\int_a^b k \cdot f(x) \, dx = k \int_a^b f(x) \, dx$$  

3. **Monotonia:** Se $f(x) \le g(x) \quad \forall x \in [a, b]$, allora:  

$$\int_a^b f(x) \, dx \le \int_a^b g(x) \, dx$$  

4. **Disuguaglianza triangolare:**  

$$\left| \int_a^b f(x) \, dx \right| \le \int_a^b |f(x)| \, dx$$  

5. **Additivita' rispetto all'intervallo:** Se $a < c < b$:  

$$\int_a^b f(x) \, dx = \int_a^c f(x) \, dx + \int_c^b f(x) \, dx$$  

> **Nota:** questa formula continua ad avere senso anche se l'ordine dei punti e' diverso, ad esempio con $a < b < c$

**Osservazione (funzione costante):** Se $f(x) = k$ (costante) su $[a, b]$, l'integrale corrisponde all'area del rettangolo di base $(b - a)$ e altezza $k$:  

$$\int_a^b k \, dx = k(b - a)$$  

## Media integrale e teorema della media

**Definizione:** Se $f: [a, b] \to \mathbb{R}$ e' integrabile, si dice **media integrale** di $f$ su $[a, b]$ la quantita':  

$$m = \frac{1}{b - a} \int_a^b f(x) \, dx$$  

*Significato geometrico:* Rappresenta l'**altezza media** della funzione su $[a, b]$, ovvero l'altezza del rettangolo di base $(b - a)$ che ha la stessa area sottesa dal grafico di $f$ (compensa le parti di grafico che stanno sopra $m$ con quelle che stanno sotto).

**Teorema della media integrale:** Sia $f: [a, b] \to \mathbb{R}$ integrabile. Allora:  

$$\inf_{x \in [a, b]} f(x) \le \frac{1}{b - a} \int_a^b f(x) \, dx \le \sup_{x \in [a, b]} f(x)$$  

Se inoltre $f$ e' **continua**, allora esiste almeno un punto $z \in [a, b]$ tale che:  

$$f(z) = \frac{1}{b - a} \int_a^b f(x) \, dx$$  

**Dimostrazione:**
Per definizione di estremo inferiore e superiore, per ogni $x \in [a, b]$ vale:  

$$\inf(f) \le f(x) \le \sup(f)$$  

Integrando tutti i membri su $[a, b]$ (per la proprieta' di monotonia):  

$$\int_a^b \inf(f) \, dx \le \int_a^b f(x) \, dx \le \int_a^b \sup(f) \, dx$$  

Poiche' $\inf(f)$ e $\sup(f)$ sono costanti:  

$$\inf(f)(b - a) \le \int_a^b f(x) \, dx \le \sup(f)(b - a)$$  

Dividendo tutto per $(b - a) > 0$:  

$$\inf(f) \le \frac{1}{b - a} \int_a^b f(x) \, dx \le \sup(f)$$  

Se $f$ e' anche continua su $[a, b]$, per il **teorema dei valori intermedi** essa assume tutti i valori compresi tra il suo minimo e il suo massimo. Poiche' la media integrale e' compresa tra questi due valori, esiste $z \in [a, b]$ tale che $f(z) = \frac{1}{b - a} \int_a^b f(x) \, dx$

## Convenzioni sugli estremi di integrazione

**Definizione:**
* Se $b < a$, definiamo l'integrale scambiando gli estremi e cambiando il segno:  

$$\int_a^b f(x) \, dx = - \int_b^a f(x) \, dx$$  

*(Esempio: $\int_7^4 f(x) \, dx = - \int_4^7 f(x) \, dx$)*

* Se gli estremi coincidono ($b = a$):  

$$\int_a^a f(x) \, dx = 0$$  

**Osservazione:** Con questa definizione, la formula della media integrale continua ad avere senso anche quando $b < a$, perche' i due segni meno si annullano:  

$$\frac{1}{b - a} \int_a^b f(x) \, dx = \frac{1}{-(a - b)} \left( - \int_b^a f(x) \, dx \right) = \frac{1}{a - b} \int_b^a f(x) \, dx$$  

## Primitive e integrale indefinito

**Definizione:** Sia $I \subseteq \mathbb{R}$ un intervallo e $f: I \to \mathbb{R}$ una funzione. Una funzione $F: I \to \mathbb{R}$ si dice **primitiva** di $f$ se $F$ e' derivabile su $I$ e:  

$$F'(x) = f(x) \quad \forall x \in I$$  

**Esempio:** Se $f(x) = 2x$, una sua primitiva e' $F(x) = x^2$ perche' $F'(x) = 2x = f(x)$. Anche $G(x) = x^2 + 3$ e' una primitiva. In generale, se $F$ e' una primitiva di $f$, allora $G = F + k$ (con $k \in \mathbb{R}$) e' ancora una primitiva.

> **Osservazione:** *"Le primitive di $f$ su un intervallo differiscono per una costante additiva."*

**Dimostrazione:**
Siano $G$ e $F$ due primitive di $f$ sullo stesso intervallo $I$. Calcoliamo la derivata della loro differenza:  

$$(G - F)' = G' - F' = f - f = 0$$  

Dato che $G$ e $F$ sono definite su un **intervallo** e la derivata della loro differenza e' identicamente nulla, per un corollario del teorema di Lagrange si ha che $G - F = k$ (costante), quindi $G = F + k$


## Integrale indefinito  

Si dice **integrale indefinito** di $f$ l'insieme di tutte le primitive di $f$ e si indica con il simbolo di integrale senza estremi:  

$$\int f(x) \, dx = \{ F : F' = f \}$$  

> **Nota:** L'integrale indefinito non e' un numero, ma una **famiglia infinita di funzioni**! Ad esempio, formalmente $\int 2x \, dx = \{ x^2 + k \mid k \in \mathbb{R} \}$, che per comodita' si scrive in modo piu' conciso come $\int 2x \, dx = x^2 + k$.

## Tabella degli integrali immediati

| Funzione | Integrale indefinito | Condizioni / Note |
| :--- | :--- | :--- |
| $2x$ | $\int 2x \, dx = x^2 + k$ | $k \in \mathbb{R}$ |
| $e^x$ | $\int e^x \, dx = e^x + k$ | $k \in \mathbb{R}$ |
| $\cos x$ | $\int \cos x \, dx = \sin x + k$ | $k \in \mathbb{R}$ |
| $\sin x$ | $\int \sin x \, dx = -\cos x + k$ | $k \in \mathbb{R}$ |
| $x^n$ | $\int x^n \, dx = \frac{x^{n+1}}{n+1} + k$ | $n \neq -1, \; k \in \mathbb{R}$ |
| $x^{-1} = \frac{1}{x}$ | $\int \frac{1}{x} \, dx = \log \|x\| + k$ | $x \neq 0, \; k \in \mathbb{R}$ |