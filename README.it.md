[🇬🇧 English](README.md) | 🇮🇹 Italiano | [🇹🇷 Türkçe](README.tr.md)

# Glysolid LoRa Node 📡

Un piccolo nodo LoRa economico e **impilabile**, costruito dentro una scatola di crema per le mani. È un mini trasmettitore che puoi usare con **MeshCore**, **Meshtastic**, **LoRa Italia** e con qualsiasi firmware compatibile con la **Heltec WiFi LoRa 32 V3** (o schede simili della stessa dimensione che entrano nella scatola).

![Nodo finito con antenna esterna](images/01-finished-node.jpg)

## Caratteristiche

- Contenitore economico, robusto e facile da trovare (una scatola di crema per le mani)
- Antenna esterna tramite **connettore SMA da pannello**
- Alimentazione con **batteria al litio 18650** e portabatteria
- **Interruttore a slitta** di accensione sul lato della scatola
- Le scatole sono **impilabili**: puoi costruire più nodi e metterli uno sopra l'altro
- Non serve una stampante 3D, bastano pochi attrezzi

## Software compatibile

Tutto ciò che funziona sulla Heltec V3 (o schede simili), per esempio:

- [Meshtastic](https://meshtastic.org)
- MeshCore
- LoRa Italia

Per installare il firmware segui le istruzioni ufficiali di ogni progetto.

## Materiale occorrente

| Componente | Qtà | Note |
|---|---|---|
| Scatola crema mani (Glysolid "Crema Mani Classica") | 1 | Vuota e pulita |
| Heltec WiFi LoRa 32 V3 (o scheda simile della stessa dimensione) | 1 | Usa la versione per la tua regione (868 MHz in Europa) |
| Batteria al litio 18650 | 1 | Meglio una cella **protetta** di marca affidabile |
| Portabatteria 18650 singolo con fili | 1 | |
| Interruttore a slitta (piccolo, 3 terminali) | 1 | |
| Connettore SMA da pannello | 1 | Deve corrispondere al tipo di antenna (SMA / RP-SMA) |
| Cavo pigtail u.FL (IPEX) → SMA | 1 | Collega la scheda al connettore SMA |
| Antenna LoRa con connettore SMA | 1 | Stessa banda di frequenza della scheda |
| Filo, stagno, guaina termorestringente | | |
| Colla a caldo o biadesivo | | Per fissare portabatteria e scheda |

## Attrezzi

- Saldatore e stagno
- Tronchesine / spelafili
- Trapano con punta a gradini **oppure** la punta del saldatore per sciogliere i fori (vedi sotto)
- Multimetro (consigliatissimo)
- Detersivo per piatti, alcol isopropilico, carta assorbente
- Occhiali di protezione, guanti, ventilazione (ventola / finestra aperta)

## ⚠️ Prima di tutto la sicurezza

- **Non trasmettere mai senza antenna collegata.** Si può danneggiare la radio. Collega l'antenna *prima* di accendere.
- **Controlla la polarità della batteria con un multimetro** prima di collegare qualsiasi cosa. Cavi e portabatterie a volte hanno colori o connettori invertiti.
- Le 18650 possono essere pericolose se messe in corto, forate o sovraccaricate. Usa celle di buona qualità, non lasciarle in carica incustodite e non far mai toccare il filo + e il filo −.
- La plastica fusa libera fumi: lavora **all'aperto o con forte ventilazione**, evita di respirare i fumi e indossa occhiali di protezione.
- Il saldatore e la plastica fusa causano ustioni. Tieni il saldatore sempre sul suo supporto.
- Rispetta le norme locali sulle radiofrequenze (frequenza, limiti di potenza, regione impostata nel firmware).

## Costruzione passo passo

### 1. Pulisci la scatola

1. Rimuovi tutta la crema residua con un cucchiaio o della carta.
2. Lava scatola e coperchio con acqua calda e detersivo per piatti.
3. Passa all'interno un po' di alcol isopropilico per togliere il velo untuoso (prova prima su un punto piccolo).
4. **Asciuga completamente** prima di inserire qualsiasi componente elettronico.

### 2. Fai i fori

Servono due fori nella parete della scatola: uno per il **connettore SMA** e uno per l'**interruttore**. Misura prima i tuoi componenti: il connettore SMA da pannello di solito richiede un foro di circa 6,5 mm (controlla il diametro della filettatura), mentre l'interruttore richiede una piccola fessura rettangolare.

**Opzione A: trapano**
- Segna la posizione e fai prima un foro pilota piccolo, poi usa la punta a gradini.
- Usa bassa velocità e tieni la scatola ben ferma, perché la plastica può crepare.
- Elimina le sbavature con un taglierino o della carta vetrata.

**Opzione B: sciogliere il foro con la punta del saldatore** (il metodo usato in questo progetto)
- Usa una punta che non ti dispiace sporcare, a temperatura moderata.
- Premi con delicatezza e lascia fondere la plastica, ruotando per allargare il foro.
- Fallo **all'aperto o con forte ventilazione**, indossa gli occhiali e aspetta che la plastica si raffreddi prima di provare l'incastro.
- Pulisci poi i bordi con un taglierino.

### 3. Monta il connettore SMA

1. Infila il connettore SMA da pannello nel foro, dall'interno.
2. Aggiungi la rondella e stringi il dado all'esterno.
3. Collega il pigtail u.FL alla scheda solo alla fine (il connettore u.FL è delicato, non tirarlo).
4. Sistema il cavo in modo ordinato e fissalo con una goccia di colla a caldo per non sforzare il connettore.

![Connettore SMA da pannello all'interno della scatola](images/04-sma-bulkhead-connector.jpg)

### 4. Posiziona il portabatteria

1. Fissa il portabatteria 18650 all'interno della scatola con colla a caldo o biadesivo.
2. Lascia spazio per la scheda e per i cavi.
3. **Non** inserire ancora la batteria.

### 5. Collega l'interruttore

L'interruttore va messo in serie al filo **positivo (+)** della batteria, in modo da togliere l'alimentazione alla scheda.

1. Taglia in due il filo positivo del portabatteria.
2. Salda un capo al **terminale centrale** dell'interruttore a slitta e l'altro a **uno dei terminali laterali**. Il terzo terminale resta libero.
3. Proteggi le saldature con guaina termorestringente o nastro isolante.
4. Controlla con il multimetro che il circuito si apra e si chiuda correttamente.
5. Fissa l'interruttore nella sua fessura (colla a caldo).

![Interruttore a slitta con fili saldati](images/05-switch-soldering.jpg)

> **Nota:** poiché l'interruttore scollega completamente la batteria, con l'interruttore su OFF la batteria **non si ricarica**. Mettilo su ON mentre la carichi tramite USB-C.

### 6. Collega la scheda

1. Collega il **negativo (−)** della batteria al GND / batteria − della scheda e il filo che arriva dall'interruttore al + batteria della scheda. Usa il connettore batteria della scheda oppure salda con attenzione sui pad corretti.
2. Collega il pigtail u.FL al connettore antenna della scheda.
3. Avvita l'antenna sul connettore SMA.
4. Fissa la scheda con un po' di colla a caldo o biadesivo.

![Interno del nodo: scheda, portabatteria e cablaggio](images/03-inside-wiring-closeup.jpg)

### 7. Prova e chiudi

1. Inserisci la batteria e porta l'interruttore su ON: il display deve accendersi.
2. Se non si accende, spegni subito e controlla polarità e saldature.
3. Installa il firmware **prima di chiudere** la scatola (vedi sotto).
4. Chiudi il coperchio.

![Nodo assemblato, vista d'insieme](images/02-assembled-overview.jpg)

## Software

1. Collega la scheda al computer con un cavo USB-C (interruttore su ON, antenna collegata).
2. Installa il firmware che preferisci (Meshtastic, MeshCore, LoRa Italia...) seguendo la guida ufficiale.
3. Imposta la **regione** corretta (per esempio EU_868 in Europa).

## Impilabili

Le scatole si possono sovrapporre, quindi puoi costruire più nodi (per esempio uno per ogni scopo o frequenza) e tenerli in una pila compatta.

## Problemi comuni

| Problema | Causa possibile |
|---|---|
| La scheda non si accende | Polarità invertita, saldatura difettosa, batteria scarica, interruttore su OFF |
| La batteria non si carica | Interruttore su OFF (scollega la batteria) |
| Portata scarsa | Antenna di banda sbagliata, connettore SMA/u.FL allentato, antenna vicina a metallo |
| La scheda si scalda o c'è cattivo odore | Scollega subito la batteria e controlla che non ci siano cortocircuiti |

## Contribuire

Miglioramenti, traduzioni e foto delle tue costruzioni sono benvenuti: apri una **Issue** o una **Pull request**.

## Licenza

Quest'opera (documentazione, foto e istruzioni) è rilasciata con licenza **Creative Commons Attribuzione - Condividi allo stesso modo 4.0 (CC BY-SA 4.0)**. Vedi [LICENSE](LICENSE).

## Avvertenza

Questo è un progetto amatoriale indipendente. Glysolid è un marchio del rispettivo proprietario e questo progetto non è affiliato né approvato da esso. Costruiscilo e usalo a tuo rischio.

Autore: [IL TUO NOME / USERNAME GITHUB]
