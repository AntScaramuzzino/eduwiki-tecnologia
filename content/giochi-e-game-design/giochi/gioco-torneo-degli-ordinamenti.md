---
title: "Torneo degli ordinamenti"
tipo: gioco_didattico
area: game_design
disciplina: tecnologia
ordine_scolastico: secondaria_primo_grado
classe: 1
mc: MC-INF-1-02
motore: "Programmazione simultanea"
durata: "10-15 minuti"
meccaniche: [P04, P17, B09, B04, R03]
stato: da_validare
fonti: ["sito ProfTecnologIA, dati della sezione Giochi", "Book ProfTecnologIA, MC-INF-1-02"]
ultima_revisione: 2026-12-23
---

# Torneo degli ordinamenti

Componi in pseudocodice l'algoritmo della tua squadra: scegli la strategia, la condizione del «se», quando fermare il ciclo. Poi il tuo algoritmo e quelli di tre squadre avversarie partono insieme sulla stessa fila di carte e si contano i passi, confronti e scambi. File quasi in ordine, al contrario, mescolate: il migliore dipende dai dati.

**MicroCompetenza:** MC-INF-1-02 Algoritmi e pensiero computazionale · **Classe:** 1ª · **Area:** Informatica · **Motore:** Programmazione simultanea

**Gioca:** [Torneo degli ordinamenti nel Book](https://book.proftecnologia.it/giochi/torneo-degli-ordinamenti/) · **Remix:** [apri una copia nel Canvas](https://www.proftecnologia.it/giochi/game-design/progetta?remix=torneo-degli-ordinamenti)

## Che cosa si impara

- scrivere un algoritmo preciso con sequenza, selezione (se… allora) e iterazione (ripeti finché…)
- trovare un bug in un algoritmo seguendolo passo per passo
- confrontare algoritmi diversi contando i passi (confronti e scambi)
- scegliere l'algoritmo in base ai dati: fila quasi in ordine, al contrario, mescolata; ricerca una per una o dimezzando

**Errore tipico che il gioco fa emergere:** Usare sempre la strategia che ha già vinto, senza guardare i dati.

## Come si gioca

1. Guarda la fila di partenza: è quasi in ordine, al contrario, mescolata? Leggi anche gli algoritmi delle squadre avversarie.
2. Scegli una strategia e completa il suo pseudocodice: la condizione del «se», quando fermare il ciclo, quali carte confrontare.
3. Premi Via!: tutti gli algoritmi partono insieme. Ogni passo, un confronto o uno scambio, dura lo stesso tempo.
4. Vinci se la fila finisce in ordine (o trovi il numero giusto) con meno passi di tutte le altre squadre. Se perdi, l'elenco dei passi mostra dove.
5. Sei gare con un'idea nuova ciascuna (scambi tra vicini, scelta del minimo, inserimento, ricerca dimezzando, fila mescolata). Tre stelle alla fine.

- **Da soli** (1 studente, 10-15 minuti): Sul computer o sul tablet: sei gare contro tre squadre simulate, tre prove ciascuna, con l'elenco dei passi per trovare il bug.
- **In classe, squadre in fila** (4 squadre da 7-10, 50 minuti): In ogni squadra gli studenti fanno la fila con i cartellini, un direttore legge l'algoritmo e un contapassi segna confronti e scambi; a ogni battito di mani tutte le squadre fanno un passo insieme.

## Perché funziona come gioco

- **Chi sei:** Autore dell'algoritmo della squadra.
- **Missione:** Ordinare la fila con meno passi di tutti.
- **Ciclo centrale:** Guardo la fila, scelgo la strategia, completo lo pseudocodice, avvio, conto i passi.
- **Il gesto ripetuto:** Cambio la condizione del «se» e l'algoritmo si comporta in un altro modo.
- **Che cosa rende difficile vincere:** La strategia migliore dipende da come è messa la fila, e ogni passo si conta. Ogni gara porta un'idea nuova, fino alla fila mescolata.
- **Vittoria:** La fila è in ordine, o il numero trovato, con meno passi delle altre squadre; tre stelle alla fine.
- **Sconfitta:** Fila in disordine o troppi passi: l'elenco dei passi mostra la riga sbagliata.
- **Feedback:** Tutti gli algoritmi avanzano insieme e si contano i passi.

**Meccaniche:** [[meccaniche-motori#P04 Programmazione simultanea|P04 Programmazione simultanea]] · [[meccaniche-motori#P17 Squadre|P17 Squadre]] · [[meccaniche-fondamenti#B09 Difficoltà crescente|B09 Difficoltà crescente]] · [[meccaniche-fondamenti#B04 Sconfitta che spiega|B04 Sconfitta che spiega]] · [[meccaniche-premi#R03 Stelle|R03 Stelle]]

**Tipologia:** [[tipologie-e-inquadrature#Puzzle e rompicapo|Puzzle e rompicapo]] · **Inquadratura:** Schermata fissa · **Competenze trasversali:** pensiero computazionale, collaborazione, riflessione e autoregolazione

## In classe

- **Prima:** Dopo una lezione su sequenza, selezione e iterazione. Fate ordinare a voce cinque cartellini alla lavagna seguendo «se la sinistra è più grande, scambiale», contando i passi.
- **Durante:** Ogni squadra sceglie una carta strategia, cerchia i pezzi e scrive una previsione dei passi; poi l'algoritmo non si tocca più. A ogni battito ogni squadra fa un passo solo, il contapassi segna.
- **Dopo:** Alla lavagna una tabella file × strategie con i passi di ogni gara. Poi il compito di realtà della scheda: l'algoritmo per ordinare i 64 iscritti al torneo della scuola, contando i confronti.

**Che cosa osservare**

- Guarda la forma della fila prima di scegliere la strategia, invece di usare sempre quella che ha già vinto.
- Davanti a una fila rimasta in disordine segue l'algoritmo passo per passo e trova la riga sbagliata (la condizione, il ciclo).
- Sa dire perché la ricerca dimezzando funziona solo se la fila è in ordine.

**Consigli**

- Il conteggio dei passi è un modello semplice: un confronto o uno scambio valgono un passo. Ditelo subito, prima che qualcuno contesti un pareggio.
- Se una squadra vince al primo colpo, chiedetele di prevedere a voce, prima della gara successiva, chi arriverà ultimo e perché.

**Materiali**

- Da soli: un dispositivo con il browser.
- In classe: per ogni squadra un set di cartellini della gara, le carte strategia e una scheda contapassi; per il docente la tabella di arbitraggio e un battito di mani per dare il tempo.

**Nella realtà:** L'algoritmo per ordinare i 64 iscritti al torneo della scuola.

## Limiti

Nessuna prova con studenti documentata finora. Per raccogliere dati: le cinque domande prima e dopo descritte in [[valutare-un-gioco]]. Esperienza, ciclo, ostacoli ed errore tipico sono ricostruiti con l'IA dal gioco pubblicato: vanno riletti dal docente.

## Collegamenti

- [[algoritmo-e-diagrammi-di-flusso]]: il concetto da studiare prima o dopo la partita
- [[pensiero-computazionale]]: il concetto da studiare prima o dopo la partita
- Stesso motore: [[gioco-rover-su-marte|Rover su Marte]] · [[gioco-router-umani|Router umani]] · [[gioco-fabbrica-se-allora|La fabbrica SE-ALLORA]] · [[gioco-robot-in-pista|Robot in pista]] · [[gioco-duello-di-algoritmi|Duello di algoritmi]]
- [[giochi-proftecnologia]]: tutti i giochi
