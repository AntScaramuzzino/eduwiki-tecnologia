---
title: "Cavi e consorzi"
tipo: gioco_didattico
area: game_design
disciplina: tecnologia
ordine_scolastico: secondaria_primo_grado
classe: 3
mc: MC-COM-3-05
motore: "Mercato e negoziazione"
durata: "12-15 minuti"
meccaniche: [P05, B08, B10, B04, R03]
stato: da_validare
fonti: ["sito ProfTecnologIA, dati della sezione Giochi", "Book ProfTecnologIA, MC-COM-3-05"]
ultima_revisione: 2026-12-23
---

# Cavi e consorzi

Per otto anni guidi il consorzio di Aurora, una regione con tanti utenti e pochi cavi vecchi. Tratti quote di cavi sottomarini con consorzi che cercano cose diverse, scegli dove costruire data center e un punto di interscambio, e prepari la rete contro ancore, terremoti, guasti e picchi di traffico annunciati dal bollettino.

**MicroCompetenza:** MC-COM-3-05 Reti globali, internet e infrastrutture · **Classe:** 3ª · **Area:** Comunicazioni e Trasporti · **Motore:** Mercato e negoziazione

**Gioca:** [Cavi e consorzi nel Book](https://book.proftecnologia.it/giochi/cavi-e-consorzi/) · **Remix:** [apri una copia nel Canvas](https://www.proftecnologia.it/giochi/game-design/progetta?remix=cavi-e-consorzi)

## Che cosa si impara

- descrivere internet come rete di reti fatta di infrastrutture fisiche: cavi sottomarini, dorsali, stazioni di approdo, data center, punti di interscambio
- calcolare la latenza di un percorso dalla lunghezza della fibra (200 km per millisecondo) e dai salti, e distinguerla dalla banda
- progettare la ridondanza: una seconda strada serve solo se passa da un corridoio diverso
- capire chi possiede e paga i cavi, e perché la posizione di cavi e data center conta per costi, energia e sovranità digitale

**Errore tipico che il gioco fa emergere:** Confondere latenza e banda, e chiamare ridondanza due cavi nello stesso corridoio.

## Come si gioca

1. Ogni anno i consorzi offrono quote di cavi: tratta, quota, latenza, prezzo e una frase che dice che cosa cercano. Accetti il listino, chiedi uno sconto o offri uno scambio (approdo, porta nell'IXP, spazio nel data center): se è la cosa giusta il prezzo scende, se no il consorzio si ritira e torna più caro.
2. Un cantiere all'anno: punto di interscambio (IXP) ad Aurora, data center ad Aurora (vicino ma caldo, energia cara) o a Nordia (freddo e rinnovabile, ma lontano).
3. Il traffico prende la strada più veloce: latenza = km di fibra ÷ 200 + 3 ms per salto. Se i cavi sono pieni, il resto fa la coda. Quote e cantieri funzionano dall'anno dopo: il riquadro «L'anno prossimo» mostra l'effetto delle scelte.
4. Il bollettino annuncia l'evento dell'anno dopo: ancora nello Stretto o davanti alle Isole, terremoto sottomarino, guasto in un data center, ondata di caldo, picco di traffico.
5. Alla fine tre stelle: rete veloce negli ultimi due anni (latenza media ≤ 16 ms e 95 % del traffico servito), rete ridondante (nessuna regione mai isolata, Isole collegate), conti solidi (cassa ≥ 120 crediti).

- **Da soli** (1 studente, 12-15 minuti): Sul computer o sul tablet: otto anni, cinque offerte di cavi all'anno da trattare, un cantiere all'anno, un evento annunciato un anno prima. A ogni anno vedi latenza, banda usata e conto.
- **In classe, consorzi al tavolo** (squadre da 3-4 e il docente come consorzi venditori, 50 minuti): Ogni squadra costruisce la sua rete sulla stessa mappa stampata; il docente mostra le carte cavo, legge gli indizi delle carte interesse coperte, tratta con le squadre e legge gli eventi. Si giocano cinque anni. Tutto si stampa dal PDF.

## Perché funziona come gioco

- **Chi sei:** Chi guida il consorzio di Aurora.
- **Missione:** Costruire in otto anni una rete veloce, che non si isola e con i conti a posto.
- **Ciclo centrale:** Leggo il bollettino, tratto le quote, apro un cantiere, guardo il traffico, mi preparo all'evento.
- **Il gesto ripetuto:** Offro uno scambio e il prezzo scende, o il consorzio si ritira.
- **Che cosa rende difficile vincere:** Le decisioni funzionano dall'anno dopo e il cantiere è uno solo: la ridondanza va costruita prima del guasto. Ancore, terremoti e picchi mettono alla prova punti diversi.
- **Vittoria:** Tre stelle: rete veloce negli ultimi due anni, rete ridondante, cassa di almeno 120 crediti.
- **Sconfitta:** Una regione resta isolata: la mappa mostra il corridoio comune dei due cavi.
- **Feedback:** Latenza e traffico servito, con il riquadro «L'anno prossimo».

**Meccaniche:** [[meccaniche-motori#P05 Mercato e negoziazione|P05 Mercato e negoziazione]] · [[meccaniche-fondamenti#B08 Risorse limitate|B08 Risorse limitate]] · [[meccaniche-fondamenti#B10 Imprevisto annunciato|B10 Imprevisto annunciato]] · [[meccaniche-fondamenti#B04 Sconfitta che spiega|B04 Sconfitta che spiega]] · [[meccaniche-premi#R03 Stelle|R03 Stelle]]

**Tipologia:** [[tipologie-e-inquadrature#Gestionali da tavolo|Gestionali da tavolo]] · **Inquadratura:** Vista dall'alto · **Competenze trasversali:** comunicare e argomentare, pianificazione, valutare il rischio

## In classe

- **Prima:** Dopo la scheda ESPLORA della MC su cavi sottomarini e data center. Stampate mappa e plancia per squadra; il docente prepara le carte cavo, mescola le carte interesse e mette in ordine le carte evento.
- **Durante:** Cinque anni da 7-8 minuti: notizie e bollettino, trattative con i consorzi (indizio letto ad alta voce, una richiesta per squadra), cantiere, tabella del traffico con latenza e banda, conto sulla plancia.
- **Dopo:** Si confrontano stelle e latenze. Discussione: più banda o strada più corta? Chi ha pagato il cavo per le Isole e perché? Che cosa ha fatto l'ancora a chi aveva due cavi nello stesso corridoio? Chi possiede davvero i cavi di internet?

**Che cosa osservare**

- Lo studente distingue latenza e banda: per accorciare i tempi avvicina i dati (data center, IXP) invece di comprare solo capacità.
- Cerca la ridondanza su un corridoio diverso e agisce l'anno prima dell'evento annunciato.
- Legge l'indizio del consorzio e propone lo scambio che gli interessa, invece di accettare sempre il listino.

**Consigli**

- Il momento più ricco è l'anno dell'ancora: chiedete a ogni squadra quale regione è rimasta isolata e perché, poi guardate insieme una mappa reale dei cavi sottomarini e i punti dove molti cavi passano insieme.
- Regioni, consorzi, prezzi e traffico sono un modello a punteggio; la velocità della luce nella fibra (circa 200.000 km/s, 200 km in un millisecondo) è reale. Per il compito di realtà della MC si può far seguire un traceroute.

**Materiali**

- Da soli: un dispositivo con il browser, anche senza account.
- In classe: per ogni squadra la mappa della rete con la tabella dei cavi, la plancia del consorzio e la tabella del traffico; per il docente le carte cavo, le carte interesse, le carte evento, i cantieri e la tabella di arbitraggio.

**Nella realtà:** Cercare su una mappa pubblica i cavi sottomarini che arrivano in Italia.

## Limiti

Nessuna prova con studenti documentata finora. Per raccogliere dati: le cinque domande prima e dopo descritte in [[valutare-un-gioco]]. Esperienza, ciclo, ostacoli ed errore tipico sono ricostruiti con l'IA dal gioco pubblicato: vanno riletti dal docente.

## Collegamenti

- [[internet-e-il-web]]: il concetto da studiare prima o dopo la partita
- [[telefonia-e-telecomunicazioni]]: il concetto da studiare prima o dopo la partita
- Stesso motore: [[gioco-commercio-mondiale|Commercio mondiale]] · [[gioco-mercato-dei-dati|Il mercato dei dati]] · [[gioco-campo-allo-scaffale|Dal campo allo scaffale]] · [[gioco-borsa-dell-energia|Borsa dell'energia]] · [[gioco-asta-dei-materiali|L'asta dei materiali]]
- [[giochi-proftecnologia]]: tutti i giochi
