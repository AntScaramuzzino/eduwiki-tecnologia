---
title: "Meccaniche: Motori di gioco"
tipo: concetto
area: game_design
disciplina: tecnologia
ordine_scolastico: secondaria_primo_grado
stato: da_validare
fonti: ["Game Design Lab, glossario delle meccaniche", "Björk e Holopainen 2005", "Barney 2021"]
ultima_revisione: 2026-12-23
---

# Meccaniche: Motori di gioco

Il meccanismo che regge la partita. Una delle dieci famiglie di [[meccaniche-di-gioco]].

## P01 Mazzo di carte

Carte da abbinare, giocare o scartare.

- **Allena:** classificare, ricordare · **competenze:** classificare e analizzare
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** analogico, digitale · **complessità:** media · **a scuola:** adatta alla scuola
- **Esempio:** Dominion (2008). Il primo «deck-building»: durante la partita si costruisce il proprio mazzo carta dopo carta.
- **Problema didattico:** per far classificare e ricordare tanti casi diversi il gioco può mettere i casi su carte da abbinare, giocare o scartare, perché ogni carta è un esempio concreto che si maneggia e si confronta con gli altri.
- **Quando non usarla:** se le carte si giocano a caso senza ragionare: diventa un gioco di fortuna.
- **Realizza:** [[meccaniche-motori#P11 Smistamento|P11 Smistamento]], [[meccaniche-da-tavolo#T05 Collezione di set|T05 Collezione di set]]
- **Modifica:** [[meccaniche-fondamenti#B10 Imprevisto annunciato|B10 Imprevisto annunciato]]
- **Si combina con:** [[meccaniche-fondamenti#B10 Imprevisto annunciato|B10 Imprevisto annunciato]]
- **Piace a:** Metodico, Pragmatico
- **Nei nostri giochi:** [[gioco-nemico-invisibile|Il nemico invisibile]], [[gioco-isola-senza-discarica|L'isola senza discarica]]

## P02 Sistema vivo

Le scelte agiscono in ritardo e si influenzano tra loro.

- **Allena:** pensare per sistemi · **competenze:** pensiero sistemico, pianificazione
- **Si gioca:** individuale, cooperativo · **supporto:** analogico, digitale · **complessità:** impegnativa · **a scuola:** adatta alla scuola
- **Esempio:** SimCity (1989). Traffico, inquinamento, tasse e criminalità si influenzano: ogni scelta ha effetti che arrivano dopo.
- **Problema didattico:** per far capire che in un sistema le scelte si influenzano e agiscono in ritardo il gioco può simulare variabili collegate, con effetti che arrivano dopo alcuni turni, perché si vede che una causa può avere effetti lontani, come nei sistemi reali di energia, acqua e città.
- **Quando non usarla:** nella prima ora con un argomento nuovo: troppe variabili insieme confondono.
- **Realizza:** [[meccaniche-sistemi#S05 Cruscotto|S05 Cruscotto]]
- **Modifica:** [[meccaniche-fondamenti#B05 Feedback immediato|B05 Feedback immediato]]
- **In conflitto con:** [[meccaniche-rischi#K03 Paralisi da analisi|K03 Paralisi da analisi]]
- **Si combina con:** [[meccaniche-fondamenti#B02 Turni|B02 Turni]], [[meccaniche-fondamenti#B05 Feedback immediato|B05 Feedback immediato]]
- **Piace a:** Pensatore
- **Nei nostri giochi:** [[gioco-rete-in-equilibrio|Rete in equilibrio]], [[gioco-il-podere|Il podere]], [[gioco-il-bacino|Il bacino]], [[gioco-settimana-di-energia|Una settimana di energia]], [[gioco-ora-di-punta|Ora di punta]], [[gioco-giornata-connessa|La giornata connessa]]

## P03 Motore produttivo

Risorse trasformate in catena, con colli di bottiglia.

- **Allena:** analizzare un processo · **competenze:** pensiero sistemico, problem solving
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** analogico, digitale · **complessità:** impegnativa · **a scuola:** adatta alla scuola
- **Esempio:** Factorio (2020). Dal minerale al prodotto finito su nastri trasportatori: il gioco è trovare e sciogliere i colli di bottiglia.
- **Problema didattico:** per far analizzare un processo produttivo il gioco può trasformare risorse in catena, con colli di bottiglia da trovare, perché il collo di bottiglia si scopre solo osservando il flusso, come in una fabbrica vera.
- **Quando non usarla:** se la catena è così lunga che lo studente non vede più il prodotto finale.
- **Realizza:** [[meccaniche-sistemi#S03 Compromesso|S03 Compromesso]]
- **Modifica:** [[meccaniche-fondamenti#B08 Risorse limitate|B08 Risorse limitate]]
- **Si combina con:** [[meccaniche-fondamenti#B08 Risorse limitate|B08 Risorse limitate]]
- **Piace a:** Pensatore, Pragmatico
- **Nei nostri giochi:** [[gioco-fabbrica-che-cresce|La fabbrica che cresce]], [[gioco-la-gru|La gru]], [[gioco-comunita-energetica|Comunità energetica]], [[gioco-la-fonderia|La fonderia]], [[gioco-dal-vapore-all-elettrico|Dal vapore all'elettrico]], [[gioco-casa-che-impara|La casa che impara]], [[gioco-laboratorio-del-futuro|Laboratorio del futuro]]

## P04 Programmazione simultanea

Si scrive la sequenza di comandi, poi la si esegue tutta insieme.

- **Allena:** pensiero computazionale, debug · **competenze:** pensiero computazionale, problem solving
- **Si gioca:** individuale, cooperativo, competitivo · **supporto:** analogico, digitale · **complessità:** media · **a scuola:** adatta alla scuola
- **Esempio:** RoboRally (1994). Ognuno programma in segreto i movimenti del suo robot, poi si rivelano e si eseguono tutti insieme.
- **Problema didattico:** per allenare il pensiero computazionale e il debug il gioco può far scrivere una sequenza di comandi e poi eseguirla tutta insieme, perché l'errore emerge durante l'esecuzione e va cercato nel programma, non nella mossa del momento.
- **Quando non usarla:** se non si può rileggere il programma dopo l'errore: il debug diventa impossibile.
- **Realizza:** [[meccaniche-motori#P12 Sequenza|P12 Sequenza]]
- **Modifica:** [[meccaniche-fondamenti#B04 Sconfitta che spiega|B04 Sconfitta che spiega]]
- **In conflitto con:** [[meccaniche-persuasive#X03 Conto alla rovescia|X03 Conto alla rovescia]]
- **Si combina con:** [[meccaniche-fondamenti#B04 Sconfitta che spiega|B04 Sconfitta che spiega]]
- **Piace a:** Pensatore, Metodico
- **Nei nostri giochi:** [[gioco-rover-su-marte|Rover su Marte]], [[gioco-router-umani|Router umani]], [[gioco-fabbrica-se-allora|La fabbrica SE-ALLORA]], [[gioco-robot-in-pista|Robot in pista]], [[gioco-duello-di-algoritmi|Duello di algoritmi]], [[gioco-torneo-degli-ordinamenti|Torneo degli ordinamenti]]

## P05 Mercato e negoziazione

Scambi con prezzi che cambiano secondo domanda e offerta.

- **Allena:** valutare, argomentare · **competenze:** comunicare e argomentare, valutare il rischio
- **Si gioca:** competitivo · **supporto:** analogico, digitale · **complessità:** impegnativa · **a scuola:** adatta alla scuola
- **Esempio:** Alta tensione (2004). Carbone, petrolio e uranio costano di più quando tutti li comprano: il prezzo racconta la scarsità.
- **Problema didattico:** per far valutare il valore delle cose e argomentare il gioco può far scambiare risorse con prezzi che cambiano secondo domanda e offerta, perché il prezzo che sale racconta la scarsità meglio di una spiegazione.
- **Quando non usarla:** se pochi studenti esperti fanno tutti gli affari e gli altri guardano.
- **Realizza:** [[meccaniche-sistemi#S04 Dilemma dei beni comuni|S04 Dilemma dei beni comuni]]
- **Modifica:** [[meccaniche-fondamenti#B08 Risorse limitate|B08 Risorse limitate]]
- **Si combina con:** [[meccaniche-fondamenti#B08 Risorse limitate|B08 Risorse limitate]], [[meccaniche-motori#P17 Squadre|P17 Squadre]]
- **Piace a:** Individualista, Altruista
- **Nei nostri giochi:** [[gioco-commercio-mondiale|Commercio mondiale]], [[gioco-mercato-dei-dati|Il mercato dei dati]], [[gioco-campo-allo-scaffale|Dal campo allo scaffale]], [[gioco-borsa-dell-energia|Borsa dell'energia]], [[gioco-cavi-e-consorzi|Cavi e consorzi]], [[gioco-asta-dei-materiali|L'asta dei materiali]]

## P06 Cooperativo asimmetrico

Ognuno vede solo una parte; si vince solo comunicando.

- **Allena:** comunicare, rappresentare · **competenze:** collaborazione, comunicare e argomentare
- **Si gioca:** cooperativo · **supporto:** analogico, digitale · **complessità:** media · **a scuola:** adatta alla scuola
- **Esempio:** Keep Talking and Nobody Explodes (2015). Uno vede la bomba, gli altri hanno il manuale: senza parlarsi bene non si disinnesca.
- **Problema didattico:** per far comunicare e rappresentare un'informazione il gioco può dare a ciascuno solo una parte delle informazioni, così si vince solo parlandosi, perché per farsi capire bisogna scegliere le parole e i disegni giusti, che è la competenza da allenare.
- **Quando non usarla:** se una sola persona ha tutte le informazioni importanti: gli altri diventano esecutori.
- **Realizza:** [[meccaniche-motori#P15 Ruoli|P15 Ruoli]]
- **Modifica:** [[meccaniche-da-tavolo#T10 Cooperativo contro il gioco|T10 Cooperativo contro il gioco]]
- **Si combina con:** [[meccaniche-motori#P15 Ruoli|P15 Ruoli]]
- **Piace a:** Altruista
- **Nei nostri giochi:** [[gioco-pezzo-misterioso|Il pezzo misterioso]], [[gioco-quadro-guasto|Il quadro guasto]], [[gioco-campione-misterioso|Il campione misterioso]], [[gioco-sistema-operativo-a-squadre|Il sistema operativo a squadre]], [[gioco-casa-in-panne|Casa in panne]], [[gioco-sala-controllo|Sala controllo]], [[gioco-centrale-operativa|Centrale operativa]], [[gioco-help-desk|Help desk]]

## P07 Attacco e difesa

Una squadra attacca, l'altra protegge, poi si scambiano i ruoli.

- **Allena:** anticipare, proteggere · **competenze:** pianificazione, valutare il rischio
- **Si gioca:** competitivo · **supporto:** analogico, digitale · **complessità:** media · **a scuola:** adatta alla scuola
- **Esempio:** Gare «Capture the Flag» di sicurezza informatica. Nel formato attacco-difesa ogni squadra protegge i propri server e attacca quelli degli altri.
- **Problema didattico:** per far anticipare le mosse di un avversario il gioco può far attaccare una squadra e difendere l'altra, poi scambiare i ruoli, perché chi ha attaccato capisce meglio come difendersi.
- **Quando non usarla:** se chi perde un attacco esce dalla partita: diventa eliminazione.
- **Realizza:** [[meccaniche-motori#P17 Squadre|P17 Squadre]]
- **In conflitto con:** [[meccaniche-rischi#K02 Eliminazione del giocatore|K02 Eliminazione del giocatore]]
- **Si combina con:** [[meccaniche-motori#P17 Squadre|P17 Squadre]]
- **Piace a:** Individualista
- **Nei nostri giochi:** [[gioco-squadra-rossa-squadra-blu|Squadra rossa, squadra blu]], [[gioco-cifra-e-rompi|Cifra e rompi]], [[gioco-motore-che-mente|Il motore che mente]], [[gioco-troll-in-redazione|Il troll in redazione]], [[gioco-caccia-al-greenwashing|Caccia al greenwashing]], [[gioco-chi-ha-copiato|Chi ha copiato]]

## P08 Sandbox di progetto

Progetto libero dentro vincoli e richieste di un committente.

- **Allena:** progettare, verificare i requisiti · **competenze:** creatività e progettazione, problem solving
- **Si gioca:** individuale, cooperativo · **supporto:** analogico, digitale · **complessità:** impegnativa · **a scuola:** adatta alla scuola
- **Esempio:** Minecraft (2011). Un mondo da costruire blocco per blocco; in modalità creativa l'unico limite è il progetto.
- **Problema didattico:** per far progettare entro vincoli reali il gioco può lasciare un progetto libero dentro le richieste di un committente, perché i vincoli rendono la creatività verificabile: il progetto rispetta il capitolato o no.
- **Quando non usarla:** senza una verifica finale chiara: lo studente non sa se il progetto funziona.
- **Realizza:** [[meccaniche-sistemi#S01 Prova e annulla|S01 Prova e annulla]], [[meccaniche-sistemi#S03 Compromesso|S03 Compromesso]]
- **Modifica:** [[meccaniche-fondamenti#B03 Condizione di vittoria|B03 Condizione di vittoria]]
- **Si combina con:** [[meccaniche-fondamenti#B03 Condizione di vittoria|B03 Condizione di vittoria]]
- **Piace a:** Esteta, Pensatore
- **Nei nostri giochi:** [[gioco-casa-passiva|Casa passiva]], [[gioco-casa-che-non-spreca|La casa che non spreca]], [[gioco-oleificio-interattivo|Oleificio interattivo]], [[gioco-aula-in-scala|L'aula in scala]], [[gioco-cantiere-antisismico|Cantiere antisismico]], [[gioco-la-commessa|La commessa]], [[gioco-progetta-la-confezione|Progetta la confezione]], [[gioco-progetta-per-tutti|Progetta per tutti]], [[gioco-lo-scenografo|Lo scenografo]]

## P09 Campagna persistente

Le scelte restano da una sessione all'altra.

- **Allena:** pianificare nel lungo periodo · **competenze:** pianificazione, pensiero sistemico
- **Si gioca:** cooperativo, competitivo · **supporto:** analogico, digitale · **complessità:** impegnativa · **a scuola:** adatta alla scuola
- **Esempio:** Pandemic Legacy (2015). Il tabellone cambia per sempre partita dopo partita: le decisioni di oggi pesano su quelle di domani.
- **Problema didattico:** per far pianificare nel lungo periodo il gioco può conservare le scelte da una sessione all'altra, perché le conseguenze di oggi si ritrovano la volta dopo, come nei progetti veri.
- **Quando non usarla:** se gli assenti non possono rientrare nella campagna.
- **Modifica:** [[meccaniche-sistemi#S02 Azione irreversibile|S02 Azione irreversibile]], [[meccaniche-premi#R04 Grafico di prestazione|R04 Grafico di prestazione]]
- **Si combina con:** [[meccaniche-premi#R04 Grafico di prestazione|R04 Grafico di prestazione]]
- **Piace a:** Metodico, Altruista
- **Nei nostri giochi:** [[gioco-la-nostra-citta|La nostra città]], [[gioco-vita-di-un-oggetto|Vita di un oggetto]], [[gioco-computer-che-invecchia|Il computer che invecchia]], [[gioco-carriera-in-dieci-anni|La mia carriera in dieci anni]]

## P10 Indagine

Indizi da raccogliere e collegare fino a una conclusione.

- **Allena:** dedurre, argomentare · **competenze:** problem solving, comunicare e argomentare
- **Si gioca:** individuale, cooperativo · **supporto:** analogico, digitale · **complessità:** media · **a scuola:** adatta alla scuola
- **Esempio:** Cluedo (1949). Chi, dove, con che cosa: si esclude un'ipotesi alla volta fino all'unica possibile.
- **Problema didattico:** per far dedurre e argomentare il gioco può dare indizi da raccogliere e collegare fino a una conclusione, perché ogni ipotesi va confrontata con le prove, come in un'indagine tecnica.
- **Quando non usarla:** se gli indizi portano a una sola risposta senza ragionamento.
- **Realizza:** [[meccaniche-motori#P13 Master simulato|P13 Master simulato]]
- **In conflitto con:** [[meccaniche-persuasive#X03 Conto alla rovescia|X03 Conto alla rovescia]]
- **Si combina con:** [[meccaniche-fondamenti#B07 Regole consultabili|B07 Regole consultabili]]
- **Piace a:** Pensatore, Esteta
- **Nei nostri giochi:** [[gioco-interroga-la-macchina|Interroga la macchina]], [[gioco-pitch-investitore|Pitch all’investitore]], [[gioco-campo-allo-scaffale|Dal campo allo scaffale]], [[gioco-chi-ha-copiato|Chi ha copiato]], [[gioco-asta-dei-materiali|L'asta dei materiali]]

## P11 Smistamento

Elementi da mettere nella categoria giusta, con un criterio.

- **Allena:** classificare · **competenze:** classificare e analizzare
- **Si gioca:** individuale, competitivo · **supporto:** analogico, digitale · **complessità:** semplice · **a scuola:** adatta alla scuola
- **Esempio:** Papers, Please (2013). Al confine si controllano documenti e si decide: entra o respinto, secondo regole che cambiano ogni giorno.
- **Problema didattico:** per far classificare con un criterio il gioco può chiedere di mettere elementi nella categoria giusta, perché il criterio diventa esplicito quando lo si applica a casi di confine.
- **Quando non usarla:** se i casi sono tutti facili: si allena solo la memoria.
- **Realizza:** [[meccaniche-da-tavolo#T05 Collezione di set|T05 Collezione di set]]
- **Modifica:** [[meccaniche-fondamenti#B09 Difficoltà crescente|B09 Difficoltà crescente]]
- **Si combina con:** [[meccaniche-fondamenti#B09 Difficoltà crescente|B09 Difficoltà crescente]]
- **Piace a:** Pragmatico

## P12 Sequenza

Passi di una procedura da mettere in ordine.

- **Allena:** ordinare procedure · **competenze:** pensiero computazionale, classificare e analizzare
- **Si gioca:** individuale · **supporto:** analogico, digitale · **complessità:** semplice · **a scuola:** adatta alla scuola
- **Esempio:** Cooking Mama (2006). Una ricetta è una sequenza di gesti: tagliare, mescolare, cuocere, nell'ordine giusto.
- **Problema didattico:** per far ordinare i passi di una procedura il gioco può chiedere di mettere in ordine le fasi di un processo, perché l'ordine sbagliato produce un risultato sbagliato visibile.
- **Quando non usarla:** se l'ordine si indovina dalla forma delle carte.
- **Realizza:** [[meccaniche-motori#P04 Programmazione simultanea|P04 Programmazione simultanea]]
- **Si combina con:** [[meccaniche-fondamenti#B04 Sconfitta che spiega|B04 Sconfitta che spiega]]
- **Piace a:** Metodico

## P13 Master simulato

Un personaggio risponde con regole fisse alle domande del giocatore.

- **Allena:** porre domande, valutare le risposte · **competenze:** comunicare e argomentare, problem solving
- **Si gioca:** individuale · **supporto:** digitale · **complessità:** impegnativa · **a scuola:** adatta alla scuola
- **Esempio:** Zork (1977). Avventura testuale: scrivi «apri la porta» e un interprete risponde con regole precise, sempre le stesse.
- **Problema didattico:** per far porre buone domande il gioco può far rispondere un personaggio con regole fisse alle domande del giocatore, perché la qualità della risposta dipende dalla qualità della domanda.
- **Quando non usarla:** se le risposte sono casuali: lo studente non capisce che cosa ha chiesto male.
- **Realizza:** [[meccaniche-motori#P10 Indagine|P10 Indagine]]
- **Si combina con:** [[meccaniche-motori#P10 Indagine|P10 Indagine]]
- **Piace a:** Pensatore
- **Nei nostri giochi:** [[gioco-interroga-la-macchina|Interroga la macchina]], [[gioco-pitch-investitore|Pitch all’investitore]], [[gioco-inganna-il-classificatore|Inganna il classificatore]], [[gioco-la-commessa|La commessa]]

## P14 Progressione a livelli

Ogni livello introduce una cosa nuova e sblocca il successivo.

- **Allena:** costruire per gradi · **competenze:** riflessione e autoregolazione, pensiero computazionale
- **Si gioca:** individuale · **supporto:** analogico, digitale · **complessità:** media · **a scuola:** adatta alla scuola
- **Esempio:** Lightbot (2008). Un robot da programmare: i livelli aggiungono un comando alla volta, fino alle procedure.
- **Problema didattico:** per costruire una competenza per gradi il gioco può introdurre una cosa nuova a ogni livello e sbloccare il successivo, perché ogni livello consolida il precedente prima di aggiungere difficoltà.
- **Quando non usarla:** se i livelli sono solo più lunghi e non chiedono niente di nuovo.
- **Realizza:** [[meccaniche-fondamenti#B09 Difficoltà crescente|B09 Difficoltà crescente]], [[meccaniche-premi#R05 Sblocco|R05 Sblocco]]
- **Si combina con:** [[meccaniche-premi#R03 Stelle|R03 Stelle]], [[meccaniche-premi#R05 Sblocco|R05 Sblocco]]
- **Piace a:** Pragmatico, Metodico
- **Nei nostri giochi:** [[gioco-bit-dopo-bit|Bit dopo bit]], [[gioco-torri-di-cubetti|Torri di cubetti]], [[gioco-riga-e-compasso|Solo riga e compasso]]

## P15 Ruoli

Ognuno ha un compito diverso e necessario.

- **Allena:** collaborare · **competenze:** collaborazione
- **Si gioca:** cooperativo · **supporto:** analogico, digitale · **complessità:** media · **a scuola:** adatta alla scuola
- **Esempio:** Pandemic (2008). Medico, ricercatrice, scienziato: ogni ruolo ha un potere che agli altri manca.
- **Problema didattico:** per rendere necessaria la collaborazione il gioco può dare a ciascuno un compito diverso e indispensabile, perché nessuno può vincere da solo, quindi tutti devono parlare.
- **Quando non usarla:** se un ruolo è molto più divertente degli altri: si litiga per averlo.
- **Realizza:** [[meccaniche-motori#P06 Cooperativo asimmetrico|P06 Cooperativo asimmetrico]], [[meccaniche-gamification#G05 Aiutare gli altri|G05 Aiutare gli altri]]
- **Si combina con:** [[meccaniche-motori#P06 Cooperativo asimmetrico|P06 Cooperativo asimmetrico]]
- **Piace a:** Altruista, Individualista
- **Nei nostri giochi:** [[gioco-pezzo-misterioso|Il pezzo misterioso]], [[gioco-campione-misterioso|Il campione misterioso]], [[gioco-troll-in-redazione|Il troll in redazione]]

## P16 Votazione

Il gruppo sceglie a maggioranza; con due giocatori si blocca.

- **Allena:** argomentare · **competenze:** comunicare e argomentare, collaborazione
- **Si gioca:** cooperativo, competitivo · **supporto:** analogico, digitale · **complessità:** semplice · **a scuola:** adatta alla scuola
- **Esempio:** Lupus in Tabula. Ogni giorno il villaggio vota chi eliminare: vince chi convince.
- **Problema didattico:** per allenare ad argomentare una scelta di gruppo il gioco può far decidere il gruppo a maggioranza, perché per vincere il voto bisogna convincere, cioè portare ragioni.
- **Quando non usarla:** in gruppi di due: il voto si blocca sempre.
- **Realizza:** [[meccaniche-gamification#G08 Anonimato|G08 Anonimato]]
- **Modifica:** [[meccaniche-motori#P05 Mercato e negoziazione|P05 Mercato e negoziazione]]
- **Si combina con:** [[meccaniche-motori#P05 Mercato e negoziazione|P05 Mercato e negoziazione]]
- **Piace a:** Altruista

## P17 Squadre

Competizione tra gruppi, collaborazione dentro il gruppo.

- **Allena:** collaborare · **competenze:** collaborazione
- **Si gioca:** competitivo · **supporto:** analogico, digitale · **complessità:** semplice · **a scuola:** adatta alla scuola
- **Esempio:** Codenames (2015). Due squadre, un solo indizio per volta: si vince solo se la squadra ragiona insieme.
- **Problema didattico:** per unire collaborazione e sfida il gioco può far competere gruppi che dentro collaborano, perché la competizione motiva e la collaborazione interna fa spiegare i concetti ai compagni.
- **Quando non usarla:** se le squadre sono sbilanciate: usare Squadre bilanciate.
- **Realizza:** [[meccaniche-premi#R06 Classifica di squadra o personale|R06 Classifica di squadra o personale]]
- **Modifica:** [[meccaniche-sistemi#S04 Dilemma dei beni comuni|S04 Dilemma dei beni comuni]]
- **Ricerca:** [Sailer, Homner 2020, Educational Psychology Review](https://doi.org/10.1007/s10648-019-09498-w)
- **Si combina con:** [[meccaniche-premi#R06 Classifica di squadra o personale|R06 Classifica di squadra o personale]]
- **Piace a:** Altruista, Individualista
- **Nei nostri giochi:** [[gioco-torneo-degli-ordinamenti|Torneo degli ordinamenti]]

## Collegamenti

- [[meccaniche-di-gioco]]
- [[profili-dei-giocatori]]
- [[fonti-sul-game-design]]: da dove vengono struttura e legami
