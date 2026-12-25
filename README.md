# MillDeck

**Prepara i percorsi CAM e porta il lavoro su Makera Z1 e Z1 Pro dalla stessa finestra.**

Software indipendente di Alberto DevLabs · Versione 0.1.40

<img src="assets/comune/adl-logo-piccolo.png" alt="Alberto DevLabs" width="160">

© 2026 Alberto DevLabs — [albertodevlabs.it](https://albertodevlabs.it)

<!-- novita:inizio -->
## Novità della versione 0.1.40 · 25/12/2026

- Allineare usando due fori: si clicca un foro sul disegno da spostare e il foro dove deve andare. Con una seconda coppia il disegno viene anche ruotato.
- Allineare due oggetti con dei punti: una coppia sposta, due spostano e ruotano, tre o più correggono anche scala e storto. Viene mostrato l'errore che resta.
- Lato sotto allineato da solo al lato sopra: cerca fori e piazzole tonde dei due lati e i fori del file di foratura, sposta e ruota il lato sotto finché combaciano e dice l'errore che resta. Se non trova una corrispondenza sicura non tocca niente e lo dice.
- Avviso dove la fresa non passa: dopo aver creato i percorsi segna in rosso i punti dove due piste sono più vicine del taglio della fresa più fine del rame, e cerchia i fori che nessuna lavorazione fa.
- Fresa giusta trovata da sola: misura il punto più stretto tra due pezzi di rame, dice quante volte capita e propone la fresa più larga che isola tutta la scheda. «Trova adesso e usala per il rame» la mette come fresa del rame. Cerca tra gli «Utensili posseduti»; se l'elenco è vuoto, tra tutte le frese.
- Frese più fini solo dove serve: dove la fresa del rame non passa aggiunge un passaggio a metà strada con una fresa più fine, solo in quei punti. Si sceglie quante frese in più usare al massimo (da 1 a 3). Dice quanta strada resta dove nemmeno le fini passano.
- Avviso se resta del rame: segna in rosso dove la pulizia doveva togliere il rame e nessuna fresa arriva. Le macchie più piccole della misura scelta non contano.
- «Controlla adesso i percorsi che ci sono» fa i controlli senza ricreare i percorsi.
- Pulizia delle strisce rimaste tra le passate: cerca i baffi di rame rimasti tra un giro e l'altro e aggiunge un percorso che passa solo lì, con la stessa fresa. Le strisce più piccole della misura scelta non contano.
- Metodi di pulizia del rame a scelta: a giri dal bordo, a giri dal centro in fuori, a righe, incrociato, oppure «Prova tutti e tieni il primo che riesce», che tiene il metodo che lascia meno rame.
- Laser sul quarto asse: il disegno scelto viene avvolto sul tondo e inciso o riempito col laser mentre il pezzo gira. Il controllo dice quanti gradi del giro occupa il disegno e la quota di fuoco.
- Scritte avvolte sul cilindro: scritte e disegni vengono avvolti attorno al tondo e incisi con la fresa, sulla linea oppure con la fresa a V. Il controllo dice la quota del fondo dell'incisione.
- Lavorazione di anelli: l'anello sta su una spina nel quarto asse; il motivo scelto si ripete a passi uguali su tutto il giro, così l'incisione chiude senza giunta. Il motivo si adatta al passo o alla larghezza dell'anello, quello che arriva prima. Lo sviluppo del cilindro mostra tutte le ripetizioni prima di creare la lavorazione.
- Controllo delle regole della scheda: tredici controlli sulla faccia aperta, ognuno col suo minimo in mm e il suo interruttore (pista, distanza tra rame e rame, rame dal bordo, anello attorno al foro, spazi più stretti della fresa, fori, asole, serigrafia, maschera). Per ogni errore: il punto, il valore trovato e il minimo. Un clic su una riga porta la vista sul punto; gli errori restano cerchiati in rosso.
- Piste collegate tra i due lati: nelle schede a due lati i pezzi di rame uniti da un foro passante prendono lo stesso colore e lo stesso numero di rete. I pezzi che nessun foro tocca restano in grigio.
- Sformo sul rilievo: le pareti non sono mai più ripide dell'angolo scelto. Si aggiunge materiale ai piedi delle pareti, non se ne toglie mai. Spegnendo, le lavorazioni tornano sul modello di prima.
- Rilievo anche sul retro: unisce due rilievi in un pezzo solo, controlla lo spessore più piccolo che resta, copia le lavorazioni sulla «Faccia sotto» e dice i passi per girare il pezzo.
- Rilievo sul retro, zone sottili: quando i due rilievi non si possono unire, le zone dove lo spessore è sotto il minimo vengono segnate in rosso sul disegno, con la percentuale della superficie. I segni spariscono al controllo seguente o spegnendo la funzione.
- Griglia della sonda fatta dalla scheda: si scelgono colonne e righe sul bordo della scheda; i punti evitano i fori e, se si può, stanno sul rame. Le posizioni X e Y si copiano negli appunti.
- Maschera tolta col laser: il laser apre le piazzole nella maschera al posto della fresa, con potenza, velocità e passate sue.
- Lavoro guidato in più tempi: 1) piste; 2) piazzole, fori e bordo dopo aver steso la maschera a mano; 3) serigrafia col laser. Per ogni tempo dice i passi da fare a mano; «Prepara questo tempo» lascia accesi solo i suoi percorsi.
- Zone vietate: si segnano le staffe con la loro altezza. Dopo il calcolo una finestra dice se un percorso passa in una zona più in basso della staffa; i tratti restano in rosso. A scelta gli spostamenti rapidi vengono alzati sopra la staffa. Spento, il file è quello di prima.
- Cava a T: prima la cava dritta con la fresa piana, poi la fresa a T entra dal bordo del grezzo o da un foro d'ingresso, lavora di lato ed esce da dove è entrata, senza mai salire dentro la cava. Le misure vengono controllate prima di creare le lavorazioni.
- Pezzo a due facce: aggiunge i fori per le spine di riferimento e la loro lavorazione, accende la faccia sotto, specchia a comando i disegni scelti e dice i passi per girare il pezzo.
- Pezzo a due facce, lavorazioni: con «Copia anche le lavorazioni sulla faccia sotto» acceso, le lavorazioni della faccia sopra fatte sui disegni specchiati vengono copiate sulla faccia sotto, già collegate alle copie specchiate. Quelle che usano anche altri disegni non vengono copiate e lo si dice.
- Appoggia sul modello 3D: una tasca, un contorno o un'incisione 2D segue la superficie del modello che sta sotto. Dove il disegno esce dal modello la lavorazione resta alla quota del piano di partenza e lo si dice. Conta il centro della fresa.
- Modello a fette: un modello alto viene tagliato in fette spesse quanto il materiale, messe in fila, con le spine di riferimento a scelta. Ogni fetta è un modello da lavorare.
- Srotola e riavvolgi: un modello tondo del quarto asse si apre in piano per disegnarci sopra; un modello piano si riavvolge sul tondo. Serve un progetto del quarto asse.
- Fogli del progetto: lo stesso progetto tiene più fogli, ognuno col suo grezzo, materiale, disegni e lavorazioni. Si lavora un foglio alla volta; il file NC è quello del foglio in lavoro.
- Lavoro più grande del piano: il disegno viene diviso in riprese, ognuna in un foglio, con i fori per due spine che rimettono il pezzo al posto giusto. La finestra dice che cosa fare a mano a ogni ripresa. Le lavorazioni si aggiungono in ogni foglio.
- Urto di mandrino e pinza: dopo il calcolo dice dove la pinza o il naso del mandrino entrerebbero nel materiale e di quanto. Non cambia il file NC. Le misure di pinza e mandrino si scrivono nella finestra.
- Modanatura: si scelgono una guida e un profilo disegnato di fianco; il profilo viene fatto scorrere lungo la guida. Nascono una sgrossatura con la fresa piana e una finitura con la fresa sferica. Il controllo dice larghezza, profondità, lunghezza e numero di passate.
- Intaglio da schizzo: da una foto o da un modello il programma tira fuori i tratti e crea un disegno con la sua incisione a V. Il controllo dice quanti tratti e quanti millimetri da incidere.
- Deforma: disegni e scritte si deformano tirando 4 angoli, una griglia di 16 punti o un arco sopra e sotto. Se gli angoli si incrociano il programma lo dice e non crea niente. Le immagini non si deformano.
- Stampa e taglia: si danno due segni nel disegno e dove stanno davvero sulla macchina; i disegni vengono spostati e girati perché il taglio cada sulla stampa. Il controllo dice spostamento, rotazione e differenza fra i segni.
- Anteprima della bruciatura: dopo «Calcola i percorsi» mostra il pezzo visto dall'alto, più scuro dove il laser passa più forte, più lento o più volte. I numeri del materiale sono un punto di partenza da aggiustare con un pezzo di prova. Non cambia né il progetto né il file NC.
- Controllo della scheda fresata: dopo «Crea i percorsi della faccia» mostra il rame che resterà e cerca corti, piste interrotte, strettoie e schegge. I punti trovati si possono segnare in rosso sul disegno; non entrano mai nei percorsi.
- Aggiorna da file: quando il disegno cambia, «Rileggi e confronta» dice che cosa è cambiato (pezzi uguali, cambiati, nuovi, tolti, ingombro, lavorazioni da ricalcolare) e «Aggiorna il progetto» mette il disegno nuovo al posto del vecchio con la stessa posizione, rotazione e scala. Le lavorazioni restano. Vale per SVG e DXF.
- Foto per posizionare il disegno: si apre una foto del pezzo fissato (da file o dalla webcam del computer), si segnano quattro punti di cui si conoscono X e Y, e la foto raddrizzata va sotto i disegni come sfondo in scala. Lo sfondo non entra nelle lavorazioni. La precisione dipende dalla foto: prima di tagliare si verifica sulla macchina.
- Comandi da riga: il programma calcola un progetto salvato e scrive il file NC senza aprire la finestra (`--cam-calcola`), oppure ne elenca lavorazioni e frese (`--cam-elenca`). La finestra prepara il comando da copiare. Il comando non si collega alla macchina e non invia niente.
- L'assistente usa tutto il CAM: imposta il progetto, disegna forme e scritte, sposta, ruota, scala e copia gli oggetti, aggiunge e regola le lavorazioni, calcola, legge il risultato, usa le macro e apre gli strumenti del menu di sinistra, dove legge la finestra, scrive nei campi e preme i pulsanti come farebbe la persona.
- Non manda mai niente alla macchina, non la collega, non la avvia e non tocca la chiave API: quei pulsanti li preme solo la persona. Per salvare fa comparire «Salva con nome» e il file lo sceglie la persona.
- Il pannello ha tre altezze, scelte coi tre pulsanti a destra della riga: chiuso (solo la riga dove si scrive), basso (poche righe di risposta), alto (circa un terzo dell'altezza). La vista resta sempre visibile.
- Rilievo con l'AI: con una foto nel progetto, chiedendo per esempio «guarda la foto e fammi il rilievo», l'assistente guarda l'immagine, propone altezza, base, inverti, contrasto e sfumatura, compila la finestra «Rilievo da immagine», fa l'anteprima e crea il modello 3D. Una copia rimpicciolita della foto viene mandata al servizio AI.
- Progetti pronti: nove progetti (targhetta col nome, sottobicchiere, scatolina a incastri, cornice, rosone, portachiavi, insegna, cupola, onde). Si scrivono le misure e la scritta, «Prepara e controlla» mostra il progetto dentro il grezzo e «Crea nel progetto» aggiunge disegni e lavorazioni con le frese di partenza. I tagli del contorno scendono per tutto lo spessore: fissa il pezzo o aggiungi i ponticelli.
- Disponi i pezzi sul foglio: i disegni scelti, con le copie volute, vengono sistemati sul foglio rispettando distanza fra i pezzi, margine dal bordo e rotazioni ammesse. Il controllo dice quanti pezzi stanno e quanto foglio è usato.
- Avanzamento dalla simulazione: dopo il calcolo, la velocità di avanzamento viene alzata dove la fresa lavora poco materiale e abbassata dove ne lavora molto, fra un minimo e un massimo scelti. Spento, il file NC è quello di prima. Vale per i tratti dritti a tre assi.
- Frese: il modello 3D ruotabile ha il rivestimento della fresa vera (iridescente, dorato, collare blu), come nell'immagine della scheda; prima era tutto grigio.
- Frese: la stessa fresa col suo rivestimento si vede nella scheda, nel modello ruotabile, nella simulazione e sul mandrino.
- Libreria utensili: sotto il nome di ogni fresa c'è la riga che distingue le varianti, per esempio «30° · Punta Ø 0,2 mm».
- Scheda tecnica della fresa più completa: angolo totale, semiangolo, diametro della punta, raggio dello spigolo e rivestimento.
- Frese a spirale 3,175 × 42 e 3,175 × 25: il modello 3D ha la lunghezza totale del catalogo (65 e 45 mm).
- Dopo «Salva con nome» il titolo mostra il nome del file salvato, non più «Senza nome».
- Pagina Macchina: due cursori affiancati al posto della manopola, «Lavoro (avanzamento)» e «Mandrino (giri)», dal 10 al 200%, ognuno con numero grande, pulsanti − e + e «Torna a 100».
- I cursori mostrano sempre il valore dichiarato dalla macchina, lo stesso delle finestrelle «Avanzamento» e «Mandrino»; sotto il cursore del mandrino si leggono i giri al minuto.
- Calo dei giri: l'indicatore è verde con «OK» quando il mandrino tiene i giri, giallo dal 10% e rosso dal 30%.
- Morsa a basso profilo: tre appoggi col disegno, «Pezzo sopra» (sui dentini), «Pezzo sotto» (sulla base) e «Su uno spessore».
- Morsa a basso profilo: la ganascia mobile si chiude da sola su ogni pezzo nuovo, anche dopo «A filo · apri mobile» o una regolazione a mano.
- «Correggi l'utensile indicato…» cambia solo il numero dell'utensile: la finestra ora lo dice, chiede conferma e mostra la lunghezza che resta.
- Dopo la correzione il riquadro Utensile mostra la lunghezza in rosso con «non misurata».
- Finché la lunghezza non viene misurata («Calibra» o «Cambia utensile…») il programma non avvia il lavoro, non prende lo zero Z, non fa la sonda Z e non fa il livellamento, e spiega perché.
- Il segno di lunghezza non misurata resta anche chiudendo e riaprendo il programma; si toglie quando la macchina misura.

Tutte le versioni, una per una: [CHANGELOG.md](CHANGELOG.md).
<!-- novita:fine -->

<!-- inpiu:inizio -->
## Il CAM rifatto e le cose in più rispetto a Makera Studio

Ogni lavorazione è stata rifatta da capo con codice proprio. La base accetta le stesse voci e gli stessi valori di Makera Studio
e produce un file NC che lavora sulla Makera Z1 / Z1 Pro; l'unica differenza voluta è che la fresa sale sempre prima di spostarsi.
Sopra la base ci sono le cose in più, prese dai CAM professionali (Fusion 360, Inventor CAM, Mastercam, PowerMill, hyperMILL,
FeatureCAM, Vectric, Carveco, F-Engrave e altri) e scelte solo se la Z1 Pro le può fare davvero.
Partono tutte spente: spente, il file NC è identico a quello della base. Ognuna ha nella finestra il suo interruttore, un disegno
che mostra dove passa la fresa e una spiegazione nelle cinque lingue; i pulsanti «Consigliate» e «Spegni tutte» le gestiscono insieme.

| Lavorazione | Base rifatta con le voci di Makera Studio | Cose in più |
|---|---|---|
| Contorno 2D | sì | 7 |
| Tasca 2D | sì | 11 |
| Foratura 2D | sì | 3 |
| Filetto 2D | sì | 13 |
| Smusso 2D | sì | 11 |
| Incisione con fresa a V | sì | 19 |
| Sgrossatura 3D | sì | 10 |
| Finitura 3D | sì | 21 |
| Contorno 3D | sì | 19 |
| Rilievo 3D | sì | 29 |
| Rilievo rotativo | sì | 12 |
| Foratura 3D | sì | 8 |
| Filetto 3D | sì | 14 |
| Laser vettore | sì | 14 |
| Smusso 3D | sì | 11 |
| Laser immagine | sì | 14 |
| PCB | sì | 10 |
| **Totale** | **17 lavorazioni** | **226** |

### Contorno 2D

- Attacco e uscita ad arco: quarto di cerchio nella parte da buttare, con tratto dritto; se tocca il pezzo l'arco si rimpicciolisce, se non c'è posto non si usa e il programma lo dice. Con la rampa si usa solo l'uscita. Non si usa sulla linea e sulle curve aperte. L'attacco si mette sui lati dritti lontano dai ponticelli; l'uscita parte fuori dai ponticelli.
- Sgrossatura e finitura: giri più lontani dal pezzo (numero e distanza), materiale lasciato per il giro a misura, giro a misura anche in una passata a tutta profondità. I ponticelli valgono anche sui giri di sgrossatura.
- Ripassi: giri in più sul fondo, solo sul giro a misura.
- Sovrapposizione: ogni giro chiuso va oltre il punto di partenza.
- Rallentamento: negli angoli vivi dove la fresa lavora di più, avanzamento in percento per un tratto prima e dopo l'angolo.
- Scarico degli angoli: dove la fresa lascia materiale tondo entra fino a toccare lo spigolo (cambia la forma del pezzo).
- Fresa giù: tra i livelli e tra i giri della stessa curva, solo se la strada sta tutta nella parte da buttare; curve aperte avanti e indietro. Tra curve diverse la fresa risale sempre.

### Tasca 2D

- Seconda fresa più piccola: dopo la prima, con il cambio fresa (T… M6), lavora solo dove la prima non è arrivata. Dove la piccola parte nel vuoto già svuotato scende diritta. Se manca o non è più piccola, si usa una sola fresa e lo si dice.
- Finitura delle pareti: la sgrossatura resta più lontana della misura data; alla fine, a ogni livello, un giro a misura. Entrata e uscita ad arco facoltative (il giro parte a metà di un lato; se l'arco non ci sta si entra dritti). Al massimo il raggio della fresa.
- Finitura del fondo: la sgrossatura si ferma più in alto; l'ultima passata, sottile, fa il fondo. Al massimo la passata.
- Giri raccordati: gli spigoli dei giri dentro la tasca diventano curve; se un giro tondo non copre tutto si usa quello vivo.
- Spirale continua: i giri uno dentro l'altro diventano un solo percorso che si stringe; due giri si uniscono solo se sono vicini in ogni punto (entro 1,8 raggi), altrimenti il giro si fa intero.
- Rallentamento: dove il bordo davanti della fresa è quasi tutto nel materiale (fresa piena) l'avanzamento scende al percento dato.
- Righe concordi: con la strategia a righe ogni riga nello stesso verso, ritorno lungo la riga appena fatta.
- Sgrossatura a carico costante: al posto dei giri, con la sgrossatura adattiva già presente nel programma, a distanza giusta dalle pareti.
- Scarico degli angoli: negli spigoli vivi la fresa va avanti fino al vertice del disegno (più il sovrametallo); lo fa l'ultima fresa che tocca le pareti (la seconda fresa o il giro di finitura, se ci sono).
- Tasca aperta: con il grezzo a parallelepipedo, dove la tasca arriva al bordo del grezzo si allarga fuori dal grezzo e la fresa entra da fuori, diritta. Fuori dal grezzo si arriva fino a circa due raggi più mezzo millimetro. Con altri grezzi non vale e lo si dice. Una tasca aperta si lavora sempre dal bordo verso il centro, anche con l'ordine «dal centro», così la fresa scende fuori dal pezzo.
- Fresa giù: tra un tratto e l'altro e tra un livello e il successivo la fresa non risale se la strada è tutta già svuotata.

### Foratura 2D

- Rompitruciolo: tra un colpo e l'altro la punta sale solo di poco (0 = 0,2 mm) e riparte, al posto della risalita scelta. Utile nel metallo; nel legno è meglio la risalita.
- Colpi che si accorciano: il primo colpo è una passata, ogni colpo dopo è una parte del precedente (0 = 75 %), fino al colpo più corto (0 = un quarto della passata). L'ultima passata, se accesa, resta l'ultimo colpo.
- Ordine più corto: partendo dall'ordine dal più vicino, il giro si accorcia girando al contrario un tratto di fori o spostando un foro in un altro punto, finché si trova qualcosa da migliorare. La strada non è mai più lunga. Oltre 4.000 fori si tiene l'ordine dal più vicino, perché il calcolo diventerebbe troppo lento.

### Filetto 2D

- Entrata e uscita ad arco (Mastercam, FeatureCAM, Inventor CAM): mezzo cerchio in piano, tangente all'elica, dalla parte libera. Il raggio è un massimo: non supera metà del raggio della passata; zero lascia entrata e uscita dritte. La tolleranza (0,002–0,1 mm) dice di quanto i tratti possono staccarsi dal cerchio.
- Entrata graduale a elica (Mastercam): nel primo mezzo giro il raggio va dalla partenza alla misura, già seguendo il passo.
- Numero di ripassi (FeatureCAM): fino a 10 passate in più alla misura; zero vale «Ripassa l'ultimo giro».
- Ultima passata leggera (FeatureCAM, Inventor CAM): le altre passate si dividono il resto, l'ultima toglie solo un velo (0 = 0,05 mm).
- Verso di taglio (Fusion, Inventor CAM, Vectric): dal fondo in su, dall'alto in giù, sempre concorde, sempre discorde. Il filetto resta destro o sinistro come scelto.
- Angolo di partenza (Fusion, FeatureCAM): il punto del giro dove la fresa entra ed esce.
- Più principi (Fusion, FeatureCAM): fino a 8; l'elica avanza di un passo per principio e si ripete sfalsata.
- Ordine dei filetti (Vectric): dal più vicino, come sono stati scelti, strada più corta (mai più lunga di quella dal più vicino).
- Foro passante (FeatureCAM): nel filetto interno l'elica scende oltre il fondo (0 = un decimo del diametro del filetto).
- Avanzamento riferito al tagliente (Modern Machine Shop): nel filetto interno l'avanzamento del centro fresa si riduce di raggio della passata / (raggio della passata + raggio della fresa).
- Avanzamento diverso in entrata e in uscita (Inventor CAM, Mastercam): zero vuol dire quello di taglio.
- Filetto conico per tubi (Fusion, FeatureCAM): il foro si stringe verso il fondo, il perno si allarga; 1 mm di diametro ogni tanti mm di lunghezza (0 = 16). La misura è quella in cima.
- Cerchi del preforo (Vectric): un pulsante nella finestra aggiunge al disegno un cerchio per ogni filetto interno, grande come il preforo della fresa (se manca: diametro del filetto meno il passo).

### Smusso 2D

- Smusso per larghezza (Fusion «Chamfer width», Vectric «Width»): si scrive la larghezza; la profondità è la larghezza divisa per la tangente del semiangolo della V.
- Entrata e uscita ad arco (Fusion, Inventor CAM «Lead-in / Lead-out»): un quarto di cerchio tangente al giro, dalla parte lontana dal bordo. Se all'inizio del giro non c'è spazio, il giro comincia a metà di uno dei suoi tratti più lunghi; se non c'è spazio da nessuna parte il giro si fa senza arco e il programma lo dice.
- Sovrapposizione a fine giro (Fusion «Finishing overlap»): chiuso il giro, la fresa ripassa il suo inizio per la lunghezza data.
- Rallentare negli angoli (Fusion «Feed optimization»): avanzamento ridotto prima e dopo gli spigoli e sulle curve con raggio sotto quello scelto; a scelta solo dove la fresa entra in uno spigolo.
- Punto di ingresso scelto (Fusion «Entry positions»): ogni giro comincia dal suo punto più vicino a quello dato.
- Smusso su curve aperte (Fusion «Tangential extension distance»): la fresa passa dal lato scelto, col bordo a destra se concorde, con un prolungamento dritto all'inizio e alla fine; ogni passata riparte dall'inizio.
- Passate di fianco (PowerMill «Radial stepover / Number of cuts»): a ogni quota la fresa si avvicina al bordo in più giri, dal più lontano. Un giro di fianco che si avvicinerebbe a un'altra curva più dell'ultimo giro non si fa.
- Sovrametallo (PowerMill «Thickness»): le passate lasciano un velo sul fianco; un ultimo giro alla misura lo toglie.
- Ordine delle curve come sono state scelte (Vectric «Use vector selection order»).
- Smusso con fresa a sfera (Vectric «Angle» per le frese a punta tonda): l'angolo dello smusso si sceglie; la sfera tocca il fianco dello smusso in tante passate, dall'alto verso il basso, una curva alla volta. Serve una fresa a sfera.
- Smusso nelle punte e nelle strettoie: dove il giro della V non arriva, una corsa in più che sale verso la punta, senza mai andare oltre lo smusso.

### Incisione con fresa a V

- Intarsio (Vectric «V-Inlay»): due percorsi, la tasca e il tassello, con profondità, spazio per la colla e gioco.
- Prisma in rilievo (Vectric «Prism»): la V passa sui due lati di ogni curva, che resta come uno spigolo in rilievo.
- Incisione rapida (Vectric «Quick Engrave»): la V segue le curve a profondità fissa, anche con riempimento a righe.
- Scanalatura a profondità variabile (Vectric «Fluting»): la V segue la curva scendendo piano all'inizio e, a scelta, risalendo alla fine.
- Trama (Vectric «Texture»): tagli corti in fila, di lunghezza e profondità diverse, dentro le curve chiuse.
- Smusso a spessore costante (Carveco): un giro lungo ogni curva, sempre alla stessa distanza e profondità.
- Soglia degli spigoli (Fusion): la corsa nello spigolo si fa solo sotto l'angolo scelto.
- Passata di finitura (F-Engrave, FreeCAD): si lascia un velo sulla parete, tolto da un'ultima passata.
- Discesa a rampa della fresa piana (Vectric).
- Svuotamento a righe della fresa piana, con l'angolo delle righe (Vectric).
- Verso di taglio della fresa piana scelto a parte.
- Più frese di sgrossatura, dalla più grossa alla più fine; a scelta una fresa conica che affila il fondo prima della V.
- Ordine delle curve come sono state scelte; partenza dal primo punto della curva.
- Incidere il fuori (F-Engrave): si lavora attorno alle curve, fino al bordo dato.
- Larghezza massima dell'incisione.
- Punta piatta nel conto: il conto tiene conto del diametro della punta della V.
- Avviso se l'incisione arriva sotto lo spessore del pezzo (Carveco).
- Passo dell'ultima passata, più fitto sul fondo.
- Limite del tagliente (Fabex): la V non scende oltre la lunghezza del suo tagliente.

### Sgrossatura 3D

- Angoli interni raccordati (Fusion, Minimum Cutting Radius).
- Spirale continua, solo a giri (Fusion, Morphed Spiral; FeatureCAM).
- Salta le zone piccole e le cavità chiuse (Fusion, Minimum Diameter e Machine Cavities; Kiri:Moto).
- Discesa a elica o lungo il profilo (Fusion, Ramp type).
- Punti d'ingresso scelti, anche in un foro già fatto (Fusion, FeatureCAM).
- Più materiale su alcune facce (PowerMill, Component thickness).
- Resta giù tra un tratto e l'altro (Fusion, Maximum stay-down distance).
- Giro di contorno prima delle righe, dopo o mai (Vectric, Carveco).
- Un livello alla volta su tutte le facce (Vectric, Fusion).
- Salta il già lavorato (Vectric, Mastercam).

### Finitura 3D

- Passo dall'altezza delle righine
- Passo uguale sulla superficie
- Ripido a livelli e piano a giri o righe
- Seconda passata di traverso
- Spirale continua
- Angoli dei giri arrotondati
- Passata in mezzo agli angoli
- Piccolo sollevamento tra le passate
- Solo certe pendenze
- Solo il resto di una fresa più grande
- Ripasso degli angoli interni
- Sporgenza oltre il bordo
- Bordo sul punto che tocca
- Facce da non toccare
- Distanza dalle pareti ripide
- Materiale diverso per faccia
- Rallenta nei cambi di direzione
- Entra ed esce ad arco (solo G1)
- Solo salita o solo discesa
- Angolo delle righe automatico
- Più passate a scendere

### Contorno 3D

- Attacco e uscita ad arco
- Giri di fianco
- Giro di finitura
- Ripete l'ultimo giro
- Sovrapposizione alla chiusura
- Rallenta negli angoli
- Scarico degli angoli
- Resta giù tra un giro e l'altro
- Velo finale
- Ultimo giro al contrario
- Più giri di finitura
- Velocità della finitura
- Solo il resto di una fresa più grande
- Angoli interni arrotondati
- Spigoli esterni vivi
- Non taglia fuori dal grezzo
- Partenza scelta da sola
- Ordine dei pezzi
- Ponticelli sui tratti dritti. Con una compensazione chiesta dal postprocessor si usa il percorso di base

### Rilievo 3D

- Sgrossatura: giro lungo le pareti
- Sgrossatura: strati che seguono la forma
- Sgrossatura: strati uguali o scritti a mano
- Sgrossatura: una zona per volta
- Sgrossatura: salta dove ha già tagliato
- Finitura, strada: righe incrociate
- Finitura, strada: incrocio solo sul ripido
- Finitura, strada: spirale dal centro
- Finitura, strada: cerchi
- Finitura, strada: raggi
- Finitura, strada: spirale con la forma del bordo
- Finitura, strada: giri a distanza vera
- Finitura, strada: quota costante
- Finitura, strada: ripido e piano separati
- Finitura, strada: guidato da due curve
- Finitura, strada: scritte e linee sul rilievo
- Finitura, strada: segni di scalpello
- Finitura, strada: zone piane a parte
- Finitura, qualità: altezza delle righine
- Finitura, qualità: solo il resto
- Finitura, qualità: ripassa gli angoli interni
- Finitura, qualità: solo in salita o in discesa
- Finitura, qualità: righe nello stesso verso
- Finitura, qualità: più passate
- Finitura, qualità: rallenta dove gira
- Finitura, qualità: entrata e uscita morbide
- Finitura, qualità: angolo scelto da solo
- Finitura, qualità: confine dove la fresa tocca
- Finitura, qualità: si alza tra una riga e l'altra

### Rilievo rotativo

- Zona X/A e contorni con inversione e margine
- Verso unico
- Offset Y sferica
- Corpi non taglienti e fissaggi dichiarati
- Passo da cresta
- Strati adattati
- Lisciatura entro tolleranza
- Entrate e uscite
- Spirale
- Finitura radiale
- Ripresa da operazione precedente effettiva
- Arrotondamento a diametro

### Foratura 3D

- Riconoscimento e filtri dei fori
- Ordine ottimizzato o scelto
- Colpi decrescenti
- Scarichi brevi e completi
- Entrata lenta dalla superficie reale
- Uscita lenta dal fondo reale
- Compensazione della punta nei passanti
- Controllo di codolo, portapunta e fissaggi dichiarati

### Filetto 3D

- Riconoscimento e filtri
- Ordine breve, manuale o a righe
- Entrata/uscita elicoidale graduale
- Passate radiali decrescenti dal preforo reale
- Velo di finitura e ripassi
- Direzione
- Angolo iniziale
- Più principi
- Conicità
- Avanzamento al tagliente
- Avanzamenti locali
- Controllo preforo/accesso
- Standard metrici e UNC
- Tratto limitato e uscita passante con piano noto

### Laser vettore

- Ordine/priorità
- Punto iniziale e verso
- Tratti sovrapposti una volta sola
- Riempimento tutto insieme, per regione o per oggetto
- Riempimento locale
- Taglio tratteggiato
- Ponticelli
- Entrata/uscita
- Sovrataglio di chiusura
- Semplificazione
- Campione della distanza fra righe
- Campione del fuoco
- Griglia estesa
- Potenza sfumata ai bordi

### Smusso 3D

- Strategie dello Smusso 2D sul bordo della faccia
- Trova da solo gli spigoli
- Angolo minimo dello spigolo
- Fori tondi esclusi per diametro
- Facce da escludere
- Spigoli ripidi saltati
- Spigoli già arrotondati
- Smusso già disegnato nel modello
- Distanza di sicurezza dalle pareti
- Raccordo tondo con fresa a sfera
- Spigoli non orizzontali

### Laser immagine

- Puntini per le foto: Stucki e Jarvis
- Retino da giornale
- Mezzitoni con celle per pollice e angolo
- Schizzo: solo i bordi netti
- Negativo
- Correzione della larghezza del punto
- Angolo in più a ogni passata
- Immagine già pronta, senza ricalcolo
- Potenza minima nella scala di grigi
- Parete inclinata in bianco e nero
- Formula del grigio
- Ridimensionamento morbido
- Regolazioni salvate con un nome
- Prova dell'intervallo tra le righe

### PCB

- Isolamento a passate
- Isolamento con una linea sola (Voronoi)
- Rame tolto solo in una zona
- Una sola fresa per tutti i fori
- Ponticelli del bordo scelti
- Margine del taglio dal bordo
- Pannello di più copie
- Terza fresa per il rame
- Scritte e piste senza piazzola tolte
- Fori ricavati dalle piazzole

### Altre cose in più per le schede

- Taglio della scheda con una fila di fori al posto della fresa: distanza tra i fori, distanza dal bordo e punta a scelta
- Riferimento per girare la scheda a due lati: spine nei fori, staffa ad angolo con la misura vera del grezzo, oppure secondo zero nell'angolo opposto
- Bordo calcolato da solo, a rettangolo o seguendo la forma, quando manca il file del bordo
- Asole e ritagli interni del file del bordo tagliati dalla parte giusta
- Asole fatte con una fila di fori che si sovrappongono
- Ponticelli a forellini, da spezzare a mano
- Terzo foro a chiave: la scheda girata entra in un verso solo
- Marcatori d'angolo incisi fuori dalla scheda, col giro di controllo a mandrino fermo
- Segni di riferimento sul rame (tondi, croci o scacchi) con la loro apertura nella maschera
- Linea di mezzo per le piste sottili, al posto dell'isolamento sui due lati
- Tratti in comune tra due giri di isolamento fresati una volta sola
- Taglio in più dove due piazzole sono troppo vicine perché la fresa ci passi
- File dei fori con le ripetizioni, letti per intero
- Spessore del biadesivo nel conto della profondità
- Isolamento solo fuori o solo dentro
- Distanza dal rame dove la pulizia si ferma
- Larghezza vera del taglio della punta a V, da punta, angolo e profondità
- Ripasso del punto di chiusura
- Passate in più solo sulle piazzole
- File riconosciuti dal nome, anche maschera, serigrafia e i nomi di Eagle

### Altre cose in più per fori, laser e tagli

- Fori: sosta sul fondo, solo puntatura, puntatura prima della punta, profondità corretta per la punta a cono
- Fori: diametri portati alle punte che hai, più file di fori nello stesso lavoro con le punte uguali unite
- Laser: pausa all'inizio e alla fine del taglio, per forare il materiale
- Laser: griglia di prova con potenza, velocità, intervallo e numero di passate, coi valori incisi accanto
- Aria compressa accesa o spenta per ogni lavorazione
- Asola a misura, da una linea o da due punti
- Ponticelli da una linea: un ponticello in ogni punto dove la linea incrocia un taglio

## Strumenti del CAM oltre alle lavorazioni

- **Guida a pulsanti accesi**: una striscia dice a che passo sei e il pulsante da premere è acceso, dal file (anche una foto) alla simulazione.
- **«Passo passo»** in cima a ogni finestra delle regolazioni: cinque righe col disegno che dicono cosa fare per quella lavorazione.
- **Macro del CAM**: lavori pronti (spiana il pezzo, taglia fuori il pezzo, fora tutti i cerchi, smussa tutti i bordi, sgrossa e finisci) e «Salva come macro».
- **Assistente AI**: scrivi o detti quello che vuoi fare; prepara le lavorazioni, spiega i passi e rifiuta i valori fuori misura. Non manda niente alla macchina.
- **Codici da incidere**: QR, Data Matrix, Aztec, PDF417 e codici a barre, per il laser, l'incisione o il rame di una scheda.
- **Copie con dati che cambiano**: numeri di serie, date e righe di un elenco su ogni copia, in una scritta o in un codice.
- **Lettura dei progetti Makera Studio** (MKS e MKC, anche storici): grezzo, modelli, facce scelte, frese e lavorazioni riconosciute; i dati originali restano conservati.
- **Cicli automatici**: si scelgono le geometrie, si fanno gruppi ed esclusioni, si trascinano le ricette e si vede l'anteprima NC separata.
- **Libreria utensili**: «Le mie frese» distinta dal catalogo completo, modelli 3D ruotabili delle famiglie di frese, scheda tecnica, immagini di 31 frese del catalogo, parametri di taglio per materiale, trasferimento in JSON.
- **Controllo del file NC finale**: i sovrametalli si misurano sul programma vero, con la forma reale della fresa; la verifica di un NC produce il certificato.
- **Simulazione**: asportazione del materiale, fresa 3D completa con tagliente, gambo e attacco, velocità regolabile, anteprime dei materiali e dei grezzi.
- **Disegno 2D**: forme, testi modificabili, operazioni tra forme, espressioni numeriche, modifica parametrica; importazione SVG, DXF, PDF ed EPS con livelli, colori e blocchi.
- **Immagini**: ritaglio, rotazione e correzioni, vettorizzazione, bassorilievi da immagine anche TIFF a 16 bit, preparazione laser.
- **Rilievi e modelli**: composizione dei rilievi, cavità dal rilievo, mappe di altezza e pendenza, sezioni XY/XZ/YZ, misure sui modelli, diagnosi della mesh.
- **Intarsi e incastri**, **PCB fronte-retro** con pulizia selettiva e mappe superficiali, **editor dei percorsi** per laser, più utensili, sequenze miste e tratti rotativi XYZ+A.
- **Postprocessor e profili NC modificabili**, macro prima e dopo le lavorazioni, importazione di un NC come vettori modificabili ed esportazione SVG e DXF.
- **Profilo Makera Z1 / Z1 Pro** con i limiti dichiarati dalla macchina; i limiti manuali più restrittivi restano.
- **Interfaccia** in cinque lingue (italiano, inglese, tedesco, francese, spagnolo), quattro stili (Petrolio, Chiaro, Scuro, Schiarito), guida integrata.
- **Aggiornamenti**: controllo automatico ogni 30 minuti, novità della versione, scaricamento con avanzamento, installazione e riavvio dal programma.

Ancora con il motore precedente, in attesa della riscrittura: il Rilievo 3D libero e le lavorazioni libere a 3 e 4 assi.

## Sulla macchina: cosa offre il controllo

- **Collegamento in Wi-Fi** alla Makera Z1 / Z1 Pro, collegamento rapido all'ultima macchina con ricerca di ripiego, potenza del segnale (RSSI).
- **Pagina Macchina** compatta anche sui portatili: quattro coordinate, movimento X/Y e A/Z affiancati, frese in una riga, console richiudibile.
- **Due cursori della velocità**, uno per il lavoro (avanzamento) e uno per il mandrino (giri), dal 10 al 200%, collegati ai valori dichiarati dalla macchina.
- **Mandrino, laser e utensile** con barre dinamiche: pilotaggio del motore, calo dei giri, temperatura del mandrino; cambio utensile con il modello 3D della fresa.
- **Allestimento in 3D** con i pezzi veri: piano sacrificale in MDF, staffa L (Anchor1) da 5 o 10 mm, morsa a basso profilo con ganasce che si chiudono sul grezzo, 4° asse, morsetti laterali e staffe dall'alto che si agganciano ai fori del piano e vanno a battuta sul pezzo, letto sottovuoto, CoinVise per monete e dischi con appoggio sotto o sopra.
- **Lavorazione guidata** passo per passo: grezzo e fissaggio, origine (anche con la sonda 3D o come nel CAM), sonda automatica, opzioni, avvio; controllo facoltativo con il laser rosso del giro attorno al lavoro.
- **Simulazione del file NC** con asportazione sul grezzo, fresa 3D che gira, barra collegata alla riga in esecuzione; archi G17, G18 e G19 e quarto asse letti correttamente.
- **Sonda 3D e sonda a filo** con avvicinamento facoltativo dal riferimento e dalle misure del pezzo, punto di partenza dentro il pezzo, riepilogo dell'ultima tastatura con i dati del firmware.
- **Diagnostica**: uscite e ingressi in tempo reale, prova guidata dei finecorsa, accessori installati.
- **Archivio file** sulla scheda della macchina, apertura dei progetti Makera tramite il loro NC, **aggiornamento del firmware**, **parametri** consultabili anche senza collegamento, **telecamera**.
- **Chiudi NC protetto**, avvisi chiari quando un progetto e il suo NC non si associano, cinque lingue e quattro stili.
<!-- inpiu:fine -->

## A chi serve

Il controllo aggiornamenti parte all'avvio e ogni 30 minuti. Puoi avviarlo anche con **Cerca aggiornamenti**, accanto a Informazioni. Quando trova una nuova versione, lo stesso pulsante diventa **Aggiorna** e pulsa leggermente finché non aggiorni; al passaggio del mouse mostra le novità. Un clic scarica l'installer dal canale pubblico AlbRelic, installa nella stessa cartella del programma e riavvia il programma. Durante una lavorazione o un trasferimento l’installazione resta bloccata; salva prima gli eventuali progetti CAM modificati. Le versioni precedenti con il solo collegamento alla pagina di download richiedono una prima installazione manuale del nuovo setup.

MillDeck è un'applicazione Windows per chi prepara lavorazioni CNC e usa una Makera Z1 o Z1 Pro. Riunisce disegni e modelli, percorsi utensile, anteprima e controllo macchina: è utile quando si vuole passare dalla preparazione del pezzo alla lavorazione senza esportare un file NC e riaprirlo manualmente in un altro programma.

Il CAM funziona anche senza macchina collegata. Si possono preparare e salvare progetti, calcolare percorsi ed esportare file NC da usare successivamente.

## Dalla preparazione alla macchina

Le tre sezioni condividono la stessa finestra:

| Sezione | A cosa serve |
| --- | --- |
| **CAM** | Importare geometrie e immagini, impostare materiale e grezzo, scegliere frese, calcolare percorsi, esaminare anteprima, simulazione e certificato di precisione. |
| **Lavorazione** | Caricare il file NC e seguire la preparazione di grezzo, origine, sonda e opzioni prima dell'avvio. |
| **Macchina** | Collegare la Z1, gestire movimenti, allestimento, file, diagnostica, firmware e parametri. |

**Invia alla macchina** trasferisce dal CAM alla Lavorazione i percorsi attivi della faccia corrente, mantenendo numerazione utensili, intestazione `;@MKR`, miniatura, origine, materiale e grezzo. Se necessario, ricalcola il lavoro. Il trasferimento carica il file; l'esecuzione parte dal comando **Avvia**.

Il cambio di sezione conserva progetto, selezioni, risultati CAM e stato del controller. STOP e indicazione di collegamento restano nella barra comune.

## Casi d'uso e strumenti

- **Pannelli e parti da disegno:** importa SVG o DXF e prepara tasche, contorni, fori, filetti, smussi, incisioni a V e spianature.
- **Disegno e testi:** crea e modifica linee, archi, Bézier e nodi; usa snap, quote, taglio, estensione e raccordi. Importa caratteri TTF/CXF e adatta il testo a un'area o a una curva, con anteprima della larghezza di incisione.
- **Modelli e rilievi:** importa STL, OBJ o STEP/STP e prepara lavorazioni 3D; sono presenti percorsi rotativi per lavorazioni con quarto asse e gestione della faccia superiore e inferiore.
- **Composizione dei rilievi:** dal comando Rilievo combina immagini e modelli in livelli regolabili, con maschere e pennelli per alzare, abbassare, levigare, raccordare e timbrare. Il modello resta modificabile e le modifiche sono annullabili.
- **Intarsi:** genera maschio e femmina coordinati, a parete dritta, a gradini o a V, con gioco e spazio per la colla. L'incisione mediana supporta anche frese sferiche e coniche sferiche, pulizia con fresa piana e passata finale.
- **Forme 3D:** crea bombature, cavità, forme di rivoluzione e sezioni trascinate lungo guide, anche intrecciate. Le ricette restano modificabili nel progetto.
- **Incisione artistica:** prepara fotografie a punti, linee o motivi, texture, scanalature con rampe e guilloche. L'incisione a diamante usa un allestimento dichiarato e confermato, con mandrino spento e precarico distinto dal segno nominale.
- **Riprese 3D:** conserva il volume residuo delle operazioni selezionate e lo usa per riprendere angoli e zone rimaste con una fresa più piccola. Disponibile per grezzi parallelepipedi sulla faccia superiore, in progetti XYZ senza mappa superficiale o sequenza mista attiva.
- **Livelli intermedi:** nelle regolazioni della Tasca 3D attiva Livelli intermedi di ripresa e scegli un passo inferiore alla passata principale. Offset, righe e adattiva riprendono dal basso verso l’alto il materiale rimasto tra i livelli; le fasce ancora piene vengono preparate entro la profondità ammessa. Fresa piana sulla faccia superiore di un grezzo parallelepipedo in XYZ, senza mappa o fase mista. Con Barile/Profilo e assieme dichiarato sono disponibili nella Tasca 3D a giri, parallela o adattiva, anche con Regioni nell’ordine Completa una regione alla volta e con Finitura 3D. Risoluzione automatica o regolabile; una ripresa già collegata conserva lo stock precedente e la sua risoluzione. Calcola questo comprende i predecessori reali, con limiti, protezioni e finitura mantenuti.
- **Quote piane nella sgrossatura:** nelle regolazioni della Tasca 3D attiva Rileva quote piane per aggiungere i livelli orizzontali della mesh alle strategie a offset e a righe. Le facce a quote diverse conservano i propri fondi, con sovrametallo, profondità e massima passata rispettati. L’opzione è salvata nel progetto; nell’adattiva il riconoscimento è già automatico.
- **Finitura Pencil:** nelle regolazioni del Rilievo 3D scegli Pencil per seguire angoli e gole a doppio contatto con una fresa sferica. Tolleranza, soglia angolare, verso delle tracce, sovrametalli, facce e limiti sono salvati nel progetto. Disponibile in XYZ senza mappa superficiale; considera tutti i modelli presenti per escludere i tratti non accessibili.
- **Cresta costante:** imposta l’altezza massima della cresta nelle regolazioni del Rilievo 3D. Con una fresa sferica il passo viene calcolato sulla superficie della mesh, anche su pendii e pareti verticali, con bordi e fori conservati. Altezza, passo massimo, orientamento, verso e sovrametalli restano nel progetto. Disponibile in XYZ senza mappa superficiale; le zone non raggiungibili vengono segnalate.
- **Sgrossatura adattiva 3D:** nelle regolazioni della Tasca 3D scegli Adattiva 3D. Il passo laterale regola il carico, la passata limita la profondità assiale e gli ingressi sono elicoidali; il tuffo nelle zone strette richiede una scelta esplicita. Usa una fresa piana sulla faccia superiore di un grezzo parallelepipedo in XYZ, senza mappa superficiale. Sovrametalli, facce selezionate e materiali già tolti sono considerati nel calcolo; il comando Residuo 3D permette di ridurre i tagli a vuoto nelle riprese. Le zone escluse per il codolo vengono segnalate.
- **Finiture proiettate:** nel Rilievo 3D scegli Radiale, Circolare concentrica, Spirale proiettata o Righe incrociate. Regola centro, raggi, settore e verso; la spirale comprende il giro sul bordo esterno. Le tracce seguono i modelli con fresa sferica o piana, conservando fori, facce selezionate, origine e limiti di profondità. Le zone escluse per superfici da preservare o ingombri dichiarati vengono segnalate. Disponibili in XYZ senza mappa superficiale, anche nelle riprese dal residuo.
- **Finitura elicoidale:** nel Rilievo 3D scegli Elicoidale continua per scendere lungo contorni chiusi su più livelli, con discesa per giro e tolleranza regolabili e un giro finale a quota fissa. Fresa piana o sferica in XYZ senza mappa superficiale; origine, verso, sovrametalli, facce e profondità restano nel progetto. Cambi di topologia e ingombri separano le regioni con retrazione. Le riprese conservano la discesa continua ed escludono le eliche interamente a vuoto.
- **Finiture tra guide:** nel Rilievo 3D scegli due curve aperte o chiuse, oppure superfici del modello che delimitano un corridoio continuo secondo Angolo. Le passate si adattano fra le guide e vengono proiettate sul pezzo; il numero può essere esplicito o ricavato dal passo laterale in XY. Per le superfici scegli le facce dai pulsanti della guida nel percorso. Curve, cuciture, verso e parametri restano nel progetto; le superfici seguono i modelli, anche appena creati in memoria. Fresa piana o sferica in XYZ senza mappa superficiale, anche nelle riprese. Le guide incompatibili vengono segnalate senza produrre un NC parziale.
- **Limiti e protezioni 3D:** nelle regolazioni di Tasche e Rilievi attiva confini chiusi liberi, con fori, scostamento e contenimento dell’asse o dell’utensile. Aggiungi i modelli da proteggere e scegli le facce dai pulsanti Protezione nel percorso, con distanza regolabile. Le tracce escluse vengono separate con retrazione; la sgrossatura adattiva pianifica anche gli ingressi nell’area consentita. Ricette salvate e disattivabili, in XYZ con fresa piana o sferica, anche nelle riprese.
- **Limite al contatto:** nel Rilievo 3D puoi riferire i contorni alla punta/asse oppure al contatto della parte sferica sul modello. Disponibile con fresa sferica per righe, Quota costante, Ripido/Piano, Pencil, radiale, circolare, spirale, incrociata e due guide, in XYZ senza mappa. Usa il contenimento del contatto; sono ammessi scostamento, fori, superfici protette e sovrametallo sul fondo. Il sovrametallo laterale è disponibile soltanto a profondità singola nelle finiture a righe, Quota costante, Ripido/Piano, Pencil, radiale, circolare, spirale e incrociata, con controllo del contatto originale anche sulle pose del NC esportato. Senza sovrametallo laterale, Più profondità ripete l’impronta finale rialzata in Z con la passata dell’utensile arrotondata per difetto al millesimo; strati e ingressi rispettano modello e protezioni. L’asse può superare il bordo del modello; l’estensione comprende il raggio della fresa e l’eventuale margine laterale, mentre il contatto resta sulle facce selezionate e dentro il contorno. La scelta resta nel progetto; i progetti precedenti mantengono il riferimento alla punta/asse.
- **AI locale per le immagini:** da Modifica immagine scegli scontorno U²-Net ONNX/rembg o profondità Depth Anything V2 Small HF. Configura Python, dipendenze e modelli già presenti sul computer; scegli CPU o CUDA compatibile. Anteprima, annullamento e creazione della copia conservano l’originale, le misure e la trasparenza. La profondità può aprirsi nel normale Rilievo. I modelli non sono inclusi nell’installer né scaricati automaticamente.
- **Dati tecnologici degli utensili:** nelle regolazioni dell’utensile apri le proposte da velocità di taglio e carico per dente, con formule e limiti macchina visibili. Giri, avanzamento, impegno e profondità cambiano soltanto con **Applica**. La libreria conserva assiemi, produttore, fonti e ricette per materiale; i valori manuali restano modificabili. Regolazioni facoltative riducono l’avanzamento su rampe e curve. Con assieme dichiarato, Barile e profili meridiani reali supportano le sei finiture Rilievo 3D XYZ a righe, radiale, circolare, spirale, incrociata e tra guide, anche a più profondità e nelle riprese dal residuo, con facce selezionate, sovrametalli, limiti riferiti al centro e protezioni. L’assieme scelto nella ripresa modifica soltanto l’utensile dell’operazione, conservando la libreria. Barile e Profilo supportano anche Tasca 3D XYZ a giri, parallela o adattiva a livelli Z orizzontali, con passata e passo laterale dichiarati, partendo dal grezzo pieno oppure dal residuo collegato della ricetta. Le strategie a giri e adattiva richiedono un raggio minimo positivo del tagliente. La Tasca ammette l’ingresso in rampa lineare a angolo fisso 0,1–45°; la lunghezza massima limita il percorso XY di discesa, con 0 senza limite. Solo nella Tasca adattiva sono disponibili anche Elica ad angolo fisso e Angolo automatico. Quest’ultimo richiede una distanza positiva per singolo ramo e non si combina con Elica. Il percorso deve consentire l’ingresso con l’utensile e l’assieme dichiarati; quando non è dimostrabile il calcolo si arresta, conservando angolo e impostazioni. L’opzione Finitura 3D aggiunge righe che seguono la superficie dopo la sgrossatura, rispettando la profondità iniziale e il fondo effettivo della Tasca; il volume lavorato conserva le verifiche di tagliente, corpo e rapidi. Riconosci e raggruppa le regioni consente di completare una regione alla volta nelle Tasche sagomate a giri, parallele o adattive, anche con livelli intermedi, usando lo stesso volume lavorato e terminando la finitura di ciascuna regione prima di passare alla successiva. La ripresa ritaglia i singoli intervalli delle tracce, conservando lo snapshot originale e la sua risoluzione. L’opzione Ultima passata sottile riserva una passata finale in mm a partire dal fondo effettivo quantizzato, conservando i piani reali. Il valore deve essere positivo e restare almeno 0,001 mm sul reticolo NC, non superare la passata ordinaria ed essere inferiore alla profondità utile. Le proposte complete di impegno laterale (ae), profondità (ap), avanzamento e tuffo usano il modello laterale dichiarato e un limite di potenza in W derivato conservativamente dall’intero meridiano, senza misurare il carico reale nel materiale. Tagliente, codolo e portautensile conservano la propria geometria nei controlli continui e nella verifica del NC finale; il materiale incerto resta presente. Sulla faccia superiore di un grezzo parallelepipedo si possono scegliere le facce e seguirne le quote piane; confini con fori, contenimento e superfici protette usano i limiti riferiti al centro utensile, riletti nel NC finale e nel certificato. Restano esclusi quarto asse, mappa superficiale e sequenza mista attiva. **Proponi sul residuo verificato** comprende le riprese Tasca 3D parallela con fresa cilindrica, sferica, conica sferica, V-Bit o Engraving. Per il Rilievo sagomato ordinario a più profondità usa uno snapshot con sorgenti anteriori; tra guide richiede passate automatiche. Confronta quattro coppie di impegno e profondità sul NC completo, conservando il materiale incerto; la potenza indicata è una maggiorazione conservativa del modello. La scelta temporanea dello snapshot non collega una ripresa. Sulla ripresa Barile/Profilo già collegata usa esclusivamente il residuo della ricetta e valuta il NC realmente ritagliato, compresi ingressi, risalite e rapidi, conservando il collegamento. Nelle riprese sagomate Rilievo e Tasca dal residuo i trasferimenti richiedono estremi XYZ noti dal programma precedente: cambi utensile e ritorni macchina con posizione ignota vengono rifiutati. L’assieme fisico dichiarato nell’utensile deve coincidere con l’eventuale duplicato nella ripresa. Per le sagome restano esclusi i limiti riferiti al contatto.
- **Sovrametalli 3D:** regola separatamente il materiale da lasciare sulle pareti in XY e sul fondo lungo Z. Sferiche, frese a V e coniche a punta sferica conservano la propria sagoma sui pendii; Pencil e finitura combinata riconoscono i contatti con il margine. Controllo continuo in XYZ senza mappa, anche sul NC finale dopo arrotondamento, limiti, riprese e conversione delle unità. Con margini attivi le strategie classiche generano percorsi lineari, mantenendo le quote piane già rappresentabili. Valori non negativi, con zero per rimuovere il relativo margine; regolazioni salvate e annullabili.
- **Ordine per regioni:** nelle Tasche 3D e nei Piani orizzontali puoi lavorare tutte le regioni per livello oppure completarne una alla volta, compresi livelli intermedi ed eventuale finitura della cavità. Fori e isole restano conservati; le cavità con una bocca comune vengono raggruppate. Fresa piana o sferica dalla faccia superiore in XYZ, senza mappa o fase mista; i Piani richiedono la fresa piana. Profondità, limiti, protezioni e riprese rimangono applicati; ricetta salvata e regolazioni annullabili.
- **Finitura dei piani:** nel Rilievo 3D scegli Piani orizzontali per lavorare le regioni piane della mesh alle rispettive quote, con offset, righe parallele o giro sul bordo. Fresa piana in XYZ senza mappa superficiale; fori, sovrametalli, facce, profondità e limiti restano applicati, con l’intero ingombro di taglio nel piano. Sono disponibili protezioni, riprese dal residuo e combinazione con la finitura dei ripidi. Ricetta salvata e regolazioni annullabili; le zone non accessibili vengono segnalate.
- **Finitura combinata:** nel Rilievo 3D scegli le strategie per zone piane e ripide, con soglia 0–90° sul piano XY, fascia di sovrapposizione, ordine e passi indipendenti. Le ricette delle finiture scelte restano disponibili; facce, origine, sovrametalli, limiti, protezioni e riprese vengono conservati. Usa lo stesso utensile piano o sferico in XYZ, senza mappa superficiale; Pencil e Cresta richiedono la sferica. Le zone senza tracce accessibili vengono segnalate.
- **Circuiti stampati:** importa Gerber ed Excellon per preparare isolamento del rame, contorno e fori.
- **Incisione laser:** prepara percorsi da vettori o immagini PNG, JPEG e BMP, con parametri di potenza, velocità e passate. L'esecuzione richiede l'allestimento adatto.
- **Editor dei percorsi:** modifica tratti e avanzamenti dei percorsi calcolati, con anteprima e cronologia salvata nel progetto. Nei percorsi laser XYZ conserva potenza e fuoco, con collegamenti a laser spento. Nell’incisione a V con due utensili, i blocchi distinguono T effettivo e nome utensile; tuffi, cambi utensile e accessori restano quelli della rispettiva fase. Le modifiche si applicano esplicitamente, si conservano riaprendo il progetto e vengono invalidate se cambia il contesto. Le fasi miste Z1/Z1 Pro mantengono NC separati. Nel CAM autonomo, i contorni compensati LinuxCNC ammettono rette e archi interni G17 a Z costante, tangenti fra rette, con G41/G42 a raggio o usura dichiarati; questo ramo esclude G18/G19, eliche e archi terminali. Nei percorsi rotativi attorno a X con uscita Makera in millimetri, l’editor opera sui tratti lineari: divide, conserva o elimina porzioni e modifica F anche su frazioni di riga. XYZ e A in gradi vengono interpolati separatamente; i collegamenti risalgono alla quota sicura del blocco e conservano posa finale e cronologia. Prolunga usa millimetri XYZ sui tratti con spostamento lineare e gradi sui tratti di sola A; Sostituisci richiede punti XYZ+A espliciti e conserva i giri. Le terne XYZ dei percorsi non rotativi e laser restano invariate. La stima dei tempi esclude i trasferimenti con partenza ignota.
- **Preparazioni ricorrenti:** usa librerie di frese e materiali, duplica gli utensili nella libreria personale e importa o esporta le relative impostazioni.
- **Esame del percorso:** consulta anteprima, simulazione e certificato geometrico; puoi anche aprire un NC esterno e confrontarlo con il progetto. Il certificato non misura tutte le lavorazioni: laser e movimenti con asse A hanno limitazioni esplicite.

Sono disponibili forme geometriche, spostamento, rotazione, scala, serie, specchiatura e tracciamento da modello.

Per riprendere un progetto Makera, usa **Apri** e scegli il `.mks` o `.mkc`; entrambi sono accettati anche come file passato all'avvio. L'apertura importa vettori, mesh, gruppi e lavorazioni riconosciute nel progetto CAM. Le strutture del contenitore supportate sono:

| Variante | Contenuto riconosciuto |
| --- | --- |
| Makera Studio MKS | Manifesto `makera.prj`, scena binaria `makera.bin` con struttura `scene_v3` o `scene`. |
| MKC storico con nomi del progetto | Una sola coppia nella radice, per esempio `Pwr5V.mkc` e `Pwr5V.mkc.bin`, più il marcatore `makera`; scena `scene`. |
| MakeraCAM MKC con nomi fissi | Manifesto `makera.mkc`, scena `makera.bin` con struttura `scene` e nodi senza attributi estesi. |
| MakeraCAM MKC con nodi estesi | Gli stessi nomi fissi e la stessa intestazione `scene`, con quattro byte aggiuntivi di attributi per nodo. |

Nelle scene `scene`, i percorsi possono avere il marcatore di classe `GCodeGeometry` oppure gli attributi senza tale marcatore. Se sono presenti entrambi i manifesti fissi, viene usato `makera.prj` e compare un avviso; i nomi fissi hanno precedenza sulla coppia storica. Un contenitore con sole impostazioni viene segnalato come tale. Manifesti JSON fino a 16 MiB e scene binarie fino a 1 GiB; coppie storiche ambigue, scene sconosciute o incomplete e trasformazioni non finite interrompono l'importazione.

Il riconoscimento segue il contenuto, senza attribuire una versione autore dalle date ZIP. La [release MakeraCAM 0.1.5.0](https://github.com/MakeraInc/MakeraCAM/releases/tag/v0.1.5.0) annuncia un cambio incompatibile della struttura MKC. Le famiglie storiche e successive qui descritte sono documentate nelle [provenienze dei campioni](prove/makera_nc/provenienza_mkc.json): le date ufficiali attestano l'epoca pubblica dell'allegato storico; lo smusso dedicato del campione successivo è collegato per inferenza alle funzioni annunciate nella [0.2.0.0](https://github.com/MakeraInc/MakeraCAM/releases/tag/v0.2.0.0). La versione esatta che ha salvato quei MKC resta non dichiarata; questi dati non associano ogni layout a una singola release.

Sono convertiti i tipi riconosciuti di tasca, contorno, foratura e filettatura 2D/3D, rilievo 3D e smusso 2D MKC. Le lavorazioni di tipo non riconosciuto non vengono convertite e sono segnalate negli avvisi. Quelle riconosciute ma prive di utensile, selezioni o altri dati necessari si conservano disattivate. Diametro e tipo dell'utensile devono essere dichiarati; per le frese a V servono anche punta e angolo, per le coniche a punta sferica raggio della punta e lunghezza del tagliente. Una geometria incompleta non viene sostituita da una fresa presunta. Controlla macchina, grezzo, origine, facce, selezioni, profondità e utensili; completa i percorsi disattivati e ricalcola nel CAM.

Il salvataggio nativo accetta esclusivamente `.adlcam`, incorpora modelli 3D e immagini e non sovrascrive i sorgenti `.mks` o `.mkc` con un formato diverso. Il progetto può riaprire i dati incorporati senza i file originali. Per la macchina serve il programma `.nc` calcolato ed esportato dal CAM: il contenitore Makera e le sue eventuali traiettorie interne non lo sostituiscono.

## Disponibilità e installazione

Lo stato dichiarato del progetto è **Integrazione privata**, con distribuzione **Solo A Pagamento**. I materiali del progetto non indicano un collegamento pubblico di download.

Il programma dispone di una procedura di installazione Windows `.exe`. Se il pacchetto viene fornito dall'autore, avvia `MillDeck-Setup-<versione>.exe`, scegli la lingua e segui la procedura. La destinazione predefinita è `%LOCALAPPDATA%\Programs\MillDeck`; il collegamento sul desktop è facoltativo.

Servono Windows 10 o successivo su sistema compatibile x64 e Microsoft Edge WebView2 Runtime. Per il controllo macchina, PC e Z1 devono poter comunicare sulla rete locale.

Al primo avvio, segui la schermata di attivazione e inserisci la chiave di licenza. L'attivazione richiede Internet; in seguito la licenza viene controllata localmente. Un eventuale periodo di prova dipende dall'offerta autorizzata per il prodotto e non è garantito dalla presenza della schermata.

### Avvio da sorgente

Sono necessari anche Rust con toolchain MSVC e gli strumenti C++ di Windows. Dalla cartella del progetto:

```powershell
cargo run
cargo run -- "C:\Lavori\pezzo.adlcam"
```

Il programma accetta all'avvio anche progetti `.mks` e `.mkc`. Il progetto modificabile si salva esclusivamente in `.adlcam`. L'accesso all'interfaccia resta soggetto all'attivazione prevista.

## Uso essenziale

1. Apri **CAM** e crea o carica un progetto. Verifica la Z1 / Z1 Pro riconosciuta dal controller e imposta materiale, dimensioni del grezzo e origine.
2. Importa disegni, modelli o immagini e posizionali sul grezzo.
3. Aggiungi i percorsi, seleziona gli oggetti da lavorare e imposta utensili, profondità, passate, avanzamenti e quote.
4. Calcola i percorsi attivi della faccia corrente. Esamina anteprima, simulazione e avvisi; salva il progetto `.adlcam`.
5. Esporta il file `.nc`, oppure scegli **Invia alla macchina** per aprirlo in **Lavorazione**.
6. In **Macchina**, usa **Collega macchina** e **Cerca nella rete**, oppure inserisci l'indirizzo IP. Configura l'allestimento coerentemente con i fissaggi presenti.
7. In **Lavorazione**, completa i passaggi proposti per grezzo, origine, sonda e opzioni, quindi usa **Avvia**. I lavori laser seguono una procedura dedicata.

Il controller e il CAM integrato usano **Makera Z1 e Z1 Pro**, con il profilo NC Makera associato alla macchina. La selezione delle altre CNC e la gestione dei profili NC generici appartengono ad **ADL CAM autonomo**, che conserva anche l'esportazione per Z1 / Z1 Pro.

### Comandi CAM

I comandi operano senza aprire la finestra principale:

```text
MillDeck.exe --calcola progetto.adlcam risultato.nc [movimenti.bin]
MillDeck.exe --certifica progetto.adlcam risultato.nc
MillDeck.exe --verifica progetto.adlcam esterno.nc [frese.json]
MillDeck.exe --confronta primo.nc secondo.nc
MillDeck.exe --apri disegno.svg
```

`--calcola` scrive il file NC; `--certifica` e `--verifica` producono un rapporto JSON; `--confronta` produce un confronto testuale; `--apri` restituisce in JSON i contorni di un disegno supportato. Le parentesi quadre indicano argomenti facoltativi.

## Progetti, dati e limiti

I progetti si salvano in `.adlcam` e i lavori si esportano in `.nc`. I progetti precedenti che conservano soltanto riferimenti a modelli o immagini richiedono le sorgenti originali fino alla riapertura e al nuovo salvataggio con dati incorporati.

Impostazioni, libreria personale, solidi e lavori passati al controller sono conservati in `%LOCALAPPDATA%\MillDeck`; i file del passaggio CAM si trovano nella sottocartella `lavori_cam`. I programmi autonomi mantengono le proprie cartelle dati.

IGES non è supportato: per i solidi usa STEP/STP, STL o OBJ. L'importazione dei formati supportati può presentare limiti sulle entità o sulle lavorazioni contenute. Anteprima, tempi stimati e certificato descrivono il modello e il percorso calcolati; non costituiscono una misura del pezzo fisico.

L'interfaccia è disponibile in italiano, inglese, tedesco, francese e spagnolo. Le licenze e le attribuzioni delle librerie importate sono consultabili nel CAM tramite **Licenze** e in `dati/cam/licenze.json`.

## Schermate

| Schermata | Immagine |
| --- | --- |
| ![MillDeck — schermata 01](images/screenshots/01.png) | ![MillDeck — schermata 02](images/screenshots/02.png) |
| ![MillDeck — schermata 03](images/screenshots/03.png) | ![MillDeck — schermata 04](images/screenshots/04.png) |
| ![MillDeck — schermata 05](images/screenshots/05.png) | ![MillDeck — schermata 06](images/screenshots/06.png) |
| ![MillDeck — schermata 07](images/screenshots/07.png) | ![MillDeck — schermata 08](images/screenshots/08.png) |
| ![MillDeck — schermata 09](images/screenshots/09.png) | ![MillDeck — schermata 10](images/screenshots/10.png) |
| ![MillDeck — schermata 11](images/screenshots/11.png) | ![MillDeck — schermata 12](images/screenshots/12.png) |
| ![MillDeck — schermata 13](images/screenshots/13.png) | ![MillDeck — schermata 14](images/screenshots/14.png) |
| ![MillDeck — schermata 15](images/screenshots/15.png) | ![MillDeck — schermata 16](images/screenshots/16.png) |
| ![MillDeck — schermata 17](images/screenshots/17.png) | ![MillDeck — schermata 18](images/screenshots/18.png) |
| ![MillDeck — schermata 19](images/screenshots/19.png) | ![MillDeck — schermata 20](images/screenshots/20.png) |
| ![MillDeck — schermata 21](images/screenshots/21.png) | ![MillDeck — schermata 22](images/screenshots/22.png) |
| ![MillDeck — schermata 23](images/screenshots/23.png) |  |

## Organizzazione del progetto

Il controller è in `src/controller` e `ui/controller`; il motore CAM è in `src/cam`, con servizi in `src/cam_app.rs` e interfaccia in `ui/cam`. I servizi condivisi sono in `src/comune.rs`, la navigazione in `ui/comune`. Dati, immagini e traduzioni mantengono spazi separati.

MillDeck è il progetto principale e condivide componenti CAM e controller con ADL CAM e ADL CNC. Lo sviluppo può partire da uno qualsiasi dei tre progetti: al termine di ogni intervento `strumenti/release_coordinata.py` propaga le modifiche comuni e salva automaticamente il lavoro con commit e push nei repository interessati. Le release si pubblicano su richiesta e comprendono MillDeck e i programmi autonomi che richiedono un aggiornamento. Le regole sono descritte in [Integrazione e sviluppo coordinato](ISTRUZIONI_INTEGRAZIONE.md).

MillDeck è un software indipendente sviluppato da Alberto DevLabs. Non è un prodotto ufficiale Makera e non è affiliato a Makera. I marchi citati appartengono ai rispettivi titolari.
