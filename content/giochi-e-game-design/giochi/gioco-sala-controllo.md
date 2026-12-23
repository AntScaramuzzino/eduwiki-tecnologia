---
title: "Sala controllo"
tipo: gioco_didattico
area: game_design
disciplina: tecnologia
ordine_scolastico: secondaria_primo_grado
classe: 3
mc: MC-DIG-3-03
motore: "Cooperativo asimmetrico"
durata: "10-15 minuti"
meccaniche: [P06, B08, B04, R03]
stato: da_validare
fonti: ["sito ProfTecnologIA, dati della sezione Giochi", "Book ProfTecnologIA, MC-DIG-3-03"]
ultima_revisione: 2026-12-23
---

# Sala controllo

Nell'aula-serra due schede leggono otto sensori e comandano la pompa. Piante secche, CO₂ alta, movimento di notte: l'analista vede solo i grafici grezzi, i decisori solo le carte ipotesi. È successo davvero o è il sensore che sbaglia?

**MicroCompetenza:** MC-DIG-3-03 Raccolta dati da sensori e sistemi IoT · **Classe:** 3ª · **Area:** Digitale · **Motore:** Cooperativo asimmetrico

**Gioca:** [Sala controllo nel Book](https://book.proftecnologia.it/giochi/sala-controllo/) · **Remix:** [apri una copia nel Canvas](https://www.proftecnologia.it/giochi/game-design/progetta?remix=sala-controllo)

## Che cosa si impara

- riconoscere sensori, trasduttori, attuatori e microcontrollore in un piccolo sistema IoT
- leggere un grafico di dati: orari, unità di misura, dato analogico o digitale, campionamento, soglia
- distinguere un evento vero da un errore del sensore, del programma o della rete
- usare i dati per decidere che cosa fare: tarare, spostare, ricollegare, cambiare il programma o aprire le finestre

**Errore tipico che il gioco fa emergere:** Prendere per vero ogni dato, senza guardare unità, orari e campionamento.

## Come si gioca

1. Leggi l'avviso e le 4 carte ipotesi: nell'aula-serra o nel sistema?
2. Chiedi all'analista il grafico che separa più carte: costa 1, ne hai 3 per caso.
3. Da analista guarda il grafico grezzo e di' se il dato è affidabile o sospetto.
4. Scarta le carte smentite e dichiara quella che resta; poi scegli l'intervento.
5. Tre stelle: casi chiusi bene, spiegazioni dimostrate senza sprechi, letture giuste.

- **Da soli** (1 studente, 10-15 minuti): Sei casi della stessa aula-serra: fai a turno il decisore, che chiede al massimo 3 grafici, e l'analista, che giudica ogni grafico affidabile o sospetto. Poi dichiari la spiegazione e scegli che cosa fare.
- **In classe con le carte** (gruppi di 3-4, 7-8 minuti a caso): Un analista tiene coperto il foglio con i 9 grafici del caso e descrive solo quello chiesto; i decisori hanno le carte ipotesi e 3 gettoni grafico. Il ruolo di analista gira a ogni caso.

## Perché funziona come gioco

- **Chi sei:** Analista che vede i grafici, oppure decisore che vede le ipotesi.
- **Missione:** Capire se il problema è nell'aula o nel sensore, e intervenire.
- **Ciclo centrale:** Leggo l'avviso, chiedo un grafico, giudico il dato, scarto ipotesi, scelgo l'intervento.
- **Il gesto ripetuto:** Apro un grafico e una carta ipotesi cade.
- **Che cosa rende difficile vincere:** Un dato sbagliato sembra un allarme vero e i grafici da chiedere sono tre. Nei casi successivi bisogna incrociare più sensori.
- **Vittoria:** Tre stelle: casi chiusi bene, spiegazioni dimostrate senza sprechi, letture giuste.
- **Sconfitta:** Intervento sbagliato: il foglio dati mostra l'ora o l'unità che lo smentiva.
- **Feedback:** Il grafico grezzo, con orari e unità.

**Meccaniche:** [[meccaniche-motori#P06 Cooperativo asimmetrico|P06 Cooperativo asimmetrico]] · [[meccaniche-fondamenti#B08 Risorse limitate|B08 Risorse limitate]] · [[meccaniche-fondamenti#B04 Sconfitta che spiega|B04 Sconfitta che spiega]] · [[meccaniche-premi#R03 Stelle|R03 Stelle]]

**Tipologia:** [[tipologie-e-inquadrature#Deduzione e ruoli nascosti|Deduzione e ruoli nascosti]] · **Inquadratura:** Pannelli e carte · **Competenze trasversali:** collaborazione, problem solving, comunicare e argomentare

## In classe

- **Prima:** Dopo la lezione su sensori e IoT. Ripassate sensore, attuatore, dato analogico e digitale, campionamento e la soglia della CO₂ (fuori circa 420 ppm, in aula non oltre 1000).
- **Durante:** Il docente legge l'avviso; i decisori scelgono quale grafico chiedere, l'analista lo descrive senza mostrarlo e lo giudica. Il gruppo dichiara la carta con i grafici che la dimostrano, poi sceglie l'intervento.
- **Dopo:** L'analista gira il foglio dati e si confronta. Compito di realtà: una stazione con micro:bit o Arduino che misura temperatura e luce dell'aula ogni 30 minuti per 3 giorni.

**Che cosa osservare**

- Chiede il grafico che separa le carte (il serbatoio, la luce, il PIR) invece di quello di cui parla già l'avviso.
- Controlla unità, orari e campionamento prima di allarmarsi: 60 «°C» all'alba, 1030 ppm con l'aula vuota, un campione ogni 30 minuti.
- Incrocia due sensori alla stessa ora per capire se un evento è vero (movimento, rumore e luce insieme).

**Consigli**

- Fermatevi sugli interventi che fanno danni (alzare la soglia della CO₂, far partire la pompa con la sonda staccata): sono il momento giusto per parlare di decisioni automatiche.
- Luce, suono, livelli e umidità del terreno sono valori di un modello: confrontateli con quelli misurati davvero con una scheda in aula.

**Materiali**

- Da soli: un dispositivo con il browser.
- In classe: per ogni caso la carta Avviso, le 4 carte ipotesi e il foglio dati dell'analista, le carte Interventi e 3 gettoni grafico, stampati dal PDF.

**Nella realtà:** Una stazione con micro:bit o Arduino che misura l'aula per 3 giorni.

## Limiti

Nessuna prova con studenti documentata finora. Per raccogliere dati: le cinque domande prima e dopo descritte in [[valutare-un-gioco]]. Esperienza, ciclo, ostacoli ed errore tipico sono ricostruiti con l'IA dal gioco pubblicato: vanno riletti dal docente.

## Collegamenti

- [[sensori-e-attuatori]]: il concetto da studiare prima o dopo la partita
- Stesso motore: [[gioco-pezzo-misterioso|Il pezzo misterioso]] · [[gioco-quadro-guasto|Il quadro guasto]] · [[gioco-campione-misterioso|Il campione misterioso]] · [[gioco-sistema-operativo-a-squadre|Il sistema operativo a squadre]] · [[gioco-casa-in-panne|Casa in panne]] · [[gioco-centrale-operativa|Centrale operativa]]
- [[giochi-proftecnologia]]: tutti i giochi
