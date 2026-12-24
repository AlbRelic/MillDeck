# MillDeck · Registro delle versioni

Tutte le novità, versione per versione, dalla più recente alla prima.

## Versione 0.1.39 · 24/12/2026

- Guida a pulsanti accesi, dalla foto alla simulazione: il programma accende ogni volta il pulsante da premere (misure del pezzo, file, «Modelli e rilievi», «Rilievo da immagine», anteprima, «Crea rilievo», prima fresa, seconda fresa, «Calcola», simulazione).
- «Passo passo» in cima a ogni finestra delle regolazioni: cinque righe col disegno che dicono cosa fare per quella lavorazione, per tutte e venti le lavorazioni, anche l'incisione a V.
- Con una foto il programma non crea più una lavorazione vuota: apre «Rilievo da immagine».
- «Annulla» nella finestra delle regolazioni toglie la lavorazione appena aggiunta, se è ancora vuota.
- Dopo la sgrossatura la finitura del rilievo nasce già con la fresa tonda.
- Progetti di Makera Studio a due facce: si aprono sulla faccia che ha le lavorazioni, e la finitura 3D con profondità 0 resta accesa e lavora fino al fondo del modello.
- Simulazione: inquadratura sul pezzo, velocità scelta da sola in base alla durata del lavoro, niente ombra sul pezzo.
- Assistente AI: dice a che passo sei e cosa premere, spiega ogni lavorazione, apre «Rilievo da immagine», rifiuta giri, avanzamenti, passate e profondità fuori misura. Non manda niente alla macchina.
- Assistente AI: nella finestra della chiave c'è il pulsante che apre il sito dove si prende.
- Schede: taglio della scheda con una fila di fori al posto della fresa, con distanza tra i fori, distanza dal bordo e punta a scelta.
- Schede a due lati: scelta di come ritrovare la posizione girando la scheda. Spine nei fori, staffa ad angolo con la misura vera del grezzo, oppure secondo zero nell'angolo opposto.
- Schede: bordo calcolato da solo, a rettangolo o seguendo la forma, quando manca il file del bordo.
- Schede: asole e ritagli interni del file del bordo tagliati dalla parte giusta.
- Schede: asole fatte con una fila di fori che si sovrappongono.
- Schede: ponticelli a forellini, da spezzare a mano.
- Schede: terzo foro a chiave, così la scheda girata entra in un verso solo.
- Schede: marcatori d'angolo incisi fuori dalla scheda, col puntino al centro e il giro di controllo a mandrino fermo.
- Schede: segni di riferimento sul rame (tondi, croci o scacchi) con la loro apertura nella maschera.
- Schede: linea di mezzo per le piste sottili, al posto dell'isolamento sui due lati.
- Schede: i tratti in comune tra due giri di isolamento si fresano una volta sola.
- Schede: taglio in più dove due piazzole sono troppo vicine perché la fresa ci passi.
- Schede: file dei fori con le ripetizioni, letti per intero.
- Codici da incidere, sotto «Testo»: QR, Data Matrix, Aztec, PDF417, Code 128, Code 39, Code 93, EAN-13, EAN-8, UPC-A, UPC-E, ITF, Codabar e Telepen, per il laser, l'incisione o il rame di una scheda.
- Copie con dati che cambiano, sotto «Testo»: numeri di serie, date e righe di un elenco messi su ogni copia, in una scritta o in un codice. Servono anche per le targhette da un elenco.
- Ponticelli da una linea: una linea disegnata sopra i tagli mette un ponticello in ogni punto dove li incrocia.
- Griglia di prova del laser più completa: anche intervallo e numero di passate, con i valori incisi accanto.
- Cerchio da tre punti: tocchi tre punti sul bordo e il programma trova il centro.
- Materiale MDF nella libreria, con la sua immagine.
- Laser: pausa all'inizio e alla fine del taglio, per forare il materiale.
- Fori: sosta sul fondo del foro.
- Fori: solo puntatura, per segnare il centro senza forare.
- Fori: puntatura prima della punta.
- Fori: profondità corretta per la punta a cono.
- Fori: diametri portati alle punte che hai, e più file di fori nello stesso lavoro con le punte uguali unite.
- Schede: spessore del biadesivo, così la profondità torna giusta.
- Schede: isolamento solo fuori o solo dentro.
- Schede: distanza dal rame dove la pulizia si ferma.
- Schede: larghezza vera del taglio della punta a V, calcolata da punta, angolo e profondità.
- Schede: ripasso del punto di chiusura, così non resta un baffo.
- Schede: passate in più solo sulle piazzole.
- Schede: tutti i file riconosciuti dal nome, anche maschera, serigrafia e i nomi di Eagle.
- Aria compressa accesa o spenta per ogni lavorazione.
- Asola a misura: da una linea o da due punti, con la larghezza voluta.
- Tutte le funzioni nuove partono spente: spente, il lavoro resta quello di prima.

## Versione 0.1.38 · 24/12/2026

- Macro della macchina: nella pagina Macchina, dentro «Vai a…», la nuova voce «Macro» coi movimenti pronti. Ogni macro prima alza la fresa e poi si sposta, chiede conferma e parte solo a macchina collegata e ferma.
- Vai al cambio utensile: porta il mandrino al punto del cambio senza rifare gli zeri.
- Pulizia: un pulsante solo. Al primo tocco il mandrino va al centro; a ogni tocco dopo il piano va tutto da una parte e poi tutto dall'altra, per pulire davanti e dietro.
- Carico pezzo: mandrino di lato e piano verso di te, per montare il pezzo comodi. Se il piano va dal lato sbagliato c'è «Carico pezzo: cambia lato».
- Vai sopra lo zero del pezzo: la fresa sale e si ferma sopra lo zero, senza scendere.
- Giro del contorno: il mandrino fa il giro dell'ingombro del lavoro aperto, per vedere se sta nel pezzo.
- Parcheggio: manda il mandrino alla posizione di riposo.
- Pulsante tuo: scrivi tu i comandi e il nome; prima di mandarli il programma te li fa rileggere.
- Macro del CAM: nuovo pulsante «Macro» nella barra in alto, coi lavori pronti. Scegli un lavoro: il programma aggiunge le lavorazioni, sceglie da solo le forme giuste e calcola. Poi ogni lavorazione si apre e si regola come le altre.
- Spiana il pezzo: toglie un velo da tutta la faccia di sopra.
- Taglia fuori il pezzo: taglia lungo il bordo più grande (o le forme scelte) per tutto lo spessore, lasciando i ponticelli che tengono fermo il pezzo.
- Fora tutti i cerchi: trova i cerchi del disegno (o quelli scelti) e li fora; con un modello 3D fora i suoi fori.
- Smussa tutti i bordi: passa la fresa a punta su tutti i bordi chiusi.
- Sgrossa e finisci: su un modello 3D aggiunge la sgrossatura e la finitura.
- Salva come macro: ricorda le lavorazioni della lista, con le loro regolazioni, per rifarle su un altro disegno.
- Guida a pulsanti accesi: in alto nella colonna di destra una striscia dice a che passo sei (da 1 a 6) e che cosa fare; il pulsante da premere è acceso in verde, anche nella barra laterale e dentro gli strumenti. All'inizio chiede da che cosa parti: un file, una forma o un testo. Si spegne con una spunta.
- Assistente AI nel CAM: nelle impostazioni c'è «Configurazione AI», dove metti la tua chiave. Nel CAM una casella dove scrivi o detti col microfono quello che vuoi fare; l'assistente prepara le lavorazioni e tu le controlli. Non manda mai niente alla macchina.

## Versione 0.1.37 · 24/12/2026

- Libero 4 assi: nuovo modo di lavoro con sedici lavorazioni (tasca, contorno, foratura, filetto, smusso, incisione a V, laser vettore e immagine, rilievo 3D, tasca, contorno, foratura, smusso e filetto 3D, rilievo rotativo) sullo stesso pezzo montato sul quarto asse.
- Quattro facce del pezzo: Sopra (0°), Sotto (180°), Davanti (270°) e Dietro (90°). Ogni lavorazione ha la sua faccia; il mandrino la porta in alto da solo e la fresa sale prima di ogni giro.
- Disegni e percorsi si vedono e si scelgono solo sulla loro faccia, con un disegno che mostra quale faccia è in alto.
- Rilievo 3D e lavorazioni 3D sulle facce: il calcolo vede il modello girato sulla faccia scelta.
- Laser sulle facce: il laser va a fuoco sulla superficie della faccia e poi il pezzo gira.
- Faccia ad angolo libero: quinto pulsante «Angolo», con il campo dei gradi, per lavorare a qualsiasi angolo da 0 a 360°.
- Ripeti a giro: la stessa lavorazione rifatta attorno al pezzo, da 2 copie in su; passo in gradi a scelta, oppure giro intero diviso per il numero di copie.
- Avvolgi sul tondo: il disegno piano si avvolge attorno al pezzo, che gira mentre la fresa lavora; diametro di avvolgimento a scelta o quello del grezzo.
- Scanalature attorno al pezzo: un pulsante crea la linea lungo l'asse e la lavorazione ripetuta a giro, poi apre le regolazioni.
- Nel Libero 4 assi il Rilievo rotativo offre anche «Prepara il grezzo a diametro» e sgrossatura più finitura con due frese diverse.
- Rilievo rotativo: il modello ora gira nello stesso verso del mandrino. Un pezzo non simmetrico (una statuina, una scritta in rilievo) prima usciva specchiato; ora esce diritto.
- Libero 3 assi: nell'elenco c'è anche «Rilievo 4 assi», che con una conferma porta il progetto a Libero 4 assi e apre grezzo e origine.
- Rilievo 3D nel modo libero: stesse voci e stesso calcolo del Rilievo 3D guidato.
- Lista dei percorsi, modelli di lavorazione: le regolazioni di un percorso si salvano con un nome e si riusano in altri progetti.
- Lista dei percorsi, gruppi: più percorsi sotto lo stesso nome, da accendere e spegnere insieme.
- Lista dei percorsi, un file NC per ogni fresa: l'esportazione divide il lavoro in un file per fresa.
- Lista dei percorsi, riordino per fresa: mette vicini i percorsi con la stessa fresa per fare meno cambi, mostrando il nuovo ordine prima di applicarlo.
- Lista dei percorsi, scheda del lavoro: foglio con grezzo, origine, percorsi nell'ordine di lavoro, frese e cambi fresa.
- Lista dei percorsi, unione: i percorsi uguali diventano uno solo con tutti i loro oggetti.
- Lista dei percorsi, schiera: gli oggetti del percorso ripetuti a righe e colonne, fino a 400 pezzi.
- Lista dei percorsi, protezione: un percorso protetto non si può modificare né eliminare per sbaglio.
- Tutte le voci nuove hanno il loro disegno nella finestra e sono tradotte in italiano, inglese, tedesco, spagnolo e francese.

## Versione 0.1.36 · 23/12/2026

- Due stili nuovi nelle Impostazioni del programma (pulsante con l'ingranaggio, in alto): ora gli stili sono sei.
- Stile Artico: grigio-blu freddo e riposante, con testi chiari e selezioni azzurre.
- Stile Mocha: blu-viola scuro e morbido, con testi color lavanda chiaro e selezioni viola.
- I due stili nuovi valgono per tutto il programma, compresa la pagina CAM, e restano scelti anche dopo la chiusura.
- I nomi dei due stili sono tradotti in italiano, inglese, tedesco, spagnolo e francese.
- I quattro stili di prima (Petrolio, Chiaro, Scuro, Schiarito) restano identici.

## Versione 0.1.35 · 23/12/2026

- Nuova pubblicazione insieme ad ADL CAM 0.4.38: le funzioni sono quelle della 0.1.34, elencate qui sotto.
- Smusso 3D rifatto da capo: si scelgono le facce piane del modello e la fresa smussa il bordo esterno o i bordi dei fori, con le stesse voci di Makera Studio; i piani si lavorano dal più alto al più basso.
- Smusso 3D, cosa in più: le strategie dello Smusso 2D anche sul bordo della faccia (larghezza, attacco ad arco, sovrapposizione, rallentamento negli spigoli, punto d'ingresso, passate di fianco, sovrametallo, ordine, fresa a sfera, punte e strettoie).
- Smusso 3D, cosa in più: trova da solo gli spigoli, su tutte le facce piane rivolte in alto, bordi esterni e bordi di tasche e fori.
- Smusso 3D, cosa in più: angolo minimo dello spigolo, per lasciare stare gli spigoli troppo aperti.
- Smusso 3D, cosa in più: fori tondi esclusi per diametro.
- Smusso 3D, cosa in più: facce da escludere, scelte sul modello.
- Smusso 3D, cosa in più: spigoli ripidi saltati sopra una pendenza scelta.
- Smusso 3D, cosa in più: riconosce gli spigoli già arrotondati.
- Smusso 3D, cosa in più: smusso già disegnato nel modello, con il fianco della fresa che combacia con la faccia.
- Smusso 3D, cosa in più: distanza di sicurezza dalle pareti vicine; il tratto troppo vicino non si lavora e il programma lo dice.
- Smusso 3D, cosa in più: raccordo tondo con fresa a sfera, a passate affiancate.
- Smusso 3D, cosa in più: spigoli non orizzontali, la fresa segue lo spigolo in altezza.
- Laser immagine rifatto da capo: scala di grigi, bianco e nero e retinatura, angolo di scansione, uno o due versi, passate, luminosità, contrasto e gamma, come in Makera Studio.
- Laser immagine, cosa in più: puntini per le foto con i metodi Stucki e Jarvis.
- Laser immagine, cosa in più: retino da giornale, con punti tondi più grossi dove l'immagine è scura.
- Laser immagine, cosa in più: mezzitoni con celle per pollice e angolo delle file a scelta.
- Laser immagine, cosa in più: schizzo, incide solo i bordi netti tra chiaro e scuro.
- Laser immagine, cosa in più: negativo, scambia chiaro e scuro.
- Laser immagine, cosa in più: correzione della larghezza del punto, per non allargare i tratti scuri.
- Laser immagine, cosa in più: angolo in più a ogni passata; con 90 gradi le passate si incrociano.
- Laser immagine, cosa in più: immagine già pronta, una riga per ogni riga di punti, senza ricalcolo.
- Laser immagine, cosa in più: potenza minima nella scala di grigi; il bianco resta spento.
- Laser immagine, cosa in più: parete inclinata in bianco e nero, con la potenza che sale vicino al disegno.
- Laser immagine, cosa in più: formula del grigio a scelta (media, pesata, ottica, pesi propri).
- Laser immagine, cosa in più: ridimensionamento morbido dell'immagine.
- Laser immagine, cosa in più: regolazioni salvate con un nome, da richiamare.
- Laser immagine, cosa in più: prova dell'intervallo, quadratini con righe sempre più fitte per trovare la distanza giusta.
- PCB rifatto da capo: nella finestra «Genera sequenza PCB» la nuova «Strategia della faccia» crea in un colpo i percorsi nell'ordine di Makera Studio: rame, serigrafia, maschera, fori e bordo. Ogni processo si accende e si spegne e ha il suo disegno.
- PCB, rame: tolto tutto con una fresa e, se si vuole, rifinito con una seconda più stretta; il programma propone le frese adatte alle schede.
- PCB, serigrafia: incisa col laser sulle linee del file, con potenza, velocità, passate e riempimento.
- PCB, maschera: tolta dalle piazzole con l'utensile apposito.
- PCB, fori: un gruppo per ogni diametro; se la fresa è più piccola del foro lo allarga girando, se è uguale fora.
- PCB, bordo: taglio a tutto spessore con ponticelli che tengono la scheda.
- PCB: si leggono anche i file della maschera (.gts, .gbs) e della serigrafia (.gto, .gbo), sopra e sotto.
- PCB, cosa in più: isolamento a passate, la fresa gira solo intorno alle piste, da 1 a 10 volte, con la sovrapposizione scelta.
- PCB, cosa in più: isolamento con una linea sola (Voronoi), a metà strada tra un rame e l'altro; è il modo più veloce.
- PCB, cosa in più: rame tolto solo in una zona, dentro i disegni chiusi selezionati.
- PCB, cosa in più: una sola fresa per tutti i fori, senza cambi utensile.
- PCB, cosa in più: ponticelli del bordo scelti (quanti, larghezza, altezza e posizione lungo il bordo).
- PCB, cosa in più: margine del taglio dal bordo, per lasciare la scheda un po' più grande.
- PCB, cosa in più: pannello di più copie della stessa scheda, in colonne e righe, in un solo lavoro.
- PCB, cosa in più: terza fresa per il rame, lavora solo dove la seconda non è entrata.
- PCB, cosa in più: toglie scritte e piste che non toccano nessuna piazzola.
- PCB, cosa in più: fori ricavati dalle piazzole quando manca il file dei fori.
- Tutte le cose in più partono spente: spente, il file NC è quello di prima. Ognuna ha il suo interruttore, il suo disegno e la spiegazione.
- Messaggi di errore chiari e tradotti per ogni valore sbagliato o richiesta impossibile delle nuove lavorazioni.
- Testi nuovi nelle cinque lingue: italiano, inglese, tedesco, francese e spagnolo.

## Versione 0.1.34 · 23/12/2026

- Smusso 3D rifatto da capo: si scelgono le facce piane del modello e la fresa smussa il bordo esterno o i bordi dei fori, con le stesse voci di Makera Studio; i piani si lavorano dal più alto al più basso.
- Smusso 3D, cosa in più: le strategie dello Smusso 2D anche sul bordo della faccia (larghezza, attacco ad arco, sovrapposizione, rallentamento negli spigoli, punto d'ingresso, passate di fianco, sovrametallo, ordine, fresa a sfera, punte e strettoie).
- Smusso 3D, cosa in più: trova da solo gli spigoli, su tutte le facce piane rivolte in alto, bordi esterni e bordi di tasche e fori.
- Smusso 3D, cosa in più: angolo minimo dello spigolo, per lasciare stare gli spigoli troppo aperti.
- Smusso 3D, cosa in più: fori tondi esclusi per diametro.
- Smusso 3D, cosa in più: facce da escludere, scelte sul modello.
- Smusso 3D, cosa in più: spigoli ripidi saltati sopra una pendenza scelta.
- Smusso 3D, cosa in più: riconosce gli spigoli già arrotondati.
- Smusso 3D, cosa in più: smusso già disegnato nel modello, con il fianco della fresa che combacia con la faccia.
- Smusso 3D, cosa in più: distanza di sicurezza dalle pareti vicine; il tratto troppo vicino non si lavora e il programma lo dice.
- Smusso 3D, cosa in più: raccordo tondo con fresa a sfera, a passate affiancate.
- Smusso 3D, cosa in più: spigoli non orizzontali, la fresa segue lo spigolo in altezza.
- Laser immagine rifatto da capo: scala di grigi, bianco e nero e retinatura, angolo di scansione, uno o due versi, passate, luminosità, contrasto e gamma, come in Makera Studio.
- Laser immagine, cosa in più: puntini per le foto con i metodi Stucki e Jarvis.
- Laser immagine, cosa in più: retino da giornale, con punti tondi più grossi dove l'immagine è scura.
- Laser immagine, cosa in più: mezzitoni con celle per pollice e angolo delle file a scelta.
- Laser immagine, cosa in più: schizzo, incide solo i bordi netti tra chiaro e scuro.
- Laser immagine, cosa in più: negativo, scambia chiaro e scuro.
- Laser immagine, cosa in più: correzione della larghezza del punto, per non allargare i tratti scuri.
- Laser immagine, cosa in più: angolo in più a ogni passata; con 90 gradi le passate si incrociano.
- Laser immagine, cosa in più: immagine già pronta, una riga per ogni riga di punti, senza ricalcolo.
- Laser immagine, cosa in più: potenza minima nella scala di grigi; il bianco resta spento.
- Laser immagine, cosa in più: parete inclinata in bianco e nero, con la potenza che sale vicino al disegno.
- Laser immagine, cosa in più: formula del grigio a scelta (media, pesata, ottica, pesi propri).
- Laser immagine, cosa in più: ridimensionamento morbido dell'immagine.
- Laser immagine, cosa in più: regolazioni salvate con un nome, da richiamare.
- Laser immagine, cosa in più: prova dell'intervallo, quadratini con righe sempre più fitte per trovare la distanza giusta.
- PCB rifatto da capo: nella finestra «Genera sequenza PCB» la nuova «Strategia della faccia» crea in un colpo i percorsi nell'ordine di Makera Studio: rame, serigrafia, maschera, fori e bordo. Ogni processo si accende e si spegne e ha il suo disegno.
- PCB, rame: tolto tutto con una fresa e, se si vuole, rifinito con una seconda più stretta; il programma propone le frese adatte alle schede.
- PCB, serigrafia: incisa col laser sulle linee del file, con potenza, velocità, passate e riempimento.
- PCB, maschera: tolta dalle piazzole con l'utensile apposito.
- PCB, fori: un gruppo per ogni diametro; se la fresa è più piccola del foro lo allarga girando, se è uguale fora.
- PCB, bordo: taglio a tutto spessore con ponticelli che tengono la scheda.
- PCB: si leggono anche i file della maschera (.gts, .gbs) e della serigrafia (.gto, .gbo), sopra e sotto.
- PCB, cosa in più: isolamento a passate, la fresa gira solo intorno alle piste, da 1 a 10 volte, con la sovrapposizione scelta.
- PCB, cosa in più: isolamento con una linea sola (Voronoi), a metà strada tra un rame e l'altro; è il modo più veloce.
- PCB, cosa in più: rame tolto solo in una zona, dentro i disegni chiusi selezionati.
- PCB, cosa in più: una sola fresa per tutti i fori, senza cambi utensile.
- PCB, cosa in più: ponticelli del bordo scelti (quanti, larghezza, altezza e posizione lungo il bordo).
- PCB, cosa in più: margine del taglio dal bordo, per lasciare la scheda un po' più grande.
- PCB, cosa in più: pannello di più copie della stessa scheda, in colonne e righe, in un solo lavoro.
- PCB, cosa in più: terza fresa per il rame, lavora solo dove la seconda non è entrata.
- PCB, cosa in più: toglie scritte e piste che non toccano nessuna piazzola.
- PCB, cosa in più: fori ricavati dalle piazzole quando manca il file dei fori.
- Tutte le cose in più partono spente: spente, il file NC è quello di prima. Ognuna ha il suo interruttore, il suo disegno e la spiegazione.
- Messaggi di errore chiari e tradotti per ogni valore sbagliato o richiesta impossibile delle nuove lavorazioni.
- Testi nuovi nelle cinque lingue: italiano, inglese, tedesco, francese e spagnolo.

## Versione 0.1.33 · 22/12/2026

- Libreria frese: ogni fresa del catalogo porta il nome commerciale scritto sulla confezione, con il gambo (1/8″, 4 mm, 6 mm), così si riconosce a colpo d'occhio.
- Libreria frese, numero personale: a ogni fresa si può dare un proprio numero o sigla per ritrovarla nel proprio parco utensili. È solo un riferimento personale: non cambia il numero T scritto nel file NC.
- Libreria frese, colonna «Numero personale» nell'elenco e campo nella scheda della fresa e nella finestra di creazione o modifica.
- Libreria frese, modello 3D: dalla scheda della fresa si apre il modello 3D vero dell'utensile del catalogo, da ruotare e guardare. Mentre arriva compare «Caricamento del modello 3D…»; se manca, il programma lo dice.
- Regolazioni delle lavorazioni in tre schede: «Regolazioni» con le voci di base, «Cose in più» con le aggiunte facoltative, «Confini e protezioni» con limiti e zone da non toccare. I comandi sono gli stessi di prima, solo ordinati.
- Scheda «Cose in più»: se la lavorazione non ha aggiunte, la scheda lo scrive invece di restare vuota.
- Scelta dei contorni dal disegno: il pulsante «Scegli contorni» apre una finestra con il disegno e l'elenco dei contorni chiusi. Passando su una voce il contorno si evidenzia; si spuntano quelli da usare e si conferma. Annullando resta tutto com'era.
- Anteprima durante la lavorazione, movimento fluido: la fresa nell'anteprima segue la posizione vera della macchina anche dentro una riga lunga. Prima restava ferma fino alla riga successiva e poi saltava, soprattutto nei tratti dritti lunghi.
- Anteprima durante la lavorazione: il disegno si aggiorna in modo continuo invece che a scatti, circa tre volte al secondo com'era prima.
- Il materiale tolto e la barra di avanzamento seguono lo stesso punto della fresa, senza anticipare né restare indietro.
- Se la posizione letta dalla macchina è lontana dal percorso, l'anteprima torna a seguire le righe del file come prima, senza mostrare posizioni inventate.
- Con il quarto asse l'inseguimento tiene conto anche della rotazione.
- Testi nuovi nelle cinque lingue: italiano, inglese, tedesco, francese e spagnolo.

## Versione 0.1.32 · 22/12/2026

- Lavoro guidato, nuovo riquadro «Utensile per iniziare» nel passo Avvio: mostra l'utensile montato adesso sulla macchina e la prima fresa richiesta dal file, con numero e nome, così si vede subito se coincidono.
- Cambio utensile senza uscire dal lavoro guidato: se la fresa montata non è quella con cui comincia il lavoro compare il pulsante «Cambia ora: T…». Premendolo si apre la finestra «Cambio utensile», che dice cosa togliere e cosa montare; dopo la conferma la macchina misura la fresa da sola e si resta nel lavoro guidato. Non serve più passare dalla pagina Macchina e tornare indietro.
- Il riquadro si aggiorna da solo quando la macchina segnala un utensile diverso. Quando la fresa giusta è montata lo scrive chiaramente: «La fresa giusta è già montata: puoi andare avanti».
- Con la macchina scollegata il pulsante «Cambia ora» è disattivato e il riquadro spiega che bisogna collegarla per cambiare l'utensile da lì.
- Se il file non chiede nessuna fresa il riquadro lo dice. Una nota ricorda che gli altri cambi utensile del file (altre frese, il laser) li chiede la macchina durante il lavoro, quando arrivano.
- Domanda di avvio più chiara: chiede soltanto se il pezzo è fissato. Se è montato un utensile diverso dalla prima fresa del file, per esempio la sonda dopo lo zero, la domanda dice quale utensile è montato e quale fresa verrà chiesta all'avvio dalla finestra «Cambio utensile».
- File con frese e laser insieme: un file che monta almeno una fresa e contiene anche tratti laser è trattato come fresatura, con tutti i passi (Grezzo, Origine, Sonda automatica, Opzioni, Avvio). Prima veniva scambiato per un lavoro solo laser. I file solo laser seguono come prima il lavoro guidato del laser.
- Anteprima e simulazione: il raggio laser si vede solo nei tratti in cui il file accende il laser (tra M321 e M322); nei tratti di fresatura si vede la fresa. Prima, in un file con frese e laser, il laser compariva per tutto il lavoro.
- STOP ferma anche la simulazione: premendo STOP la simulazione in corso va in pausa, oltre a fermare la macchina.
- Finestra «Trova lo zero Z»: la parte dell'avvicinamento facoltativo è impaginata in colonne ordinate, con i campi allineati, i quattro pulsanti della stessa larghezza e la destinazione ben leggibile.
- Testi nuovi nelle cinque lingue: italiano, inglese, tedesco, francese e spagnolo.

## Versione 0.1.31 · 21/12/2026

- Laser vettore con quattordici opzioni facoltative e campioni di regolazione; nuove opzioni per Rilievo rotativo, Foratura 3D e Filetto 3D.
- Corretto il taglio fuori dalla tasca in alcune combinazioni della Tasca 2D; migliorate scelta frese, finiture e finestre CAM.
- Pagina Macchina più compatta, Console richiudibile e manopola della velocità dal 10 al 200% con valore dichiarato dalla macchina.
- Nuovo fissaggio CoinVise per pezzi tondi con appoggio sotto o sopra.
- Anteprime 3D più efficienti, guide in cinque lingue e avanzamento del download degli aggiornamenti.

## Versione 0.1.30 · 20/12/2026

- CAM integrato: dieci lavorazioni rifatte da capo. Contorno, Tasca, Foratura, Filetto e Smusso 2D, Incisione con fresa a V, Sgrossatura, Finitura e Contorno 3D, Rilievo 3D.
- Molte strategie nuove per ogni lavorazione, spente in partenza, con interruttore, spiegazione e pulsanti per accendere le consigliate o spegnerle tutte; i disegni mostrano dove passa la fresa.
- Rilievo 3D: 29 strategie, tra cui spirale, cerchi, raggi, quota costante, zone ripide e piane separate, scritte sul rilievo, segni di scalpello e altezza delle righine.
- Finitura 3D: 21 strategie; Contorno 3D: 19; Sgrossatura 3D: 10; Incisione a V: 21.
- All'inizio del percorso la fresa sale sempre prima di spostarsi.
- Percorsi a 4 assi calcolati molto più in fretta.
- Sgrossatura 3D su facce scelte: il fondo può essere scavato più in profondità della faccia.
- Guida e testi aggiornati nelle cinque lingue.
- Allestendo il pezzo del CAM non si vedono più scavi e linee del file NC aperto.
- Numeri del passo centrati nel selettore.

## Versione 0.1.29 · 17/12/2026

- CAM integrato: nuove immagini per 31 frese del catalogo e lunghezze corrette delle frese a spirale.
- Simulazione: bordi, luce e fluidità allineati ad ADL CAM.
- Allestimento dal CAM: le scelte del file NC restano protette.
- Anteprime dei materiali e dei grezzi corrette; indicatori e utensili più compatti.
- Archi G18 e G19 letti nel piano giusto.

## Versione 0.1.28 · 15/12/2026

- Corretta l'anteprima durante la lavorazione, allineando punta, percorso e asportazione al grezzo e collegando la barra alla riga NC in esecuzione. Corretta l'identificazione delle frese piane importate da Makera per eliminare i cambi utensile superflui del CoinVise nei nuovi percorsi calcolati. Il cambio utensile mostra il modello 3D dalle quote disponibili. Aggiunte barre dinamiche per pilotaggio motore, calo dei giri e temperatura mandrino.

## Versione 0.1.27 · 15/12/2026

- Ripristinato il grezzo del progetto CAM entrando in Allestimento anche con un altro NC aperto; tornando al Controllo macchina vengono mantenuti grezzo e materiale del file NC.
- Simulazione più fluida, pareti lavorate più regolari e fresa 3D completa con punta colorata, gambo, attacco nero e rotazione visibile.
- Corretta la lettura del quarto asse e dei riferimenti rotativi: la simulazione parte dalla prima posizione XYZ completa dichiarata e segnala durata nominale e anteprime parziali.
- Resi visibili nell'avviso e nella console i motivi di mancata associazione tra progetto Makera e file NC.
- Velocizzati i calcoli geometrici delle lavorazioni 3D e dei percorsi elicoidali; corretta la validazione delle tasche con utensili sagomati.
- Rafforzata la pulizia PCB con gestione delle adiacenze e degli errori numerici degli scostamenti, senza restituire programmi NC incompleti.

## Versione 0.1.26 · 13/12/2026

- Corretta l’importazione dei progetti Makera: i simboli dei ponticelli non generano più tagli aggiuntivi. Migliorata la simulazione con avanzamento coerente con la velocità scelta, geometria 3D della fresa, maggiore risoluzione dei bordi e selettore della velocità più leggibile. Chiarito il percorso operativo dal CAM alla lavorazione con sei passaggi numerati, dall’allestimento all’invio senza avvio e alla preparazione finale.

## Versione 0.1.25 · 13/12/2026

- Ottimizza nel CAM il controllo continuo dei sovrametalli 3D escludendo geometricamente le facce irraggiungibili dalla fresa, conservando precisione e margini originali.

## Versione 0.1.24 · 13/12/2026

- Correzioni CAM per i progetti Makera Studio: quote e facce STEP, fondi automatici, sola finitura, supporti manuali, riferimenti dei modelli, smussi 3D e rilievi del quarto asse.

## Versione 0.1.23 · 13/12/2026

- Correzioni e preparazione della distribuzione.

## Versione 0.1.22 · 13/12/2026

- Libreria utensili riorganizzata con raccolte dedicate, elenco compatto, anteprima 3D integrata e scheda tecnica. Azioni contestuali, layout adattivo e cinque lingue, con dati e parametri per materiale conservati.

## Versione 0.1.21 · 13/12/2026

- Libreria Le mie frese distinta dal catalogo generale, trasferimento JSON e nomi tecnici leggibili con conservazione dei parametri di taglio personali.
- Modelli 3D delle famiglie utensile con rotazione e ingrandimento, descrizioni in cinque lingue e collegamento coerente tra CAM, progetto, NC, simulazione e slot del controller.
- Associazioni manuali degli utensili con quote mancanti esplicite e sporgenza montata distinta dalla geometria nominale.
- Collegamento rapido all'ultima macchina, ricerca automatica di ripiego e annullamento dei tentativi.
- Aggiornate le illustrazioni delle strategie concorde e discorde e le anteprime degli utensili.

## Versione 0.1.20 · 13/12/2026

- CAM: dati macchina mancanti distinti dalle capacita nulle, mantenendo i parametri manuali.
- Diagnostica: attesa dei campioni finali di homing e indicazioni distinte per comandi richiesti, stato del controller e accessori installati.
- Gestione distinta degli errori di lettura NC e confronto completo delle versioni firmware.
- Avvicinamento delle sonde con riferimento e posizione del grezzo coerenti con l'angolo scelto, e controlli aggiornati dopo la conferma.
- Migliorati tema Schiarito, console, aiuti di Allestimento, selettori di movimento e indicazione di pausa.
- Pannelli Sonda 3D piu compatti e adattabili, mantenendo le animazioni esistenti.
- Disegni quotati e geometrie degli utensili coerenti con i dati disponibili, preservando la simulazione CAM.
- Note di versione separate dall'esito della ricerca aggiornamenti.

## Versione 0.1.19 · 12/12/2026

- Correzioni integrate CAM e controllo macchina.
- Profilo Z1 Pro e limiti dichiarati; corretto il blocco del calcolo per grezzo rettangolare.
- Dimensioni dell’immagine nella creazione del rilievo, finestra Tecnologia ampliata e selettore Sagoma leggibile.
- Avvicinamento facoltativo delle sonde con riferimento e dimensioni del pezzo, quota libera esplicita e aggiustamento manuale finale; riepilogo Ultima tastatura con dati effettivi del firmware.
- Preparazione delle sonde piu chiara, distanze di uscita verificate e punto iniziale interno al pezzo.
- Diagnostica degli ingressi e conferme per gli accessori; correzioni a morsa, allestimento, file senza percorso e indicazioni firmware.
- Allestimento dal CAM riferito al progetto corrente anche con un precedente NC aperto.
- Stili Petrolio, Chiaro, Scuro e Schiarito condivisi fra CAM e Controller; layout sonde compatto, immagini ingrandite e maggiore leggibilita di console, menu, avanzamento e avvisi.
- Utensili 3D dai dati disponibili e ricerca aggiornamenti con stato ed esito distinti dalle note di versione.
- Allineati i componenti condivisi delle lavorazioni sagomate e degli ingressi a rampa.

## Versione 0.1.18 · 10/12/2026

- Aggiornato il sottotitolo di MillDeck nelle cinque lingue.
- Aumentata leggermente la dimensione del sottotitolo per migliorarne la leggibilita.

## Versione 0.1.17 · 10/12/2026

- Allarga il pannello Crea e mantiene leggibile Parallelepipedo. Segnala gli ingombri disponibili per il quarto asse e rimuove i montaggi incompatibili al caricamento dei lavori CAM. Conserva i disegni originali delle frese nella simulazione e corregge la partenza dei percorsi con risalita prima dello spostamento XY. Allinea anteprima NC, preparazione e interruttori di Allestimento.

## Versione 0.1.16 · 10/12/2026

- Ripristina il riquadro Lavorazione e il contrasto delle tendine. Corregge il passaggio dal CAM alla lavorazione, conservando navigazione, anteprima e impostazioni NC. Chiudi NC rimuove il grezzo residuo e i montaggi restano coerenti con gli interruttori. Rende accessibili i comandi CAM e mostra la fresa 3D con le eliche del modello incluso.

## Versione 0.1.15 · 10/12/2026

- Integra le correzioni di morsa, Anchor1, letto sottovuoto, utensile montato, diagnostica e firmware. Migliora Lavorazione, Sonda 3D e Allestimento, aggiunge Chiudi NC protetto e corregge l'aggiornamento a CAM vuoto. Chiarisce finestre, aiuti e flussi CAM e ripristina le immagini originali delle frese.

## Versione 0.1.14 · 10/12/2026

- Corregge il blocco di anteprima, Allestimento e preparazione del lavoro; distingue progetti Makera e programmi NC nell’apertura da SD. Amplia i Piani orizzontali Barile/Profilo, con regioni e proposte da residuo.

## Versione 0.1.13 · 10/12/2026

- Estende i limiti riferiti al contatto con sovrametallo laterale sferico alle finiture tra due guide e a cresta costante, conservando facce selezionate e fori nelle configurazioni supportate.
- Estende la sbavatura alle rampe piane con bordi rettilinei obliqui o orizzontali, conservando i riferimenti precedenti, la geometria fisica della fresa a V e la protezione degli angoli.
- Combina Quota costante e Righe nelle zone Ripido/Piano con utensili sagomati reali, conservando più profondità e ripresa dal residuo.
- Le cavità 2.5D dal rilievo supportano scale positive sugli assi ortogonali, con margini, quota del piano e fondo espressi in millimetri del progetto; mostra l’ingombro rispetto al grezzo senza modificarlo automaticamente. Le cavità salvate si riaprono conservando i campioni e i parametri della ricetta, con anteprima e nuova copia alla conferma.
- Aggiunge il confronto dei parametri di taglio da snapshot per Quota costante e Ripido/Piano sagomati a più profondità, distinguendo il passo Z o Z/XY dall’impegno laterale e conservando l’applicazione esplicita.
- L’importazione Makera conserva i dati originali e le associazioni delle lavorazioni multiutensile; le mantiene disattivate con un avviso nominativo finché le fasi dei diversi utensili non sono ricostruite.

## Versione 0.1.12 · 10/12/2026

- Tasca 3D con sagome Barile e Profilo reali: strategie a giri, parallela e adattiva, riprese dal residuo, finitura, livelli intermedi e ingressi lineari, elicoidali o automatici nelle opzioni supportate.
- Finiture XYZ con sagome reali ampliate, inclusa Quota costante con passate a più profondità e ripresa dal residuo; proposte tecnologiche collegate al materiale e allo stock.
- Sovrametallo laterale con limiti riferiti al contatto sferico nelle finiture a righe, Quota costante, Ripido/Piano, Pencil, radiale, circolare, spirale e incrociata a profondità singola, conservando facce selezionate e fori nel programma NC.
- Nuovi strumenti per prismi, sbavatura dei bordi e raccordi lavorati; cavità 2.5D dal rilievo con fonte e ricetta conservate.
- Editor dei percorsi ampliato per laser XYZ, lavorazioni a più utensili, sequenze miste e tratti rotativi XYZ+A, con gestione delle porzioni, degli avanzamenti e della cronologia del progetto.
- Analisi geometrica dell'accesso XYZ per pose, punti campionati e celle dimostrate della superficie, con sagoma e portautensile dichiarati, ostacoli espliciti e casi indeterminati distinti.
- Mappe di altezza e pendenza, sezioni XY/XZ/YZ e misure aggiuntive sui modelli trasformati.
- Importazione Makera migliorata e conservazione dei gruppi e delle lavorazioni riconosciute; le lavorazioni prive dei dati necessari restano disattivate.
- Finestra Tasca 2D più compatta, miniature delle strategie e guide contestuali aggiornate nelle cinque lingue.
- Migliora il passaggio dal CAM all'allestimento e all'invio sul controller Z1/Z1 Pro, conservando grezzo, montaggio e riferimenti del lavoro.
- Integra acquisizione delle misure, correzione esplicita dell'origine XY e trasferimento con conferma delle griglie misurate a incisione e PCB.

## Versione 0.1.11 · 08/12/2026

- Integrato nel CAM il pannello Cicli automatici con selezione delle geometrie, gruppi, esclusioni, ricette trascinabili e anteprima NC separata, nelle cinque lingue.
- Completate le proposte dei parametri per punte e frese per filettare, con quote reali dei fori 3D selezionati.
- Aggiornata la lettura condivisa dei progetti Makera e importata la selezione delle facce per la foratura 3D.

## Versione 0.1.10 · 08/12/2026

- Compatta la barra strumenti CAM con menu temporanei a una colonna e conserva i controlli dello strumento attivo. Migliora apertura dei progetti Makera Studio e MKC storici, estende i limiti al contatto per Pencil e cresta costante e aggiorna la compatibilita dei dati utensili e delle ricette. Include la grafica prodotto aggiornata.
- Estende i limiti al contatto a Pencil e cresta costante, riconosce i contenitori MKC storici e conserva identita e regolazioni dei cicli automatici. Aggiorna il nucleo dei parametri utensile e le indicazioni nelle cinque lingue.
- Compatta la barra strumenti CAM a 86 pixel e sostituisce il pannello laterale permanente con un menu temporaneo a una colonna, mantenendo attivi i controlli dello strumento scelto e la collocazione originale dei comandi file.
- Riconosce i modelli STL diretti nei progetti Makera Studio, conserva un campione MKS salvato dalla versione 0.1.4.0 Beta e abilita il limite al contatto nelle finiture a quota costante e ripido/piano con controllo delle quote NC.

## Versione 0.1.9 · 08/12/2026

- Riorganizza tutti gli strumenti CAM in sei categorie con pannello affiancato richiudibile; mantiene Annulla, Ripeti ed Elimina direttamente accessibili. Chiarisce macchina fisica, profilo NC, limiti dei controller e formati nella finestra di impostazione del lavoro; distingue dimensioni personalizzate, grezzi preimpostati e campi del quarto asse. Aggiorna etichette e suggerimenti nelle cinque lingue.
- Mantiene Annulla, Ripeti ed Elimina sempre accessibili e distingue i campi del grezzo per barra quadra e tonda.
- Riorganizza la barra CAM in categorie con pannello affiancato e chiarisce macchina, profilo NC, dimensioni del grezzo e formati nella finestra di impostazione del lavoro.

## Versione 0.1.8 · 08/12/2026

- Integra controllo aggiornamenti automatico ogni 30 minuti, pulsante Aggiorna persistente con novità, download interno, installazione e riavvio; estende i limiti al contatto oltre il bordo dei modelli nelle finiture CAM supportate.

## Versione 0.1.7 · 08/12/2026

- Rende visibile il controllo aggiornamenti nei tre programmi, con nuova versione e accesso al download; completa le riprese 3D con limite al contatto nei CAM.

## Versione 0.1.6 · 08/12/2026

- Aggiorna i tre prodotti e integra preparazione immagini AI locale, dati utensili e passate 3D nei programmi CAM.
- Aggiunge il riferimento al contatto sferico nelle finiture XYZ
- Controlla i sovrametalli sul programma NC finale
- Corregge sovrametalli XY e Z sulle sagome e finiture 3D
- Aggiunge riconoscimento delle regioni e ordine delle lavorazioni 3D
- Aggiunge livelli intermedi ascendenti nella sgrossatura 3D
- Aggiunge finitura dedicata dei piani orizzontali
- Aggiunge rilevamento delle quote piane nella sgrossatura 3D
- Aggiunge finitura combinata 3D secondo la pendenza
- Aggiunge limiti liberi e superfici protette nelle lavorazioni 3D
- Aggiunge finiture 3D tra curve e superfici guida
- Aggiunge finitura elicoidale 3D continua con discesa regolabile
- Aggiunge finiture 3D radiali, concentriche, a spirale e incrociate
- Aggiunge sgrossatura adattiva 3D con ingressi elicoidali e riprese da residuo
- Aggiunge finitura a cresta costante sulle superfici 3D
- Aggiunge finitura Pencil XYZ per angoli e gole 3D
- Aggiunge forme 3D, incisione artistica e riprese dal residuo volumetrico
- Aggiunge disegno vettoriale, testi avanzati, composizione dei rilievi e intarsi V B T
- Amplia postprocessor, operazioni NC, immagini, incastri e rilievi da modelli
- Converte i percorsi calcolati correnti in disegni modificabili conservando origine, quote e provenienza
- Aggiunge importazione NC come vettori modificabili con anteprima, quote conservate ed esportazione SVG e DXF
- Normalizza le parole NC compatte e i commenti nelle macro con lettura rigorosa condivisa
- Aggiunge macro non geometriche prima e dopo le lavorazioni e conserva stati e tempi con mappa superficiale
- Aggiunge profili NC modificabili e compatibilita scene Makera; corregge nome e sottotitolo ADL CAM
- Aggiunge importazione vettoriale PDF/EPS e conserva livelli colori unita e blocchi DXF
- Completa preparazione laser e fasi miste, esportazione SVG/DXF e allineamento versioni pubbliche
- Aggiunge bassorilievi da immagini e TIFF a 16 bit con anteprima e modelli incorporati
- Collega mappe superficiali PCB per faccia e impedisce la doppia compensazione nel controller
- Completa incastri essenziali e sequenza PCB fronte-retro con pulizia selettiva
- Aggiunge testi modificabili e amplia importazione PCB; titolo MillDeck Evoluzione CAM
- Aggiunge operazioni tra forme con anteprima e conservazione degli originali
- Aggiunge ritaglio rotazione e correzioni delle immagini con anteprima
- Aggiunge vettorizzazione delle immagini con anteprima e importazione TIFF
- Incorpora le immagini nei progetti CAM e adatta gli indirizzi condivisi
- Aggiunge espressioni numeriche e modifica parametrica delle forme 2D
- Corregge apertura e salvataggio dei progetti Makera MKS e MKC

## Versione 0.1.5 · 07/12/2026

- Aggiunge installer Windows di MillDeck
- Integra progetti Makera e allinea CAM e controller
- Uniforma pulsanti e firma ADL nel piede pagina
- Integra CAM e controller con interfaccia comune e licenze
