# Modulo 1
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


Qual è l'intestazione del Pumping Lemma?
?
Se $L$ è un Linguaggio regolare allora: $\exists N>0: \forall z \in L$ con $|z|\ge N, \exists u,v,w$ tali che:
$z=uvw$, 
$|uv|\le N$ 
$|v|\ge 1$
$\forall k\ge 0, uv^{k}w\in L$


Intestazione della negazione del Pumping Lemma
?
Se $\forall N >0, \exists z\in L: |z|\ge N$ tale che $\forall u,v,w$ con $z=uvw$, $|uv|\le N$ e $|v|\ge 1$ allora $\exists k >0: uv^{k}w\notin L$ allora $L$ non è regolare 


Definizione di halting problem
?
L'Halting Problem è il problema in cui si deve decidere in tempo finito se un programma termina o meno su un determinato input. Risulta non calcolabile in quanto stabilisco per assurdo $K(P)=H(P,P)$ ovvero, $K(P)=1$ se il programma termina avendo se stesso come input $K(P)=0$ altrimenti; inoltre definisco $G(P)$ che non termina quando $K(P)=1$ e da 1 quando $K(P)=0$. Nel caso in cui eseguissi $G(G)$ otterrei che $G(G)=1 \iff K(G)=0 \iff G(G)= \ \uparrow$ creando una contraddizione quindi $G$ non può esistere, $K$ non può esistere e quindi $H$ non può esistere.  


Definizione di DFA 
?
un DFA è una quintupla $N=(\Sigma, Q,\delta, q_{0}, F)$ con 
$\Sigma$ alfabeto di input
$Q$ insieme degli stati 
$\delta$ funzione di transizione 
$q_{0}$ stato iniziale 
$F$ insieme di stati finali 


come è definita la funzione di transizione in un DFA?
?
la funzione di transizione di un DFA è:
$\delta: Q \times \Sigma \to Q$ 
non deve ammettere transizioni con input $\epsilon$:
$\forall q\in Q \delta(q,\epsilon)=\emptyset$ 
inoltre l'insieme delle mosse possibili per ogni simbolo di ingresso è sempre un singoletto 
$\forall a\in \Sigma, \forall q\in Q, \exists q'\in Q: \delta(q,a)=\{q'\}$


Se si volesse passare da DFA a NFA come dovrebbe cambiare la funzione di transizione?
?
deve poter ammettere la stringa vuota come input insieme ad un altro stato Inoltre il risultato deve essere un sottoinsieme di $Q$  
$\delta: Q\times (\Sigma\cup \{\epsilon\})\to P(Q)$


Per quali operazioni sono chiusi i linguaggi regolari?
?
I linguaggi regolari sono chiusi per: Unione, concatenazione, ripetizione, complementazione e intersezione.


Come si dimostra che i linguaggi regolari sono chiusi per Unione?
?
siano $L_{1}$ e $L_{2}$ linguaggi regolari, quindi $\exists s_{1},s_{2}$ che li descrivono: $L_{1}=L[s_{1}]$ e $L_{2}=L[s_{2}]$, se si combinano le due espressioni con l'operatore di disgiunzione $s_{1} | s_{2}$ si avrà che $L[s_{1} |s_{2}]=L_{1} \cup L_{2}$ 


Quali operazioni chiuse sui linguaggi Regolari si dimostrano tramite le espressioni regolari?
?
Usando le espressioni regolari si può dimostrare che i linguaggi regolari sono chiusi su Unione, concatenazione e ripetizione.


Come si può dimostrare che i Linguaggi regolari sono chiusi su Complementazione?
?
Se $L$ è regolare esiste un DFA $M$ che lo riconosce; si può quindi costruire il DFA complementare $\overline{M}$ identico a $M$ ma con stati finali e non invertiti, in questo modo $\overline{M}$ riconosce $\overline{L}=\Sigma^{*} - L$ ed essendo $\overline{M}$ un DFA significa che il linguaggio da lui riconosciuto è regolare 


Come si può dimostrare che i Linguaggi regolari sono chiusi su Intersezione?
?
Si può usare la legge di De Morgan, siano $L_{1}$ e $L_{2}$ linguaggi regolari; $L_{1}\cap L_{2}=\overline{\overline{L_{1}}\cup \overline{L_{2}}}$, per la chiusura sulla complementazione so che $\overline{L_{1}}$ e $\overline{L_{2}}$ sono regolari, e per la chiusura sull'unione so che anche $\overline{L_{1}}\cup \overline{L_{2}}=L_{3}$ lo è, quindi $\overline{L_{3}}=L_{1} \cap L_{2}$ sarà regolare a sua volta. 


I linguaggi Liberi sono chiusi per intersezione?
?
Non sono chiusi per intersezione, basta prendere due linguaggi liberi:
$L_{1}=\{a^{n}b^{n}c^{m}|n,m\ge 0\}$ e $L_{2}=\{a^{m}b^{n}c^{n}|n,m\ge 0\}$ la cui intersezione risulta:
$L_{1}\cap L_{2}=\{a^{n}b^{n}c^{n}|n\ge 0\}$ che non è libero secondo il pumping theorem 


Che cos'è Lex e come lo si usa?
?
Lex è un generatore di analizzatori lessicali; prende in input un `file.l` che contiene un insieme di regole; produce in output un file sorgente in `c` `lex.yy.c` che implementa il DFA riconoscitore del linguaggio; il file `C` viene compilato e si ottiene un eseguibile, il quale prende in input il testo da analizzare e restituisce in output una lista di token corrispondenti ai lessemi riconosciuti 


Come è organizzato un file `.l`?
?
è diviso in 3 sezioni:
_Dichiarazioni_: definizioni e dichiarazioni iniziali 
_Regole_: Coppie pattern-azione; in caso di ambiguità Lex sceglie il pattern più lungo e a parità di lunghezza quello scritto prima 
_funzioni ausiliarie_: eventuali funzioni in C di supporto richiamate dalle azioni nella sezione regole. 


Qual è l'item $LR(1)$ di partenza di un automa canonico $LR(1)$?
?
è $[S'\to .S, {\$}]$ in quanto si necessita di un nuovo simbolo iniziale alla grammatica chiamato $S'$ con la regola $S'\to S$


Come si costruisce un automa canonico $LR(1)$?
?
si effettua la costruzione per sottoinsiemi dall'NFA $LR(1)$, per prima cosa si costruisce l'NFA avente come stati gli item $LR(1)$ della grammatica aumentata e $[S'\to .S, {\$} ]$ sarà lo stato iniziale. dallo stato $[A\to \alpha .X\beta, a]$ si crea una transizione con etichetta $X$ verso $[A\to \alpha X.\beta, a]$ e $\forall X\in NT$ e regola $X\to \gamma$ si aggiunge una transizione $\epsilon$ verso $[X\to .\gamma, b]$ $\forall b\in First(\beta a)$. A questo NFA si applica la costruzione per sottoinsiemi e si ottiene DFA. 


Per le produzioni per $S$ come si calcola il simbolo di look-ahead?
?
è il simbolo ${\$}$ ottenuto applicando la closure all'item $LR(1)$ iniziale  


Come si calcola generalmente il simbolo di look-ahead?
?
Il simbolo di look-ahead associato ai nuovi item $[X\to .\gamma,b]$ è dato da: $b\in First(\beta a)\subseteq T\cup \{\$\}$
in sostanza si calcola $First(\beta)$ su ciò che segue $X$ nella produzione attuale.
Se $\beta$ non è annullabile i nuovi look-ahead sono i simboli terminali di $First(\beta)$
Se $\beta$ è annullabile oltre ai terminali di $First(\beta)$ si aggiunge il look-ahead $a$ ereditato dall'item precedente 


Cos'è un Compilatore?
?
Un compilatore $C_ {L,L_{O}}$ è un programma che realizza una funzione $P^{L}\to P^{L_{O}}$


Quando un Compilatore si dice corretto?
?
Un compilatore si dice corretto quando a parità di input per entrambi i programmi si deve ottenere lo stesso output ovvero: sia $P_{L}$ un programma scritto nel linguaggio $L$ e $P^{L_{O}}$ un programma ottenuto compilando $P^{L}$ con il compilatore $C_{L, L_{O}}$ allora $\forall Input\in D$ $P^{L}(Input)=P^{L_{O}}(Input)$ 


Che cos'è una macchina intermedia?
?
Una macchina intermedia viene utilizzata nell'implementazione reale dei linguaggi di programmazione dove si compila il linguaggio ad alto livello $L$ in quello della macchina intermedia $L_{M_{i}}$ invece di tradurlo direttamente in quello della macchina ospite $M_{O}$ 


Di solito cos’è che si compila e si interpreta nei linguaggi? Cioè quali tipi di
primitive vengono compilate o interpretate? Per esempio, un for verrebbe di
solito compilato o interpretato?
?
Normalmente un costrutto `for` verrebbe compilato...


Qual è la definizione di macchina fisica?
?
Una macchina Fisica è composta dal suo hardware ed esiste per eseguire il proprio linguaggio detto linguaggio macchina 


Che differenza c’è fra il linguaggio macchina fisica e il linguaggio macchina di Java? 
?
Il linguaggio macchina fisica può essere eseguito solo sulla sua macchina avendo quindi nessuna flessibilità con però la massima velocità possibile; Il linguaggio della JVM è il linguaggio di una macchina astratta intermedia realizzato sulla macchina Ospite, questo programma viene prima compilato in Bytecode e poi interpretato dalla JVM, in questo modo c'è alta flessibilità ma con una minore velocità 


Quali sono le primitive di una macchina fisica?
?
Operazioni aritmetico-logiche, operazioni su stringhe di bit, lettura e scrittura sui registri e operazioni I/O 


Cosa dice il teorema di Jacopini-Bohm?
?
Il teorema afferma che un linguaggio dotato di costrutti `if-then-else`, `while` e composizione sequenziale è definibile come Turing-completo 


Perché il Teorema di Jacopini-Bohm è interessante?
?
Perché grazie a questo si è diffusa l'usanza di creare linguaggi con operatori ben strutturati e che quindi non sono necessari i costrutti di salto arbitrario come i `goto` per avere la piena capacità computazionale 


Condizione necessaria e sufficiente per avere una grammatica di classe LL(1)
?
Una grammatica Libera $G$ è $LL(1)$ se e solo se per ogni coppia di produzioni distinte con stessa testa $A\to \alpha | \beta$ si ha che:
$First(\alpha)\cap First(\beta)=\emptyset$ 
$\epsilon \in First(\alpha) \implies First(\beta)\cap Follow(A)= \emptyset$
$\epsilon \in First(\beta) \implies First(\alpha)\cap Follow(A)= \emptyset$


Com'è fatta una tabella di parsing $LL(1)$?
è una matrice $M$ avente come righe i simboli non-terminali, mentre le colonne sono i simboli terminali insieme al simbolo ${\$}$. 


Come si riempie una tabella di parsing $LL(1)$?
?
Per ogni terminale $a \in T: a\in First(\alpha)$ si inserisce la produzione $A\to \alpha$ nella casella $M[A, a]$
Se $\epsilon\in First(\alpha)$ si inserisce $A\to \alpha$ in tutte le caselle $M[A, x]$ per ogni $x\in Follow(A)$ 


Esempio di una grammatica $LL(2)$ ma non $LL(1)$
?
$G\to aSb \ | \ ab$ si applica il teorema per i linguaggi $LL(1)$ e si nota come $First(aSb) \cap First(ab)=\{a\}\cap \{a\}=\{a\}\ne \emptyset$ quindi non è $LL(1)$ 
per verificare se è $LL(2)$ si guardano i primi 2 simboli ovvero $First_{2}(aSb)\cap First(ab)=\{aa\}\cap \{ab\}=\emptyset$ quindi è $LL(2)$ 


Cosa indica il 2 in $LL(2)$?
? 
Indica il numero di simboli di look-ahead ovvero quanti simboli oltre all'input il parser guarda per decidere deterministicamente la produzione da applicare.


Che cos'è YACC?
?
YACC è un generatore di analizzatori sintattici che automatizza le tecniche di bottom-up parsing  


Qual è l'intestazione del pumping theorem?
?
Se L è un linguaggio libero allora $\exists N >0: \forall z\in L$ con $|z|\ge N$ si ha che 
$\exists u,v,w,x,y$ tali che:
$z=uvwxy$ 
$|vx|\ge 1$
$|vwx|\le N$ 
$\forall k \ge 0$ si ha che $uv^{k}wx^{k}y\in L$


Quali sono le proprietà di chiusura dei linguaggi liberi?
?
Le proprietà sono Unione, concatenazione e ripetizione 


Come si dimostra la chiusura per unione, concatenazione, ripetizione per i linguaggi liberi?
?
siano $G_{1}=(NT_{1}, T_{1}, R_{1}, S_{1})$ e $G_{2}=(NT_{2}, T_{2}, R_{2},S_{2})$ le grammatiche che generano rispettivamente $L_{1}$ e $L_{2}$ si ha che $L_{1} \cup L_{2}$ è anch'esso libero perché si può costruire la grammatica $G=(NT_{1}\cup NT_{2}\cup \{S\}, T_{1}\cup T_{2}, R_{1} \cup R_{2} \cup \{S\to S_{1} \ |\  S_{2}\}, S)$ tale che $L(G)=L_{1}\cup L_{2}$; Per la concatenazione è molto simile solo che si all'insieme di produzioni $R_{1}$ e $R_{2}$ si unisce $\{S\to S_{1}S_{2}\}$; Infine per ripetizione $(L_{1})^{*}$ si costruisce la grammatica $G=(NT_{1} \cup \{S\}, T_{1}), R_{1}\cup \{S\to \epsilon|S_{1}S\}, S)$ in questo modo $L(G)=(L_{1})^{*}$


I linguaggi liberi sono chiusi per complementazione? Dimostralo
?
Non sono chiusi per complementazione; assumo per assurdo lo siano quindi sapendo che sono chiusi per unione e usando De Morgan risulterebbe che $L_{1}\cap L_{2}=\overline{\overline{L_{1}}\cup \overline{L_{2}}}$ sia anch'esso libero ma ciò non è possibile in quanto i linguaggi liberi non sono chiusi per intersezione. Risultando quindi in un assurdo.


Qual è la sintassi delle espressioni regolari?
?
Si fissa per prima cosa un alfabeto finito $A=\{a_{1},...,a_{n}\}$ e poi si definisce $A^{*}$ come insieme di tutte le stringhe componibili con i simboli dell'alfabeto $A^{*} = \bigcup_{n\ge 0} A^{n}$ con $A^{0}={\epsilon}$, $A^{1}$ tutte le stringhe di lunghezza 1 quindi la sintassi delle espressioni regolari sull'alfabeto $A$ è definita dalla grammatica: 
$r::=\emptyset \ | \ \epsilon\ |\ a\ |\ r \cdot r \ |\ (r\ |\ r)\ | r^{*}$


Come cambia l'analisi per grammatiche $LR(1)$ da quella per grammatiche $SLR(1)$ nella risoluzione dei conflitti sui reduce?
?
per le grammatiche SLR(1) si usa un approccio basato sui follow del non-terminale, mentre per le grammatiche $LR(1)$ si usano i simboli di look-ahead dell'item LR(1) 


# Modulo 2
Che cos'è la programmazione strutturata?
?
Principio secondo il cui bisogna utilizzare solo operatori ben strutturati la cui semantica si può definire localmente guardando solo i propri argomenti 

# Modulo 3
Perché i metodi statici definiti in una classe non prendono parte al dispatch dinamico?
?
Siccome non agiscono sullo stato dell'oggetto corrente il legame tra il metodo e l'implementazione viene risolto in fase di compilazione, e siccome il dispatch dinamico usa un puntatore all'oggetto della classe per fare dispatch dei metodi esso non potrà puntare a quelli statici in quanto non appartengono all'istanza della classe ma ad essa stessa.


Perché i metodi statici definiti in una classe non possono essere oggetto di overriding nelle sottoclassi?
?
Siccome l'overriding di un metodo è risolto dinamicamente mentre la risoluzione del metodo statico è effettuata dal compilatore, quindi non sarà possibile fare l'overriding di un metodo statico  