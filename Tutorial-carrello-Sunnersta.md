## Pezzi da costruire

I pezzi di cui avremo bisogno per costruire il carrello Sunnersta sono di 5 diverse tipologie. Vedi la scheda sottostante.
![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/00_scheda%20pezzi%20per%20tutorial.png?raw=true)

## A. Vite corta.

Iniziamo la modellazione della prima vite creando un'elica.

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/01_helix.PNG?raw=true)

Estrudiamo ed effettuiamo una operazione *bridge* alle estremità, come mostrato nell'immagine. 

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/02_extrude.PNG?raw=true) ![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/03_bridge.PNG?raw=true)

Con _border_ (*3*) selezioniamo il buco a elica, e con _edge_ (*2*) deselezioniamo i due edges finali, come mostrato. Con *bridge* riempiamo la parte cava.

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/04_select%20border%20disselect%20edges.PNG?raw=true) ![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/05_bridge.PNG?raw=true)

Selezioniamo _polygon_ (*4*) e poi clicchiamo su un quadrilatero della parte che andrà a costituire l'elica sporgente, e tenendo premuto *shift* selezioniamo tutti gli altri quadrilateri. Deselezioniamo i due alle estremità per ottenere una selezione come quella mostrata.  

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/06_polygon%20hold%20shift%20select.PNG?raw=true) ![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/07_selection.PNG?raw=true)

Con *bevel* creiamo la sporgenza elicoidale. Assicurarsi di aver selezionato _local normal_ come in figura. Modificare gli altri parametri fino a raggiungere il risultato desiderato.

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/08_bevel.PNG?raw=true) 

Selezioniamo gli _edges_ alle estremità e con _make planar_ lungo l'asse Z appiattiamo la parte supeiore ed inferiore. Come si vede dall'immagine, si creano dei difetti che andiamo ad eliminare con _vertex_ selezionando il vertice e applicando un *weld*. 

![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/09_make%20planar%20difetti.PNG?raw=true)
![](https://github.com/federicapiazzi/labmod17_ex2/blob/master/img/tutorial/10_weld.PNG?raw=true)


