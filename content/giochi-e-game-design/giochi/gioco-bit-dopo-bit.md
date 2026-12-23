---
title: "Bit dopo bit"
tipo: gioco_didattico
area: game_design
disciplina: tecnologia
ordine_scolastico: secondaria_primo_grado
classe: 1
mc: MC-INF-1-01
motore: "Progressione a livelli"
durata: "30-40 minuti in più volte"
meccaniche: [P14, B09, B04, R03]
stato: da_validare
fonti: ["sito ProfTecnologIA, dati della sezione Giochi", "Book ProfTecnologIA, MC-INF-1-01"]
ultima_revisione: 2026-12-23
---

# Bit dopo bit

Il computer conosce solo 0 e 1, eppure scrive numeri, lettere e foto. Nove tappe su tre livelli: accendi le carte dei bit, decifra un messaggio in ASCII, colora un'immagine a pixel e calcola quanto pesa l'archivio fotografico della scuola.

**MicroCompetenza:** MC-INF-1-01 Il linguaggio binario: bit, byte e rappresentazione dei dati · **Classe:** 1ª · **Area:** Informatica · **Motore:** Progressione a livelli

**Gioca:** [Bit dopo bit nel Book](https://book.proftecnologia.it/giochi/bit-dopo-bit/) · **Remix:** [apri una copia nel Canvas](https://www.proftecnologia.it/giochi/game-design/progetta?remix=bit-dopo-bit)

## Che cosa si impara

- contare in binario e passare da binario a decimale e ritorno
- spiegare perché ogni bit in più raddoppia i numeri che si possono scrivere
- usare una tabella di codifica (ASCII) per trasformare lettere in numeri e numeri in lettere
- rappresentare un'immagine come righe di bit e un colore come tre byte RGB
- calcolare il peso di un testo o di un'immagine in byte, KB e MB
- capire che cosa fa la compressione di un file

**Errore tipico che il gioco fa emergere:** Andare per tentativi con i bit invece di partire dal più grande.

## Come si gioca

1. Parti dalla tappa 1.1: tocca le carte dei bit per accenderle finché la somma dei puntini fa il numero chiesto.
2. Ogni tappa ha 3-5 prove. Controlla la risposta: la spiegazione arriva subito, giusta o sbagliata.
3. Il pulsante Aiuto dà un suggerimento ma toglie la terza stella. Con almeno una stella si sblocca la tappa dopo.
4. Livello 2: decifra e scrivi lettere in codici di 8 bit con la tabella ASCII. Livello 3: colora pixel, mescola colori RGB, calcola il peso delle foto.
5. Le prove sbagliate tornano per prime la volta successiva: rigioca la tappa per prendere tutte le stelle.

- **Da soli** (1 studente, 30-40 minuti in più volte): Nove tappe da 3-5 minuti con stelle e sblocchi; gli errori tornano come ripasso alla volta successiva. I progressi restano sul dispositivo.
- **In classe con le carte dei bit** (tutta la classe, 3 lezioni da 20 minuti): Cinque studenti in fila con le carte da 16 a 1 puntino; poi messaggi segreti a coppie e disegni a pixel dettati.

## Perché funziona come gioco

- **Chi sei:** Apprendista che impara la lingua della macchina.
- **Missione:** Superare nove tappe: numeri, lettere e immagini scritti in bit.
- **Ciclo centrale:** Leggo la prova, accendo i bit o decifro, controllo e leggo la spiegazione.
- **Il gesto ripetuto:** Tocco una carta e la somma dei puntini cambia.
- **Che cosa rende difficile vincere:** Per la terza stella bisogna fare a meno dell'aiuto. A ogni livello lo stesso codice rappresenta una cosa nuova: numeri, lettere, poi immagini e colori.
- **Vittoria:** Tutte le tappe con almeno una stella; tre stelle senza aiuti.
- **Sconfitta:** Non si perde: le prove sbagliate spiegano il perché e tornano per prime la volta dopo.
- **Feedback:** Spiegazione subito dopo ogni risposta, giusta o sbagliata.

**Meccaniche:** [[meccaniche-motori#P14 Progressione a livelli|P14 Progressione a livelli]] · [[meccaniche-fondamenti#B09 Difficoltà crescente|B09 Difficoltà crescente]] · [[meccaniche-fondamenti#B04 Sconfitta che spiega|B04 Sconfitta che spiega]] · [[meccaniche-premi#R03 Stelle|R03 Stelle]]

**Tipologia:** [[tipologie-e-inquadrature#Puzzle e rompicapo|Puzzle e rompicapo]] · **Inquadratura:** Pannelli e carte · **Competenze trasversali:** pensiero computazionale, riflessione e autoregolazione

## In classe

- **Prima:** Nessuna spiegazione: cinque volontari con le carte dei bit davanti alla classe. Il docente dice un numero, la classe decide quali carte girare.
- **Durante:** Un livello per lezione: numeri, poi testo con i messaggi segreti a coppie, poi immagini con i disegni dettati. Chi finisce fa da controllore per un'altra coppia.
- **Dopo:** Il calcolo dell'archivio fotografico della scuola: quante foto ci stanno in una chiavetta? Poi confrontate il peso vero di una foto JPG con quello calcolato e parlate di compressione.

**Che cosa osservare**

- Converte da decimale a binario partendo dal bit più grande, senza andare per tentativi.
- Usa la parola codifica in modo corretto: una regola condivisa tra chi scrive e chi legge.
- Imposta il calcolo del peso di un file (pixel × bit ÷ 8) prima di fare i conti.

**Consigli**

- Lasciate le carte dei bit appese in aula per tutto il percorso: tornano utili anche per gli indirizzi IP e i colori.
- Per i più veloci: con 8 carte si arriva a 255. Chiedete perché un byte non arriva a 256.

**Materiali**

- Da soli: un dispositivo con il browser.
- In classe: le carte dei bit stampate su cartoncino (dal PDF), la tabella ASCII e le griglie 8 × 8 da colorare.

**Nella realtà:** Calcolare quante foto stanno in una chiavetta e confrontare con il peso vero di un JPG.

## Limiti

Nessuna prova con studenti documentata finora. Per raccogliere dati: le cinque domande prima e dopo descritte in [[valutare-un-gioco]]. Esperienza, ciclo, ostacoli ed errore tipico sono ricostruiti con l'IA dal gioco pubblicato: vanno riletti dal docente.

## Collegamenti

- [[analogico-e-digitale-il-segnale]]: il concetto da studiare prima o dopo la partita
- Stesso motore: [[gioco-torri-di-cubetti|Torri di cubetti]] · [[gioco-riga-e-compasso|Solo riga e compasso]]
- [[giochi-proftecnologia]]: tutti i giochi
