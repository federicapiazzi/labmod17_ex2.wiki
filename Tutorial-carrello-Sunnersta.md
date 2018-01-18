# Pezzi da costruire

I pezzi di cui avremo bisogno per costruire il carrello Sunnersta sono 5.

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/00_scheda%20pezzi%20per%20tutorial.png)

# A e B.

I pezzi A e B, ovvero le due tipologie di viti, sono disponibili nel repository di classe [Class Archive](https://github.com/strumet/labmod17/tree/master/class_archive); per scaricarle clicca [qui](https://github.com/strumet/labmod17/blob/master/class_archive/vite_no_151404.max) e [qui](https://github.com/strumet/labmod17/blob/master/class_archive/vite_no_151413.max).

Le ho realizzate modificando quelle postate nello stesso repository da [Andrea Cerini](https://github.com/AndreaCerini).

## C.

Il pezzo C é abbastanza complicato da realizzare se si vuole raggiungere un alto livello di precisione. 

Si tratta di un ripiano in metallo realizzato piegando una lamiera. Ha dei buchi, dai quali ho cominciato a modellare.
La modellazione è iniziata dopo uno studio dell'immagine sottostante.

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/Immagine%20pezzo%20C.png?raw=true)

Per assicurarmi di realizzare il pezzo proporzionatamente, ho utilizzato questa immagine di riferimento.

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/ref/img_ripiano%20proporzioni.jpg?raw=true)

Il pezzo finito è scaricabile [cliccando qui](https://github.com/federicapiazzi/labmod17_ex2/blob/master/model/components/868649_C_ripiano.max).

### D.

Per la modellazione del pezzo D sono partita dall'immagine di riferimento sottostante.

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/ref/img_ref%20lato.jpg?raw=true)

Ho iniziato con un piano, partendo dal basso a sinistra. Con il piano ho iniziato a seguire l'andamento della struttura selezionando l'_edge_ da cui volevo proseguire con *move* e tenendo  premuto *shift*. 

Al termine di questo passaggio, ho inserito 3 loop facendoli correre lungo tutta la struttura. Questo permetterà l'aggiunta successiva dei fori.

Per realizzare i fori ho creato un cilindro di 8 edges, di cui ho rimosso tutti i _polygons eccetto la base. Ricorda di invertire la normale con _flip normals_.

Ho scalato il poligono della dimensione dei buchi. 

Ho copiato l'ottagono molte volte fino a disporne uno in corrispondenza di ogni foro.

Dopodichè ho aggiunto dei loop come mostrato in figura per ottenere i quattro _quads_ necessari all'inserimento degli ottagoni.

inserisco img

A questo punto selezioniamo la prima struttura che abbiamo creato e utilizziamo il comando *attach* per rendere la struttura e gli ottagoni parte dello stesso oggetto.
