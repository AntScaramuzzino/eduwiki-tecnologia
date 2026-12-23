---
title: "Meccaniche: Logica di gioco"
tipo: concetto
area: game_design
disciplina: tecnologia
ordine_scolastico: secondaria_primo_grado
stato: da_validare
fonti: ["Game Design Lab, glossario delle meccaniche", "Björk e Holopainen 2005", "Barney 2021"]
ultima_revisione: 2026-12-23
---

# Meccaniche: Logica di gioco

Sensori, condizioni e azioni da collegare. Una delle dieci famiglie di [[meccaniche-di-gioco]].

## N01 Pulsante

Scatta quando si preme un tasto o si tocca un oggetto: l'ingresso più semplice.

- **Allena:** riconoscere un evento · **competenze:** pensiero computazionale
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** analogico, digitale · **complessità:** semplice · **a scuola:** adatta alla scuola
- **Esempio:** Scratch (MIT). Il blocco «quando si clicca questo sprite» fa partire uno script: è un sensore di tocco.
- **Si combina con:** [[meccaniche-logica#N05 Se… allora|N05 Se… allora]], [[meccaniche-fondamenti#B05 Feedback immediato|B05 Feedback immediato]]
- **Piace a:** Pragmatico, Pensatore

## N02 Arrivo

Scatta quando un oggetto entra in una zona: un traguardo, una casella, una stanza.

- **Allena:** collegare posizione ed evento · **competenze:** pensiero computazionale
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** analogico, digitale · **complessità:** semplice · **a scuola:** adatta alla scuola
- **Esempio:** Minecraft (2011). La piastra a pressione manda un segnale di redstone quando qualcuno ci sale sopra.
- **Si combina con:** [[meccaniche-logica#N09 Contatore|N09 Contatore]], [[meccaniche-logica#N17 Cambia scena|N17 Cambia scena]]
- **Piace a:** Esteta, Pragmatico

## N03 Urto

Scatta quando due oggetti si toccano.

- **Allena:** riconoscere un evento, causa ed effetto · **competenze:** pensiero computazionale
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** digitale · **complessità:** semplice · **a scuola:** adatta alla scuola
- **Esempio:** Scratch (MIT). Il sensore «sta toccando…?» dice se uno sprite ne tocca un altro o un colore.
- **Si combina con:** [[meccaniche-logica#N05 Se… allora|N05 Se… allora]], [[meccaniche-logica#N16 Suona|N16 Suona]]
- **Piace a:** Pragmatico, Pensatore

## N04 Al via

Scatta una sola volta, quando la partita comincia: prepara il mondo.

- **Allena:** distinguere inizio e ciclo · **competenze:** pensiero computazionale
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** digitale · **complessità:** semplice · **a scuola:** adatta alla scuola
- **Esempio:** Scratch (MIT). Il blocco «quando si clicca sulla bandiera verde» mette tutto al suo posto prima di giocare.
- **Si combina con:** [[meccaniche-logica#N11 Interruttore|N11 Interruttore]], [[meccaniche-fondamenti#B01 Ciclo centrale|B01 Ciclo centrale]]
- **Piace a:** Metodico

## N05 Se… allora

Lascia passare il segnale solo se una condizione è vera.

- **Allena:** pensiero condizionale · **competenze:** pensiero computazionale, problem solving
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** analogico, digitale · **complessità:** semplice · **a scuola:** adatta alla scuola
- **Esempio:** Scratch (MIT). Il blocco «se… allora» esegue i comandi interni solo quando la condizione è vera.
- **Si combina con:** [[meccaniche-logica#N08 Confronto|N08 Confronto]], [[meccaniche-logica#N06 E / O|N06 E / O]]
- **Piace a:** Pensatore, Metodico

## N06 E / O

Unisce due condizioni: servono tutte e due (E) o ne basta una (O).

- **Allena:** logica booleana · **competenze:** pensiero computazionale
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** analogico, digitale · **complessità:** media · **a scuola:** adatta alla scuola
- **Esempio:** Minecraft (2011). Con la redstone i giocatori costruiscono porte logiche E e O per aprire porte e trappole.
- **Si combina con:** [[meccaniche-logica#N05 Se… allora|N05 Se… allora]], [[meccaniche-logica#N07 Non|N07 Non]]
- **Piace a:** Pensatore, Metodico

## N07 Non

Rovescia il segnale: acceso diventa spento, vero diventa falso.

- **Allena:** logica booleana, negazione · **competenze:** pensiero computazionale
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** analogico, digitale · **complessità:** media · **a scuola:** adatta alla scuola
- **Esempio:** Minecraft (2011). La torcia di redstone si spegne quando riceve segnale e si accende quando non lo riceve: è un invertitore.
- **Si combina con:** [[meccaniche-logica#N06 E / O|N06 E / O]], [[meccaniche-logica#N11 Interruttore|N11 Interruttore]]
- **Piace a:** Pensatore

## N08 Confronto

Confronta due numeri (maggiore, minore, uguale) e manda il risultato.

- **Allena:** confrontare, ordinare · **competenze:** pensiero computazionale
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** analogico, digitale · **complessità:** semplice · **a scuola:** adatta alla scuola
- **Esempio:** Scratch (MIT). Gli operatori «>», «<» e «=» trasformano due numeri in un vero o falso.
- **Si combina con:** [[meccaniche-logica#N09 Contatore|N09 Contatore]], [[meccaniche-logica#N05 Se… allora|N05 Se… allora]]
- **Piace a:** Pensatore, Metodico

## N09 Contatore

Conta gli eventi e ricorda il numero: vite, punti, giri.

- **Allena:** usare una variabile · **competenze:** pensiero computazionale
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** analogico, digitale · **complessità:** semplice · **a scuola:** adatta alla scuola
- **Esempio:** Scratch (MIT). Una variabile con «cambia punteggio di 1» conta ogni moneta raccolta.
- **Si combina con:** [[meccaniche-logica#N08 Confronto|N08 Confronto]], [[meccaniche-premi#R01 Punti|R01 Punti]]
- **Piace a:** Metodico, Pragmatico

## N10 Timer

Aspetta un tempo stabilito, poi manda il segnale.

- **Allena:** ragionare sul tempo · **competenze:** pensiero computazionale
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** analogico, digitale · **complessità:** semplice · **a scuola:** adatta alla scuola
- **Esempio:** Scratch (MIT). Il blocco «attendi 1 secondi» e il cronometro misurano il tempo dentro il gioco.
- **Si combina con:** [[meccaniche-persuasive#X03 Conto alla rovescia|X03 Conto alla rovescia]], [[meccaniche-logica#N18 Rallenta|N18 Rallenta]]
- **Piace a:** Metodico, Individualista

## N11 Interruttore

Ricorda acceso o spento finché qualcuno non lo cambia: una memoria di un bit.

- **Allena:** rappresentare uno stato · **competenze:** pensiero computazionale
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** analogico, digitale · **complessità:** media · **a scuola:** adatta alla scuola
- **Esempio:** Minecraft (2011). La leva resta su acceso o spento finché un giocatore non la muove di nuovo.
- **Si combina con:** [[meccaniche-logica#N07 Non|N07 Non]], [[meccaniche-logica#N05 Se… allora|N05 Se… allora]]
- **Piace a:** Metodico, Pensatore

## N12 A caso

Sceglie un valore a caso dentro un intervallo deciso dal progettista.

- **Allena:** probabilità, variabilità · **competenze:** pensiero computazionale, valutare il rischio
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** analogico, digitale · **complessità:** semplice · **a scuola:** adatta alla scuola
- **Esempio:** Scratch (MIT). Il blocco «numero a caso tra 1 e 10» fa nascere i nemici in punti sempre diversi.
- **Si combina con:** [[meccaniche-fondamenti#B10 Imprevisto annunciato|B10 Imprevisto annunciato]], [[meccaniche-da-tavolo#T06 Spingi la fortuna|T06 Spingi la fortuna]]
- **Piace a:** Esteta, Individualista

## N13 Converti

Trasforma un numero in un altro: calcola, cambia scala, arrotonda.

- **Allena:** proporzioni, funzioni · **competenze:** pensiero computazionale
- **Si gioca:** individuale, cooperativo · **supporto:** digitale · **complessità:** impegnativa · **a scuola:** adatta alla scuola
- **Esempio:** MakeCode per micro:bit. Il blocco «map» (rimappa) porta la lettura di un sensore (0-1023) in un'altra scala, per esempio 0-180 gradi.
- **Si combina con:** [[meccaniche-logica#N08 Confronto|N08 Confronto]], [[meccaniche-sistemi#S05 Cruscotto|S05 Cruscotto]]
- **Piace a:** Pensatore, Metodico

## N14 Fai comparire

Crea un oggetto nel mondo di gioco: un nemico, una moneta, un ostacolo.

- **Allena:** generare, istanziare · **competenze:** pensiero computazionale
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** digitale · **complessità:** media · **a scuola:** adatta alla scuola
- **Esempio:** Scratch (MIT). Il blocco «crea clone di» fa comparire copie di uno sprite mentre il gioco gira.
- **Si combina con:** [[meccaniche-logica#N12 A caso|N12 A caso]], [[meccaniche-logica#N10 Timer|N10 Timer]]
- **Piace a:** Esteta, Pragmatico

## N15 Sposta

Muove o teletrasporta un oggetto in un altro punto.

- **Allena:** coordinate, movimento · **competenze:** pensiero computazionale
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** analogico, digitale · **complessità:** semplice · **a scuola:** adatta alla scuola
- **Esempio:** Scratch (MIT). Il blocco «vai a x: y:» porta lo sprite in un punto preciso del piano cartesiano.
- **Si combina con:** [[meccaniche-logica#N02 Arrivo|N02 Arrivo]], [[meccaniche-logica#N01 Pulsante|N01 Pulsante]]
- **Piace a:** Pragmatico, Esteta

## N16 Suona

Fa partire un suono o un effetto visivo: il feedback dell'azione.

- **Allena:** dare e leggere un feedback · **competenze:** pensiero computazionale
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** digitale · **complessità:** semplice · **a scuola:** adatta alla scuola
- **Esempio:** Scratch (MIT). Il blocco «avvia riproduzione suono» dà un segnale a chi gioca nel momento giusto.
- **Si combina con:** [[meccaniche-fondamenti#B05 Feedback immediato|B05 Feedback immediato]], [[meccaniche-logica#N03 Urto|N03 Urto]]
- **Piace a:** Esteta

## N17 Cambia scena

Passa al livello, alla schermata o al finale successivo.

- **Allena:** strutturare in fasi · **competenze:** pensiero computazionale
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** analogico, digitale · **complessità:** semplice · **a scuola:** adatta alla scuola
- **Esempio:** Scratch (MIT). Il blocco «passa allo sfondo» cambia la scena: dal livello 1 al livello 2, o alla schermata di vittoria.
- **Si combina con:** [[meccaniche-logica#N02 Arrivo|N02 Arrivo]], [[meccaniche-librogame#L04 Finali multipli|L04 Finali multipli]]
- **Piace a:** Altruista, Metodico

## N18 Rallenta

Cambia la velocità del tempo di gioco, per rendere la sfida accessibile o più dura.

- **Allena:** regolare un parametro · **competenze:** pensiero computazionale
- **Si gioca:** individuale · **supporto:** digitale · **complessità:** media · **a scuola:** adatta alla scuola
- **Esempio:** Celeste (2018). La modalità di assistenza permette di abbassare la velocità del gioco: la stessa sfida, a un ritmo diverso.
- **Si combina con:** [[meccaniche-fondamenti#B09 Difficoltà crescente|B09 Difficoltà crescente]], [[meccaniche-logica#N10 Timer|N10 Timer]]
- **Piace a:** Pensatore, Altruista

## N19 Programmazione a nodi

Il comportamento del gioco si costruisce collegando blocchi con fili, invece di scrivere comandi in fila.

- **Allena:** pensiero computazionale, causa ed effetto · **competenze:** pensiero computazionale, problem solving
- **Si gioca:** individuale, cooperativo · **supporto:** analogico, digitale · **complessità:** impegnativa · **a scuola:** adatta alla scuola
- **Esempio:** Game Builder Garage (2021). Si programmano giochi collegando con fili nodi di ingresso, intermedi e di uscita, ognuno con un compito.
- **Si combina con:** [[meccaniche-logica#N20 Segnale visibile|N20 Segnale visibile]], [[meccaniche-motori#P04 Programmazione simultanea|P04 Programmazione simultanea]]
- **Piace a:** Pensatore, Esteta

## N20 Segnale visibile

Quando una regola scatta, il filo si accende: si vede il ragionamento del gioco mentre accade.

- **Allena:** debug, spiegare un sistema · **competenze:** pensiero computazionale, pensiero sistemico
- **Si gioca:** individuale, cooperativo · **supporto:** digitale · **complessità:** media · **a scuola:** adatta alla scuola
- **Esempio:** Minecraft (2011). La polvere di redstone si illumina dove passa il segnale: si segue con gli occhi il circuito che funziona o che si blocca.
- **Si combina con:** [[meccaniche-logica#N19 Programmazione a nodi|N19 Programmazione a nodi]], [[meccaniche-fondamenti#B05 Feedback immediato|B05 Feedback immediato]]
- **Piace a:** Pensatore, Metodico

## N21 Costruisci il gioco

La lezione finisce con gli studenti che montano un loro livello o una loro regola, e lo fanno provare ai compagni.

- **Allena:** progettare, verificare con altri · **competenze:** creatività e progettazione, pensiero computazionale, collaborazione
- **Si gioca:** individuale, cooperativo · **supporto:** analogico, digitale · **complessità:** impegnativa · **a scuola:** adatta alla scuola
- **Esempio:** Super Mario Maker (2015). Si progetta un livello con gli stessi pezzi del gioco, e prima di pubblicarlo bisogna dimostrare di saperlo finire.
- **Si combina con:** [[meccaniche-motori#P08 Sandbox di progetto|P08 Sandbox di progetto]], [[meccaniche-gamification#G10 Strumenti di modifica|G10 Strumenti di modifica]]
- **Piace a:** Esteta, Altruista

## N22 Concetti con un volto

Ogni componente ha un volto e una battuta che dice il suo compito: si ricorda la funzione ricordando il personaggio.

- **Allena:** memorizzare funzioni, spiegare con parole proprie · **competenze:** classificare e analizzare, comunicare e argomentare
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** analogico · **complessità:** semplice · **a scuola:** adatta alla scuola
- **Esempio:** Hello Ruby: Journey Inside the Computer (Linda Liukas, 2017). In questo libro con attività le parti del computer sono personaggi che raccontano che cosa fanno.
- **Si combina con:** [[meccaniche-motori#P01 Mazzo di carte|P01 Mazzo di carte]], [[meccaniche-fondamenti#B07 Regole consultabili|B07 Regole consultabili]]
- **Piace a:** Esteta, Altruista

## N23 Lezione a tappe con verifica

Una guida passo per passo, poi una sfida in cui si usa da soli quello che si è appena visto.

- **Allena:** imitare, poi trasferire · **competenze:** pensiero computazionale, riflessione e autoregolazione
- **Si gioca:** individuale, cooperativo · **supporto:** analogico, digitale · **complessità:** media · **a scuola:** adatta alla scuola
- **Esempio:** Lightbot (2008). Ogni gruppo di livelli introduce un comando nuovo e poi propone livelli che si risolvono solo usandolo.
- **Si combina con:** [[meccaniche-fondamenti#B06 Primo minuto guidato|B06 Primo minuto guidato]], [[meccaniche-gamification#G02 Prova finale|G02 Prova finale]]
- **Piace a:** Metodico, Pragmatico

## Collegamenti

- [[meccaniche-di-gioco]]
- [[profili-dei-giocatori]]
- [[fonti-sul-game-design]]: da dove vengono struttura e legami
