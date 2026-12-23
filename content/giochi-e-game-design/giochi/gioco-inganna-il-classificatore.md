---
title: "Inganna il classificatore"
tipo: gioco_didattico
area: game_design
disciplina: tecnologia
ordine_scolastico: secondaria_primo_grado
classe: 3
mc: MC-INF-3-02
motore: "IA come avversario"
durata: "15 minuti"
meccaniche: [P13, B04, B05, R03]
stato: da_validare
fonti: ["sito ProfTecnologIA, dati della sezione Giochi", "Book ProfTecnologIA, MC-INF-3-02"]
ultima_revisione: 2026-12-23
---

# Inganna il classificatore

Alleni una vera piccola macchina che riconosce due animali della serra scegliendo pochi esempi, e vedi il confine che impara. L'Ombra cerca gli animali che la ingannano; poi tocca a te ingannare due macchine allenate male e scoprire il bias.

**MicroCompetenza:** MC-INF-3-02 Machine learning e intelligenza artificiale: come imparano le macchine · **Classe:** 3ª · **Area:** Informatica · **Motore:** IA come avversario

**Gioca:** [Inganna il classificatore nel Book](https://book.proftecnologia.it/giochi/inganna-il-classificatore/) · **Remix:** [apri una copia nel Canvas](https://www.proftecnologia.it/giochi/game-design/progetta?remix=inganna-il-classificatore)

## Che cosa si impara

- distinguere dati di addestramento, dati di test ed etichette, e calcolare l'accuratezza
- scegliere esempi bilanciati e vicini al confine, e riconoscere l'effetto di un'etichetta sbagliata o di un caso raro (overfitting)
- trovare gli esempi che ingannano un classificatore e usarli per migliorarlo
- riconoscere il bias: dati non rappresentativi e coincidenze nei dati che la macchina prende per regole

**Errore tipico che il gioco fa emergere:** Scegliere solo esempi tipici e dare la colpa alle etichette.

## Come si gioca

1. Dal quaderno della biologa scegli 6 animali e dai l'etichetta: chi visita i fiori è un Ronzo, chi rosicchia le foglie è un Rosicchio.
2. La macchina calcola il Ronzo medio e il Rosicchio medio e dà a ogni animale l'etichetta della media più vicina: sul piano vedi il confine.
3. La biologa la prova con 12 animali mai visti; poi l'Ombra presenta i 4 animali più difficili. Aggiungi 2 esempi e l'Ombra riattacca.
4. Ruoli invertiti: con i cursori costruisci animali per ingannare due macchine dell'Ombra (5 prove ciascuna) e scegli perché sbagliano.
5. Tre stelle: almeno 11 su 12 nella prova, al massimo 1 inganno al secondo attacco, tutte e due le macchine dell'Ombra smascherate.

- **Da soli** (1 studente, 15 minuti): Sul computer o sul tablet: allena la macchina con 6 esempi, difendila dall'Ombra, poi inganna due macchine allenate male.
- **In classe con la plancia** (squadre da 3-4, a coppie, 50 minuti): Una squadra allena la macchina a mano con medie e righello, l'altra sceglie le carte sfida per ingannarla; poi si scambiano i ruoli. Tutto si stampa dal PDF.

## Perché funziona come gioco

- **Chi sei:** Addestratore di una piccola macchina, poi chi la inganna.
- **Missione:** Allenare un classificatore che regge agli attacchi e smascherare quelli allenati male.
- **Ciclo centrale:** Scelgo esempi, guardo il confine, provo la macchina, subisco l'attacco, aggiungo esempi.
- **Il gesto ripetuto:** Aggiungo un esempio e il confine si sposta.
- **Che cosa rende difficile vincere:** Con pochi esempi bisogna coprire anche i casi di confine. Poi il ruolo si rovescia: si attaccano le macchine dell'Ombra con cinque prove.
- **Vittoria:** Tre stelle: almeno 11 su 12 nella prova, al massimo 1 inganno al secondo attacco, due macchine smascherate.
- **Sconfitta:** La macchina viene ingannata: si vede quale zona del piano era senza esempi.
- **Feedback:** Il confine disegnato sul piano, che cambia a ogni esempio.

**Meccaniche:** [[meccaniche-motori#P13 Master simulato|P13 Master simulato]] · [[meccaniche-fondamenti#B04 Sconfitta che spiega|B04 Sconfitta che spiega]] · [[meccaniche-fondamenti#B05 Feedback immediato|B05 Feedback immediato]] · [[meccaniche-premi#R03 Stelle|R03 Stelle]]

**Tipologia:** [[tipologie-e-inquadrature#Puzzle e rompicapo|Puzzle e rompicapo]] · **Inquadratura:** Pannelli e carte · **Competenze trasversali:** problem solving, comunicare e argomentare, riflessione e autoregolazione

## In classe

- **Prima:** Dopo la lettura della scheda ESPLORA della MC. Stampate una serie di carte e una plancia per squadra; la tabella di arbitraggio resta al docente.
- **Durante:** Gli Allenatori scelgono 6 carte, calcolano le due medie, tracciano l'asse del segmento e scrivono la loro regola. L'Ombra sceglie 4 carte sfida; il docente arbitra con la tabella. Riparazione con 2 esempi, nuovo attacco, poi cambio di ruoli.
- **Dopo:** Le squadre provano a ingannare Vaglio-S e Vaglio-L e scrivono la causa. Discussione: dove abbiamo visto nella vita reale dati sbilanciati o coincidenze diventate regole? Chi ne paga le conseguenze?

**Che cosa osservare**

- Lo studente sceglie esempi di tutti e due i tipi e vicini al confine, non solo gli animali più tipici.
- Dopo un attacco insegna proprio gli esempi che hanno ingannato la macchina.
- Davanti a una macchina che sbaglia guarda i dati di addestramento prima di dare la colpa alle etichette.

**Consigli**

- Lasciate che qualcuno insegni il Ronzo gigante o un animale sul sasso: l'errore che ne segue è il modo migliore per parlare di overfitting ed etichette.
- Ricordate che il mondo della serra è inventato e la macchina è semplificata: serve a capire le idee che valgono anche per i sistemi veri, che usano molte più caratteristiche ed esempi.

**Materiali**

- Da soli: un dispositivo con il browser, anche senza account.
- In classe: carte del quaderno, plancia del piano, scheda della squadra, carte sfida e dati delle macchine dell'Ombra; tabella di arbitraggio per il docente. Un righello per squadra.

**Nella realtà:** Cercare casi veri in cui dati sbilanciati o coincidenze sono diventati regole.

## Limiti

Nessuna prova con studenti documentata finora. Per raccogliere dati: le cinque domande prima e dopo descritte in [[valutare-un-gioco]]. Esperienza, ciclo, ostacoli ed errore tipico sono ricostruiti con l'IA dal gioco pubblicato: vanno riletti dal docente.

## Collegamenti

- [[intelligenza-artificiale-a-scuola]]: il concetto da studiare prima o dopo la partita
- [[giochi-proftecnologia]]: tutti i giochi
