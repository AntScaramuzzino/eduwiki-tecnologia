---
title: "Rover su Marte"
tipo: gioco_didattico
area: game_design
disciplina: tecnologia
ordine_scolastico: secondaria_primo_grado
classe: 3
mc: MC-DIG-3-01
motore: "Programmazione simultanea"
durata: "20 minuti"
meccaniche: [P04, B04]
stato: da_validare
fonti: ["sito ProfTecnologIA, dati della sezione Giochi", "Book ProfTecnologIA, MC-DIG-3-01"]
ultima_revisione: 2026-12-23
---

# Rover su Marte

I comandi arrivano su Marte in ritardo: scrivi tutto il programma del rover con le carte, poi guardi. Sulla stessa pianura c'è il rover arancione con il suo programma, e i due eseguono nello stesso momento. Il bug, spesso, è l'incontro.

**MicroCompetenza:** MC-DIG-3-01 Robotica educativa e pensiero computazionale avanzato · **Classe:** 3ª · **Area:** Digitale · **Motore:** Programmazione simultanea

**Gioca:** [Rover su Marte nel Book](https://book.proftecnologia.it/giochi/rover-su-marte/) · **Remix:** [apri una copia nel Canvas](https://www.proftecnologia.it/giochi/game-design/progetta?remix=rover-su-marte)

## Che cosa si impara

- scrivere un algoritmo come sequenza di istruzioni precise, prima di eseguirlo
- usare un ciclo per ripetere un'istruzione e risparmiare memoria
- usare una condizione con un sensore: SE c'è un ostacolo ALLORA gira ALTRIMENTI avanti
- scrivere una funzione una volta e richiamarla
- fare debug: leggere che cosa è successo passo per passo e cambiare una sola istruzione
- capire che due programmi corretti possono bloccarsi a vicenda quando girano insieme

**Errore tipico che il gioco fa emergere:** Controllare solo il proprio programma e dimenticare che l'altro rover si muove nello stesso momento.

## Come si gioca

1. Leggi la missione: quanti campioni servono, quando arriva la tempesta, quante istruzioni tiene la memoria del rover.
2. Leggi il programma del rover arancione: lo vedi ma non lo cambi. Al livello 1 vedi anche la sua scia.
3. Scrivi il tuo programma toccando le carte: avanti, gira, preleva, aspetta; poi ripeti, sensore e funzione F.
4. Invia: i due rover eseguono un passo alla volta, insieme. Se vogliono la stessa casella si bloccano tutti e due; contro una roccia il rover si ferma.
5. Se fallisci fai il debug cambiando una sola istruzione: 3 punti al primo invio, 2 al secondo, 1 al terzo, più 1 se il programma è compatto.

- **Da soli** (1 studente, 20 minuti): 6 missioni su tre livelli: sequenze, cicli, sensori e funzioni, contro il rover arancione già programmato.
- **In classe sulla griglia** (due squadre da 3-5, 45 minuti): Griglia 7 × 7 a pavimento o tabellone stampato: uno studente per squadra fa il robot ed esegue alla lettera, il docente scandisce i passi.

## Perché funziona come gioco

- **Chi sei:** Programmatore del rover, che riceve i comandi in ritardo.
- **Missione:** Raccogliere i campioni prima della tempesta con un programma scritto tutto prima.
- **Ciclo centrale:** Leggo la missione e il programma dell'altro, scrivo il mio, invio, faccio il debug.
- **Il gesto ripetuto:** Metto una carta istruzione e il programma si allunga di un passo.
- **Che cosa rende difficile vincere:** I due rover si muovono insieme: il programma va scritto prevedendo anche le mosse dell'altro, con poca memoria. Salendo di livello spariscono aiuti e arrivano istruzioni nuove.
- **Vittoria:** Campioni raccolti in tempo: 3 punti al primo invio, 2 al secondo, 1 al terzo, più 1 se il programma è compatto.
- **Sconfitta:** Scontro, roccia o tempesta: l'esecuzione passo per passo mostra dove il comportamento si è separato dal previsto.
- **Feedback:** I due rover eseguono un passo alla volta: si vede l'istruzione che ha causato il blocco.

**Meccaniche:** [[meccaniche-motori#P04 Programmazione simultanea|P04 Programmazione simultanea]] · [[meccaniche-fondamenti#B04 Sconfitta che spiega|B04 Sconfitta che spiega]]

**Tipologia:** [[tipologie-e-inquadrature#Puzzle e rompicapo|Puzzle e rompicapo]] · **Inquadratura:** Vista dall'alto · **Competenze trasversali:** pensiero computazionale, problem solving

## In classe

- **Prima:** Dopo la scheda ESPLORA della MC, quando sequenza, ciclo e condizione sono già stati visti. Preparate la griglia e assegnate i ruoli: programmatori, robot, controllore.
- **Durante:** Tre minuti di programmazione segreta, poi il docente scandisce «passo 1, passo 2…» e i due robot eseguono insieme. Chi fallisce torna al via e cambia una sola carta, dicendo ad alta voce quale e perché.
- **Dopo:** Riprendete un blocco tra robot: chi poteva prevederlo, leggendo quale carta? Poi il compito di realtà: progettare un robot che risolve un problema, con lo stesso ciclo programma, prova, debug.

**Che cosa osservare**

- Prevede il percorso dell'altro rover leggendo il suo programma prima di scrivere il proprio.
- Nel debug indica il passo in cui il comportamento si è separato da quello atteso, prima di cambiare la carta.
- Usa le parole della MC (ciclo, condizione, funzione, bug, debug) per spiegare la correzione.

**Consigli**

- Non spiegate la regola del blocco prima della missione 2: farla scoprire è il cuore del gioco.
- In classe scandite i passi con un ritmo regolare, anche con un metronomo: la simultaneità si capisce col corpo.

**Materiali**

- Da soli: un dispositivo con il browser, meglio con lo schermo largo.
- In classe: nastro adesivo per una griglia 7 × 7 (o il tabellone in A3), un mazzo di carte istruzione e un foglio programma per squadra, le schede missione e i segnalini roccia e campione, tutto nel PDF.

**Nella realtà:** Progettare un robot che risolve un problema con il ciclo programma, prova, debug.

## Limiti

Nessuna prova con studenti documentata finora. Per raccogliere dati: le cinque domande prima e dopo descritte in [[valutare-un-gioco]]. Esperienza, ciclo, ostacoli ed errore tipico sono ricostruiti con l'IA dal gioco pubblicato: vanno riletti dal docente.

## Collegamenti

- [[robotica-educativa]]: il concetto da studiare prima o dopo la partita
- [[pensiero-computazionale]]: il concetto da studiare prima o dopo la partita
- Stesso motore: [[gioco-router-umani|Router umani]] · [[gioco-fabbrica-se-allora|La fabbrica SE-ALLORA]] · [[gioco-robot-in-pista|Robot in pista]] · [[gioco-duello-di-algoritmi|Duello di algoritmi]] · [[gioco-torneo-degli-ordinamenti|Torneo degli ordinamenti]]
- [[giochi-proftecnologia]]: tutti i giochi
