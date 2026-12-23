---
title: "La commessa"
tipo: gioco_didattico
area: game_design
disciplina: tecnologia
ordine_scolastico: secondaria_primo_grado
classe: 3
mc: MC-DIS-3-02
motore: "IA come cliente"
durata: "12-15 minuti"
meccaniche: [P13, P08, B05, B04, R03]
stato: da_validare
fonti: ["sito ProfTecnologIA, dati della sezione Giochi", "Book ProfTecnologIA, MC-DIS-3-02"]
ultima_revisione: 2026-12-23
---

# La commessa

Il tuo studio riceve una commessa: un supporto per telefono da stampare in 3D, una targhetta o un porta-pennarelli da tagliare al laser. Il cliente spiega a metà e poi cambia idea due volte: chi ha disegnato con parametri e vincoli cambia un numero, chi ha scritto le misure a mano rifà.

**MicroCompetenza:** MC-DIS-3-02 Disegno CAD e progettazione digitale · **Classe:** 3ª · **Area:** Disegno tecnico · **Motore:** IA come cliente

**Gioca:** [La commessa nel Book](https://book.proftecnologia.it/giochi/la-commessa/) · **Remix:** [apri una copia nel Canvas](https://www.proftecnologia.it/giochi/game-design/progetta?remix=la-commessa)

## Che cosa si impara

- scoprire i requisiti nascosti di un progetto facendo domande al cliente e misurando l’oggetto vero
- disegnare con primitive, quote, layer, griglia e snap, specchia e serie
- usare parametri e vincoli perché il disegno si aggiorni da solo quando una misura cambia
- scegliere layer e formato del file per la macchina: STL per la stampa 3D, DXF o SVG per il taglio laser, con il gioco giusto per fori e fessure

**Errore tipico che il gioco fa emergere:** Scrivere le misure a mano, senza collegarle a parametri.

## Come si gioca

1. Scegli la commessa: supporto per telefono, targhetta del laboratorio o porta-pennarelli della lavagna.
2. Leggi il brief e fai qualche domanda al cliente: ogni domanda costa 10 minuti, e certe misure le scopri solo chiedendo.
3. Disegna i pezzi sul layer giusto e sistema le quote: un numero scritto a mano costa poco, una quota collegata a un parametro di più, ma poi si aggiorna da sola.
4. Consegna il file nel formato che la macchina legge: il collaudo controlla ogni requisito con la sua tolleranza.
5. Il cliente cambia idea due volte e hai 20 minuti ogni volta. Tre stelle per primo collaudo, cambi assorbiti e disegno che regge la prova del tempo.

- **Da soli** (1 studente, 12-15 minuti): Sul computer o sul tablet: domande a un cliente simulato, un piccolo CAD con quote, parametri, layer, specchia e serie, la consegna del file e due cambi di idea con poco tempo.
- **In classe, il docente fa il cliente** (squadre da 2-3, 55 minuti): Il docente legge il brief e risponde alle domande dalla scheda segreta; le squadre disegnano su carta millimetrata con la tabella delle quote. Collaudo con le tolleranze e due cambi di idea. Tutto si stampa dal PDF.

## Perché funziona come gioco

- **Chi sei:** Progettista.
- **Missione:** Consegnare un file che la macchina può produrre e che regge ai cambi.
- **Ciclo centrale:** Leggo il brief, faccio domande, disegno, consegno, il cliente cambia idea, aggiorno.
- **Il gesto ripetuto:** Cambio un parametro e le quote collegate si aggiornano.
- **Che cosa rende difficile vincere:** Domandare costa tempo, ma non domandare costa errori; poi il cliente cambia idea. Chi ha collegato le misure ai parametri aggiorna in fretta.
- **Vittoria:** Tre stelle: primo collaudo, cambi assorbiti, disegno che regge la prova del tempo.
- **Sconfitta:** Un requisito non torna: il collaudo indica la quota e la sua tolleranza.
- **Feedback:** Il collaudo requisito per requisito.

**Meccaniche:** [[meccaniche-motori#P13 Master simulato|P13 Master simulato]] · [[meccaniche-motori#P08 Sandbox di progetto|P08 Sandbox di progetto]] · [[meccaniche-fondamenti#B05 Feedback immediato|B05 Feedback immediato]] · [[meccaniche-fondamenti#B04 Sconfitta che spiega|B04 Sconfitta che spiega]] · [[meccaniche-premi#R03 Stelle|R03 Stelle]]

**Tipologia:** [[tipologie-e-inquadrature#Sandbox e sopravvivenza|Sandbox e sopravvivenza]] · **Inquadratura:** Pannelli e carte · **Competenze trasversali:** comunicare e argomentare, creatività e progettazione, problem solving

## In classe

- **Prima:** Dopo la scheda ESPLORA sul CAD e sui formati dei file. Scegliete una commessa per tutta la classe; stampate il foglio di progetto e la carta millimetrata per ogni squadra, tenete per voi la scheda segreta e quella di collaudo.
- **Durante:** Brief letto a voce, poi tre gettoni domanda per squadra con le risposte lette dalla scheda per tutti. Venti minuti di disegno con la tabella delle quote (numero o formula), collaudo, primo cambio di idea con 5 minuti veri, secondo collaudo, secondo cambio, terzo collaudo.
- **Dopo:** Prova del tempo: annunciate un’ultima misura nuova e chiedete le quote in un minuto, senza ridisegnare. Discussione: quale domanda ha scoperto di più? Quali quote avreste dovuto collegare? Che cosa fa il CAD che la carta non fa?

**Che cosa osservare**

- Lo studente sceglie domande che fanno misurare o vedere l’oggetto vero invece di domande sul colore o sul prezzo.
- Collega le quote che dipendono da misure incerte (telefono, scritta, pennarelli) e usa centro, specchia e serie invece di calcolare le posizioni a mano.
- Dopo un cambio aggiorna prima i parametri, controlla layer e formato del file e spiega il perché del gioco nei fori.

**Consigli**

- Il momento più ricco è il primo collaudo fallito: fate leggere a voce il perché di ogni requisito e chiedete quale domanda l’avrebbe evitato.
- Il tempo in minuti è un modello del gioco. Clienti e oggetti sono inventati, le misure sono esempi realistici; i clienti sono simulati con frasi preparate, senza intelligenza artificiale.

**Materiali**

- Da soli: un dispositivo con il browser, anche senza account.
- In classe: per ogni squadra il foglio di progetto, la carta millimetrata e le carte formato; per il docente la scheda segreta del cliente e la scheda di collaudo.

**Nella realtà:** Modellare con un CAD un piccolo oggetto misurato dal vero.

## Limiti

Nessuna prova con studenti documentata finora. Per raccogliere dati: le cinque domande prima e dopo descritte in [[valutare-un-gioco]]. Esperienza, ciclo, ostacoli ed errore tipico sono ricostruiti con l'IA dal gioco pubblicato: vanno riletti dal docente.

## Collegamenti

- [[cad-disegno-assistito-dal-computer]]: il concetto da studiare prima o dopo la partita
- [[giochi-proftecnologia]]: tutti i giochi
