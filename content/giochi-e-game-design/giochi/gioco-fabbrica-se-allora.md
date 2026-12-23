---
title: "La fabbrica SE-ALLORA"
tipo: gioco_didattico
area: game_design
disciplina: tecnologia
ordine_scolastico: secondaria_primo_grado
classe: 3
mc: MC-COM-3-04
motore: "Programmazione simultanea"
durata: "15 minuti"
meccaniche: [P04, B04, B09]
stato: da_validare
fonti: ["sito ProfTecnologIA, dati della sezione Giochi", "Book ProfTecnologIA, MC-COM-3-04"]
ultima_revisione: 2026-12-23
---

# La fabbrica SE-ALLORA

Scrivi prima le regole: SE un sensore legge un valore ALLORA un attuatore riceve un comando, con la priorità tra le righe. Poi le carte evento vengono pescate e il controllore le esegue tutte. Un nastro che smista scatole, il termostato e il corridoio della nonna, la cella del robot con l'arresto d'emergenza.

**MicroCompetenza:** MC-COM-3-04 Automazione, domotica e Industria 4.0 · **Classe:** 3ª · **Area:** Comunicazioni e Trasporti · **Motore:** Programmazione simultanea

**Gioca:** [La fabbrica SE-ALLORA nel Book](https://book.proftecnologia.it/giochi/fabbrica-se-allora/) · **Remix:** [apri una copia nel Canvas](https://www.proftecnologia.it/giochi/game-design/progetta?remix=fabbrica-se-allora)

## Che cosa si impara

- distinguere sensore, logica di controllo e attuatore in un sistema automatico
- scrivere regole SE-ALLORA che coprono tutti i casi, sapendo che un attuatore senza comando resta com'era
- decidere la priorità tra regole in conflitto e mettere la sicurezza in cima
- spiegare l'anello chiuso (feedback) e riconoscere un ciclo che si ripete quando un'uscita disturba il proprio sensore

**Errore tipico che il gioco fa emergere:** Dimenticare i casi non previsti e mettere la sicurezza in fondo.

## Come si gioca

1. Leggi l'impianto: che cosa deve fare, quali sensori e attuatori ci sono, quali carte stanno nel mazzo degli eventi.
2. Sulla plancia scrivi le regole: SE un sensore legge un valore ALLORA un attuatore riceve un comando. Le righe sono poche.
3. Ordina le righe: se due regole scattate comandano lo stesso attuatore, vince quella più in alto.
4. Collauda: le carte escono tutte, in un ordine a caso, e il controllore applica le regole a ogni carta.
5. Se qualcosa va storto il resoconto dice perché (caso non previsto, conflitto, ciclo, sicurezza troppo in basso): correggi, hai tre collaudi.

- **Da soli** (1 studente, 15 minuti): 5 impianti tra fabbrica e casa domotica, tre collaudi per impianto; a ogni collaudo il mazzo eventi si rimescola.
- **In classe con la plancia** (gruppi da 4 o 5, 45 minuti): Il gruppo scrive le regole sulla plancia, poi esegue il mazzo eventi come una macchina: sensori, controllore, attuatori e collaudatore.

## Perché funziona come gioco

- **Chi sei:** Chi programma il controllore.
- **Missione:** Scrivere regole che reggono qualunque ordine degli eventi.
- **Ciclo centrale:** Leggo l'impianto, scrivo regole, le ordino, collaudo, leggo il resoconto, correggo.
- **Il gesto ripetuto:** Sposto una regola più in alto e cambia chi vince il conflitto.
- **Che cosa rende difficile vincere:** Poche righe devono coprire tutti i casi, e l'ordine delle regole conta. Gli impianti aggiungono sensori, conflitti e problemi di sicurezza.
- **Vittoria:** Tutte le carte evento gestite nel modo giusto.
- **Sconfitta:** Caso non previsto, conflitto, ciclo o sicurezza troppo in basso: il resoconto dice quale.
- **Feedback:** Il controllore esegue le carte una per una e segnala la regola scattata.

**Meccaniche:** [[meccaniche-motori#P04 Programmazione simultanea|P04 Programmazione simultanea]] · [[meccaniche-fondamenti#B04 Sconfitta che spiega|B04 Sconfitta che spiega]] · [[meccaniche-fondamenti#B09 Difficoltà crescente|B09 Difficoltà crescente]]

**Tipologia:** [[tipologie-e-inquadrature#Puzzle e rompicapo|Puzzle e rompicapo]] · **Inquadratura:** Schermata fissa · **Competenze trasversali:** pensiero computazionale, problem solving, riflessione e autoregolazione

## In classe

- **Prima:** Dopo la scheda ESPLORA della MC, quando sensori, attuatori e feedback sono stati nominati. Stampate una plancia e un foglio del collaudo per gruppo e ritagliate i mazzi eventi.
- **Durante:** Dieci minuti per scrivere la plancia, poi si gira il foglio. Il docente mescola il mazzo e mette le carte in fila; il gruppo esegue carta per carta senza ragionare, come una macchina, e il collaudatore segna gli errori.
- **Dopo:** Alla lavagna: quale errore è capitato più spesso e perché. Poi il collegamento con la realtà: il termostato di casa, la fotocellula del cancello, il PLC in fabbrica, la casa per un anziano che vive solo.

**Che cosa osservare**

- Prima di collaudare passa in rassegna tutte le carte del mazzo e controlla che ognuna faccia scattare una regola.
- Mette le regole di sicurezza in cima senza aspettare l'incidente.
- Usa le parole della MC (sensore, attuatore, logica di controllo, feedback, anello chiuso) per spiegare una correzione.

**Consigli**

- Non svelate il trucco del sensore di luce nel corridoio: scoprire il ciclo guardando la lampada che lampeggia è il momento più utile.
- In classe vietate di cambiare la plancia durante il collaudo e chiedete un secondo collaudo con il mazzo rimescolato: si capisce che un collaudo riuscito non basta.

**Materiali**

- Da soli: un dispositivo con il browser, anche senza account.
- In classe: dal PDF le carte impianto, le carte sensore e attuatore, i cinque mazzi eventi, la plancia delle regole e il foglio del collaudo; segnalini per gli attuatori.

**Nella realtà:** Riconoscere sensore, logica e attuatore nel termostato di casa o nel cancello con la fotocellula.

## Limiti

Nessuna prova con studenti documentata finora. Per raccogliere dati: le cinque domande prima e dopo descritte in [[valutare-un-gioco]]. Esperienza, ciclo, ostacoli ed errore tipico sono ricostruiti con l'IA dal gioco pubblicato: vanno riletti dal docente.

## Collegamenti

- [[domotica-e-casa-intelligente]]: il concetto da studiare prima o dopo la partita
- [[sensori-e-attuatori]]: il concetto da studiare prima o dopo la partita
- Stesso motore: [[gioco-rover-su-marte|Rover su Marte]] · [[gioco-router-umani|Router umani]] · [[gioco-robot-in-pista|Robot in pista]] · [[gioco-duello-di-algoritmi|Duello di algoritmi]] · [[gioco-torneo-degli-ordinamenti|Torneo degli ordinamenti]]
- [[giochi-proftecnologia]]: tutti i giochi
