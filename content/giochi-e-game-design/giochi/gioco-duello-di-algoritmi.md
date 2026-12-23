---
title: "Duello di algoritmi"
tipo: gioco_didattico
area: game_design
disciplina: tecnologia
ordine_scolastico: secondaria_primo_grado
classe: 2
mc: MC-DIG-2-01
motore: "Programmazione simultanea"
durata: "10-15 minuti"
meccaniche: [P04, B09, B04, R03]
stato: da_validare
fonti: ["sito ProfTecnologIA, dati della sezione Giochi", "Book ProfTecnologIA, MC-DIG-2-01"]
ultima_revisione: 2026-12-23
---

# Duello di algoritmi

Programmi il bot Bit con blocchi da incastrare: eventi, cicli, scelte con i sensori e variabili. Poi il tuo programma gira nello stesso momento di quello del bot avversario, turno per turno: gemme da raccogliere, trappole, scontri. Se perdi, il bug lo trovi nella traccia di esecuzione.

**MicroCompetenza:** MC-DIG-2-01 Coding con linguaggi a blocchi · **Classe:** 2ª · **Area:** Digitale · **Motore:** Programmazione simultanea

**Gioca:** [Duello di algoritmi nel Book](https://book.proftecnologia.it/giochi/duello-di-algoritmi/) · **Remix:** [apri una copia nel Canvas](https://www.proftecnologia.it/giochi/game-design/progetta?remix=duello-di-algoritmi)

## Che cosa si impara

- far partire un programma da un evento e mettere i blocchi nella sequenza giusta
- usare i cicli «ripeti N» e «per sempre» al posto di blocchi ripetuti
- far decidere il programma con «se… allora… altrimenti» e i sensori, anche una scelta dentro l'altra
- leggere una variabile e una traccia di esecuzione per trovare e correggere un bug

**Errore tipico che il gioco fa emergere:** Riscrivere tutto dopo una sconfitta invece di cercare il primo turno sbagliato.

## Come si gioca

1. Guarda l'arena: gemme, muri, trappole, dove parte Bit e dove parte il bot avversario, con la sua tendenza.
2. Incastra i blocchi sotto «quando inizia»: azioni, cicli e scelte con i sensori, senza superare il limite di blocchi.
3. Premi Esegui: i due programmi girano insieme per un numero fisso di turni. Ogni azione dura un turno, le domande ai sensori no.
4. Se perdi, la traccia ti mostra turno per turno quale blocco lavorava e che cosa rispondevano i sensori: trova il primo turno sbagliato e correggi.
5. Cinque duelli con un'idea nuova ciascuno (ciclo, scelta, scelte annidate, avversario vicino, energia). Tre stelle alla fine.

- **Da soli** (1 studente, 10-15 minuti): Sul computer o sul tablet: cinque duelli contro avversari diversi, tre prove ciascuno, con la traccia di esecuzione per il debug.
- **In classe, squadre in duello** (squadre da 3-4, 50 minuti): Due squadre scrivono il programma del proprio bot con i blocchi di carta; l'arbitro esegue i due programmi insieme sulla plancia, turno per turno, e ogni squadra compila la scheda traccia per il debug.

## Perché funziona come gioco

- **Chi sei:** Programmatore del bot Bit.
- **Missione:** Raccogliere le gemme che servono, prima del bot avversario, con un programma a blocchi.
- **Ciclo centrale:** Studio l'arena, incastro i blocchi, eseguo, leggo la traccia, correggo.
- **Il gesto ripetuto:** Incastro un blocco e il programma cambia forma.
- **Che cosa rende difficile vincere:** Il programma si scrive prima e deve reggere le mosse dell'avversario con pochi blocchi. Ogni duello chiede un'idea nuova.
- **Vittoria:** Bit raccoglie le gemme richieste entro i turni del duello; tre stelle alla fine.
- **Sconfitta:** Duello perso: la traccia mostra il blocco e il sensore di ogni turno.
- **Feedback:** La traccia di esecuzione turno per turno.

**Meccaniche:** [[meccaniche-motori#P04 Programmazione simultanea|P04 Programmazione simultanea]] · [[meccaniche-fondamenti#B09 Difficoltà crescente|B09 Difficoltà crescente]] · [[meccaniche-fondamenti#B04 Sconfitta che spiega|B04 Sconfitta che spiega]] · [[meccaniche-premi#R03 Stelle|R03 Stelle]]

**Tipologia:** [[tipologie-e-inquadrature#Puzzle e rompicapo|Puzzle e rompicapo]] · **Inquadratura:** Vista dall'alto · **Competenze trasversali:** pensiero computazionale, problem solving, riflessione e autoregolazione

## In classe

- **Prima:** Dopo una lezione su sequenza, ciclo, selezione e variabile. Fate eseguire a voce alla classe un programma di quattro blocchi sulla plancia 1, per provare la regola «le domande non costano un turno».
- **Durante:** Le squadre scrivono il programma e una frase che lo spiega; poi non si tocca più. L'arbitro legge i due programmi insieme, turno per turno, e i segretari compilano la scheda traccia.
- **Dopo:** Ogni squadra cerchia sulla traccia il primo turno sbagliato, cambia un blocco solo e rigioca. Poi il compito di realtà della scheda: un programma a blocchi al computer con punteggio e feedback.

**Che cosa osservare**

- Usa un ciclo quando vede un pezzo che si ripete, invece di aggiungere blocchi uno dopo l'altro.
- Davanti a una sconfitta cerca nella traccia il primo turno sbagliato e il blocco responsabile, invece di riscrivere tutto.
- Sa dire che un programma giusto da solo può sbagliare insieme a quello di un altro, e usa il sensore «avversario vicino».

**Consigli**

- Il linguaggio del gioco è semplificato: dite subito che le stesse strutture (evento, ciclo, scelta, variabile) si ritrovano in qualunque linguaggio a blocchi che userete al computer.
- Se una squadra vince al primo colpo, chiedetele di prevedere a voce, prima di eseguire, in quale turno il suo bot incontrerà l'avversario.

**Materiali**

- Da soli: un dispositivo con il browser.
- In classe: per ogni squadra un set di blocchi ritagliati, una scheda traccia e un segnalino-bot con una freccia; per ogni duello una plancia (meglio in A3) e una decina di gettoni-gemma; la tabella di arbitraggio per il docente.

**Nella realtà:** Un programma a blocchi al computer con punteggio e feedback.

## Limiti

Nessuna prova con studenti documentata finora. Per raccogliere dati: le cinque domande prima e dopo descritte in [[valutare-un-gioco]]. Esperienza, ciclo, ostacoli ed errore tipico sono ricostruiti con l'IA dal gioco pubblicato: vanno riletti dal docente.

## Collegamenti

- [[coding-e-programmazione-a-blocchi]]: il concetto da studiare prima o dopo la partita
- Stesso motore: [[gioco-rover-su-marte|Rover su Marte]] · [[gioco-router-umani|Router umani]] · [[gioco-fabbrica-se-allora|La fabbrica SE-ALLORA]] · [[gioco-robot-in-pista|Robot in pista]] · [[gioco-torneo-degli-ordinamenti|Torneo degli ordinamenti]]
- [[giochi-proftecnologia]]: tutti i giochi
