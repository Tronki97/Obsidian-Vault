Definizione di DPDA
?
il DPDA (deterministic push-down Automata) è un particolare tipo di PDA, ovvero una 7-upla $N=(\Sigma, Q, \Gamma, \delta, q_{0}, \bot, F)$, con:
$\Sigma$ alfabeto di input; $Q$ insieme degli stati, $\Gamma$ alfabeto di simboli sulla pila, $\delta$ è la funzione di transizione del tipo: $\Sigma \times Q \times \Gamma \to P(Q \times \Gamma^{*})$; $q_{0}$ è lo stato iniziale, $\bot$ è il simbolo iniziale sulla pila, $F$ è l'insieme degli stati finali. Per essere definito come deterministico serve che: $\forall q \in Q, \forall z\in \Gamma, \forall a \in \Sigma$: $\delta(q,\epsilon, z)\ne \emptyset \implies \delta(q,a,z)=\emptyset$ inoltre: $|\delta(q,a,z)|\le 1$


I DFA possono essere visti come PDA?
?
Possono essere visti come PDA che non fanno uso della Pila, possono accettare per stato finale replicando il DFA, mentre per accettare per pila vuota si necessita che il linguaggio goda di prefix property 


Che linguaggio riconoscono i DFA? 
?
Riconoscono i linguaggi Regolari


Che linguaggio riconoscono i PDA?
?
Riconoscono i linguaggi Liberi in quanto un linguaggio è generabile da una grammatica libera se e solo se esiste un PDA che lo accetta.


Esempio di un linguaggio Libero ma non regolare
?
$L=\{a^{n}b^{n}|n\ge 0 \}$, è riconoscibile da un DPDA per stato finale quindi è libero deterministico, mentre per dimostrare che non è regolare bisogna usare il pumping lemma.
sia $z=a^{N}b^{N}$ con $|z|\ge N$ si esprime $z=uvw$ con $|v|\ge 1$ e $|uv|\le N$ e ciò mi dice che la prima parte della stringa è composta solo da "$a$", con $v=a^{j}$ e $j\ge 1$ se si "pompa" $v$ si aumentano il numero di "$a$" lasciando invariate le "$b$", quindi scegliendo $k=2$, $uv^{k}w=uv^{2}w=uvvw=a^{N+j}b^{N}\notin L$ quindi il linguaggio non è regolare.


Riconoscere per pila vuota e per stato finale è la stessa cosa per un DPDA?
?
Di solito no in quanto per riconoscere un linguaggio per pila vuota serve che esso goda di prefix property.


Cosa vuol dire che un Linguaggio gode della prefix property?
?
vuol dire che $\not\exists x,y\in L:$ $x$ è prefisso di $y$ 


La classe dei linguaggi liberi deterministici coincide con quella dei linguaggi LR(1)?
?
Un linguaggio è Libero e Deterministico sse è generato da una grammatica $LR(k)$ per qualche $k\ge0$ e da una una grammatica $SLR(1)$, e so che se un linguaggio è generato da una $LR(k)$ con $k>1$ allora ammette sempre una grammatica $LR(1)$ facendo così collassare la gerarchia dei linguaggi $LR(k)$ quindi le due classi coincidono.  


Differenza tra Parser SLR(1) e LALR(1)
?
la differenza principale dei due parser è decidere quando fare la reduce, il parser SLR(1) è meno selettivo rispetto a quello LALR(1) in quanto il primo inserisce la riduzione $A\to \alpha$ per ogni simbolo appartenente ai $Follow(A)$ e ciò può causare conflitti shift-reduce; mentre il secondo costruito fondendo gli stati dell'automa LR(1) che condividono lo stesso nucleo, si verranno a conservare solo i simboli di look-ahead validi per la derivazione attuale.


Se costruisco le rispettive tabelle dei parser SLR(1) e LALR(1) otterrò gli stessi stati?
?
No perché si avranno un numero di reduce diversi 


I linguaggi $LL(k)$ per ogni $k$ includono anche i linguaggi liberi deterministici?
?
No, in quanto per ogni $k\ge 0$ la classe $LL(k)$ è contenuta strettamente in quella SLR(1) che coincide con quella dei linguaggi liberi deterministici 


Cosa dice la tesi di Church-Turing?
?
Dice che se una funzione è calcolabile algoritmicamente allora essa è calcolabile tramite una macchina di Turing.


Come sono descritte le regole di semantica operazionale: ES $e_{0}$ and $e_{1}$?
?
ES perché è esterna sinistra quindi si può anche non valutare entrambi gli operatori e si parte da quello a sinistra 
(And 1): $<e_{0},\sigma>\to_{e}<e_{0}', \sigma'>\ \ :  \ \ <e_{0} \wedge e_{1},\sigma>\to_{e}<e_{0}'\wedge e_{1}, \sigma'>$ 
(And 2): $:<tt \wedge e_{1}, \sigma>\to_{e} <e_{1}, \sigma>$
(And 3): $:<ff \wedge e_{1}, \sigma>\to_{e}<ff, \sigma>$ 


Definizione di grammatica libera
?
Una grammatica libera è una quadrupla $G=(T,NT, R, S)$ dove $T$ sono i simboli terminali, $NT$ sono i simboli non-terminali, $S$ è il simbolo iniziale e $R$ è l'insieme di regole del tipo $V\to w$ dove $V\in NT$ e $w\in (T\cup NT)^{*}$ 


Qual è la differenza tra la forma delle grammatiche libere e quelle regolari?
?
le grammatiche regolari sono grammatiche libere dove ogni produzione è del tipo: $V\to aW$ oppure $V\to a$ con $V,W\in NT$ e $a\in T$ ed è ammessa la produzione $S\to \epsilon$ con $S$ simbolo iniziale.


Qual è la forma delle grammatiche dipendenti da contesto?
?
sono grammatiche con produzione della forma: $\gamma A \delta\to \gamma w \delta$ con $\gamma,\delta \in  (T\cup NT)^{*}$ ed è ammessa $S\to \epsilon$, in sostanza il simbolo $A$ può essere riscritto in $w$ solo se compare nel contesto formato da $\gamma$ e $\delta$ in quelle esatte posizioni.