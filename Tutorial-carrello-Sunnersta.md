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

Ho iniziato con un piano con 4 segmenti in larghezza, o _width segments_, partendo dal basso a sinistra. I 3 loop all'interno del piano permetteranno l'aggiunta successiva dei fori.

Converto il piano in _editable poly_ e inizio a seguire l'andamento della struttura selezionando gli _edges_ all'estremità superiore trascinandoli con *move* e tenendo  premuto *shift*. 

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/C%201.PNG?raw=true)

Seguo la struttura. 

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/C1.1.PNG?raw=true)

Per creare la seconda sbarra verticale aggiungo due loops come mostrato e faccio un _bridge_.

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/C1.2.PNG?raw=true)
![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/C%202.PNG?raw=true)

Faccio la stessa cosa per le sbarre orizzontali.

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/C%203.PNG?raw=true)

Per realizzare i fori ho creato un cilindro di 8 _edges_, di cui ho rimosso tutti i _polygons_ eccetto la base. Ricorda di invertire la normale con _flip normals_.

Ho scalato il poligono della dimensione dei buchi e l'ho copiato molte volte fino a disporne uno in corrispondenza di ogni foro.

Dopodichè ho aggiunto dei loop come mostrato in figura per ottenere i quattro _quads_ necessari all'inserimento degli ottagoni.

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/C%205.PNG?raw=true)

A questo punto selezioniamo la prima struttura che abbiamo creato e utilizziamo il comando *attach* per rendere la struttura e gli ottagoni parte dello stesso oggetto.

Cancelliamo i _quads_ come mostrato in figura e con _bridge_ uniamo i lati dell'ottagono alla struttura.

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/C%206.PNG?raw=true)

Cancelliamo il _polygon_ dell'ottagono e selezioniamo i suoi lati. Con *shift* e *scale* premuti insieme creiamo un altro ottagono all'interno per fare in modo che i buchi siano definiti quando applicheremo il _turbosmooth_.

Ho deciso di perfezionare alcuni punti della struttura per renderla meno carica di vertici e migliore per il_turbosmooth_, ad esempio come mostrato nella figura sottostante.

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/C%207.PNG?raw=true)

Ora procediamo ad usare il comando *shell* per dare spessore.

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/C%208.PNG?raw=true)

Infine applichiamo il *turbosmooth* con 2 iterazioni e _isoline display_.

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/C%209.PNG?raw=true)
![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/C%2010.PNG?raw=true)

Il pezzo C ha anche una ruota in fondo, che però ho modellato a parte ed in seguito aggiunto come xref. E' molto semplice da modellare, basta partire da un ottagono.
La puoi scaricare [qui](https://github.com/federicapiazzi/labmod17_ex2/blob/master/model/components/868649_E_ruota.max).

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/C%2011.PNG?raw=true)

Il risultato finale, dopo aver aggiunto la rota, è questo:

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/C%2012.PNG?raw=true)

## E.

Il pezzo E è facilmente modellabile seguendo la logica del pezzo D. Lo puoi trovare completato [qui](https://github.com/federicapiazzi/labmod17_ex2/blob/master/model/components/868649_F_manico.max).