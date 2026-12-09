# Ellan Adventure HTML 1.0

Contratto tra il sito e Assistente Campagna. I metadati sono additivi: non sostituiscono testo, immagini, classi CSS o anchor HTML. Lo standard descrive l'importazione prevista, non una funzionalità già implementata.

## Versione e struttura
`data-ellan-adventure="1.0"` sul main. Il lettore deve supportare anche pagine legacy senza versione. I tipi strutturali possono essere su section oppure h2/h3. Un section annotato e il suo titolo non devono generare due scene. Un h2 delimita una sezione fino al successivo h2; h3 delimita una sottosezione entro il suo genitore. Conservare l'intero contenuto originale, incluso quello non annotato.

## Tipi
- scene: scena o capitolo principale.
- subscene: sottoscena giocabile.
- master-reference: materiale di consultazione, non avanzamento obbligatorio.
- read-aloud: testo da leggere.
- master-note: nota riservata; un'etichetta isolata non determina automaticamente la visibilità dei paragrafi seguenti.
- dialogue: dialogo di esempio.
- encounter: incontro o pericolo, non necessariamente combattimento.
- check: prova; choice: scelta; consequence: conseguenza; reward: ricompensa.
- post-credit: scena dopo i titoli, destinata ai giocatori ma non ai loro personaggi.
- npc-gallery: galleria, non scena.
- npc: ritratto associabile a personaggio; creature: creatura; image: illustrazione, non crea PNG.

`data-ellan-id` identifica un elemento nell'avventura. Non rigenerare quando si cambia titolo o ordine. Gli anchor HTML preesistenti restano invariati. `data-ellan-status` può essere optional o draft; non rendere obbligatori tali elementi.

## PNG
`data-ellan-npc-ref` contiene un percorso relativo alla radice del repository verso una scheda ufficiale, non un URL esterno. Verificare che appartenga all'indice ufficiale e allo snapshot importato. Se presente su un ritratto NPC, associare il personaggio ufficiale; se assente, creare un PNG locale con ID, nome e immagine. Supportare figure e img direttamente nel testo. Usare figcaption o alt per il nome, senza inventare statistiche. Non creare compagni di gruppo automaticamente.
`data-ellan-portrait-role="alternate"` associa un'immagine alternativa al personaggio indicato, senza duplicarlo, anche se il tipo è image.
`data-ellan-npc-members="berto manola"` identifica membri distinti di una scheda condivisa, anche su figure di tipo image; usare chiavi composte da riferimento ufficiale e membro. Non creare anche un terzo PNG collettivo.
Le schede pubbliche e Master eventualmente riferite allo stesso personaggio devono essere ricondotte all'identità canonica già gestita dall'app. Non dedurre identità da somiglianze di nomi.

## Compatibilità e sicurezza
Mantenere il parser legacy per contenuti non annotati. Non interpretare HTML come codice eseguibile; sanitizzare e usare immagini dello snapshot locale. I riferimenti a schede Master non devono essere esposti ai giocatori. Gli ID delle scene già importate con anchor devono rimanere compatibili; per le vecchie scene senza anchor, migrare solo con corrispondenza verificabile, altrimenti conservare i dati e segnalare conflitti. Non sovrascrivere note, scene personalizzate, progressi, PNG locali modificati o archivi. Reimport idempotente. Metadati sconosciuti o invalidi: conservare contenuto, segnalare e usare fallback sicuro.

## Stato e collaudo
Le 29 pagine numerate del gruppo 1 hanno ricevuto una prima annotazione; i titoli H3 sono classificati preliminarmente. La copertura dei blocchi interni e l'esattezza semantica richiedono revisione. Il prequel facoltativo Il carro al guado non è incluso. Test richiesti: pagine legacy, sezioni annotate su section e heading, ID stabili, gallerie, PNG ufficiali/locali, ritratti alternativi e condivisi, immagini inline, riferimenti non validi, visibilità Master, reimport con progressi e personalizzazioni. Nessun test applicativo è attestato da questo documento.
