---
title: "Il sistema operativo a squadre"
tipo: gioco_didattico
area: game_design
disciplina: tecnologia
ordine_scolastico: secondaria_primo_grado
classe: 2
mc: MC-INF-2-01
motore: "Cooperativo asimmetrico"
durata: "10-15 minuti"
meccaniche: [P06, B02, B04, R03]
stato: da_validare
fonti: ["sito ProfTecnologIA, dati della sezione Giochi", "Book ProfTecnologIA, MC-INF-2-01"]
ultima_revisione: 2026-12-23
---

# Il sistema operativo a squadre

Il kernel sei tu: arrivano le richieste dei programmi e decidi, un tempo alla volta, chi usa la CPU, chi entra in memoria, che cosa fa il disco e chi stampa. Il programma in primo piano non deve mai bloccarsi.

**MicroCompetenza:** MC-INF-2-01 Il sistema operativo: chi gestisce le risorse del computer · **Classe:** 2ª · **Area:** Informatica · **Motore:** Cooperativo asimmetrico

**Gioca:** [Il sistema operativo a squadre nel Book](https://book.proftecnologia.it/giochi/sistema-operativo-a-squadre/) · **Remix:** [apri una copia nel Canvas](https://www.proftecnologia.it/giochi/game-design/progetta?remix=sistema-operativo-a-squadre)

## Che cosa si impara

- le quattro funzioni del sistema operativo: processi, memoria, file system, periferiche
- perché il multitasking divide il tempo della CPU a turni brevi
- che cosa succede quando la RAM è piena e a che cosa serve la memoria virtuale
- perché le periferiche hanno una coda e un driver

**Errore tipico che il gioco fa emergere:** Finire un programma alla volta invece di alternare la CPU.

## Come si gioca

1. Arriva una richiesta: in Memoria le dai i suoi blocchi di RAM, poi il Disco carica il programma.
2. In CPU scegli chi lavora nel prossimo tempo: uno solo alla volta, a turni.
3. Il programma in primo piano deve avere spesso il suo turno: se resta fermo 2 tempi si blocca.
4. Quando un programma ha finito, liberi la sua memoria; i documenti vanno in coda di stampa, uno alla volta.
5. Tre stelle: nessuna richiesta in ritardo, al massimo 2 scatti, al massimo 3 errori di gestione.

- **Da soli** (1 studente, 10-15 minuti): Una giornata in tre sessioni (compiti, gioco, videochiamata): passi tra le viste CPU, Memoria, Disco e Periferiche e servi tutte le richieste in tempo.
- **In classe con le carte** (squadre di 4 più il docente, 12-15 minuti a sessione): Ruoli CPU, Memoria, Disco e Periferiche: ognuno vede solo le sue carte richiesta e la sua plancia, e ci si coordina a voce. Il docente fa l'Utente.

## Perché funziona come gioco

- **Chi sei:** Il kernel; in classe, ognuno è un reparto del sistema operativo.
- **Missione:** Servire tutti i programmi senza far bloccare quello in primo piano.
- **Ciclo centrale:** Arriva una richiesta, assegno memoria, disco, CPU e stampa, avanzo di un tempo, controllo le scadenze.
- **Il gesto ripetuto:** Do un tempo di CPU a un programma e la sua barra avanza.
- **Che cosa rende difficile vincere:** Un solo programma alla volta usa la CPU e le scadenze si accavallano. Le richieste si infittiscono finché la memoria non basta più.
- **Vittoria:** Tre stelle: nessuna richiesta in ritardo, al massimo 2 scatti, al massimo 3 errori di gestione.
- **Sconfitta:** Scatti e ritardi: la striscia della CPU mostra il tempo assegnato male.
- **Feedback:** La striscia della CPU e lo stato della memoria a ogni tempo.

**Meccaniche:** [[meccaniche-motori#P06 Cooperativo asimmetrico|P06 Cooperativo asimmetrico]] · [[meccaniche-fondamenti#B02 Turni|B02 Turni]] · [[meccaniche-fondamenti#B04 Sconfitta che spiega|B04 Sconfitta che spiega]] · [[meccaniche-premi#R03 Stelle|R03 Stelle]]

**Tipologia:** [[tipologie-e-inquadrature#Simulazione e gestionale|Simulazione e gestionale]] · **Inquadratura:** Pannelli e carte · **Competenze trasversali:** collaborazione, pianificazione

## In classe

- **Prima:** Dopo la lezione sulle funzioni del sistema operativo. Ripassate che cosa fanno CPU, RAM e disco, e che cos'è un processo.
- **Durante:** Il docente annuncia le richieste tempo per tempo; ogni ruolo agisce sulla sua plancia e chiama gli altri con le parole giuste: «pronto», «chiuso», «libera», «in coda».
- **Dopo:** Si confrontano le strisce della CPU delle squadre. Discussione: perché un computer «lento» ha spesso la memoria piena? A che cosa serve un driver?

**Che cosa osservare**

- Alterna la CPU tra il primo piano e gli altri programmi invece di finirne uno alla volta.
- Libera la memoria appena un programma è chiuso e sposta sul disco un programma fermo quando la RAM serve.
- Guarda le scadenze e dà precedenza a chi ha meno tempo, anche nella coda del disco.

**Consigli**

- Chi dà la CPU sempre al programma in primo piano lo tiene reattivo ma fa ritardare tutti gli altri: chiedete che cosa fa quel programma mentre aspetta l'utente.
- Collegate il gioco al telefono degli studenti: app in background, memoria piena, aggiornamenti che partono durante una videochiamata.

**Materiali**

- Da soli: un dispositivo con il browser.
- In classe: per ogni squadra le quattro plance di ruolo e le carte richiesta della sessione; per il docente la tabella dell'Utente, stampate dal PDF.

**Nella realtà:** Spiegare perché un computer «lento» ha spesso la memoria piena.

## Limiti

Nessuna prova con studenti documentata finora. Per raccogliere dati: le cinque domande prima e dopo descritte in [[valutare-un-gioco]]. Esperienza, ciclo, ostacoli ed errore tipico sono ricostruiti con l'IA dal gioco pubblicato: vanno riletti dal docente.

## Collegamenti

- [[elettronica-di-base]]: il concetto da studiare prima o dopo la partita
- Stesso motore: [[gioco-pezzo-misterioso|Il pezzo misterioso]] · [[gioco-quadro-guasto|Il quadro guasto]] · [[gioco-campione-misterioso|Il campione misterioso]] · [[gioco-casa-in-panne|Casa in panne]] · [[gioco-sala-controllo|Sala controllo]] · [[gioco-centrale-operativa|Centrale operativa]]
- [[giochi-proftecnologia]]: tutti i giochi
