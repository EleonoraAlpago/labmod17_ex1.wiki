# MODELLAZIONE EX_01
## INSERIMENTO IMMAGINE
Per cominciare ho creato un piano disposto in verticale, delle stesse dimensioni dell'immagine da inserirvi
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/piano.png)
Tramite il _material editor_ ho assegnato come sfondo l'immagine con vista frontale dell'oggetto da modellare
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/material%20editor.png)
Per facilitare l'operazione di modellazione l'immagine è stata posizionata in modo tale che la base dell'oggetto si trovi appoggiata sulla griglia
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/immagine%20posizionata.png)
## MODELLAZIONE
### Creazione del solido di base
Per riprodurre questo oggetto sono partita dalla forma primitiva del cilindro che è stato posizionato in corrispondenza dell'immagine per poter seguire al meglio le linee di contorno
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/cilindro%20posizionato.png)
Per conferire una forma tronco conica è stato selezionato il bordo superiore ed è stata effettuata un'operazione di scale sul piano _xz_
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/scale%20parte%20superiore.png)
Dopo aver selezionato i poligoni interni, sulla faccia superiore del cilindro, ho applicato il movimento in verticale per poter conferire una certa pendenza alla parte esterna della faccia
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/pendenza%20parte%20sup%20e%20selezione.png)
Selezionando gli stessi poligoni viene effettuata un'estrusione; 
Ho creato in seguito un nuovo loop sulla faccia superiore del solido appena estruso tramite il comando _connect_
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/connect%20per%20un%20nuovo%20loop.png)
Selezionando nuovamente i poligoni interni al loop creato viene effettuata un'ulteriore estrusione
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/estrusione%202.png)
La faccia superiore viene "svincolata" dal resto del solido
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/detach.png)
La faccia viene ridimensionata sul piano _xz_
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/scale%20tappo.png)
La faccia viene estrusa
![](https://github.com/EleonoraAlpago/labmod17_ex1/blob/master/img/tutorial/estrusione%203.png?raw=true)
### Modellazione curve
Per conferire all'oggetto le giuste curve è stato utilizzato il comando _chamfer_, selezionando innanzitutto il loop da "arrotondare"
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/loop%20per%20chamfer.png)
Sono state regolate le impostazioni per poter raggiungere l'effetto desiderato
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/chamfer.png)
Sempre per ottenere un risultato quanto più congruente con l'oggetto reale sono state create nuove mesh, tramite la selezione di vari bordi in successione e il comando _connect_
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/ring.png)
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/nuove%20mesh.png)
Le stesse operazioni sono state effettuate ogni volta che la superficie dell'oggetto richiedeva una particolare curvatura
### Modellazione beccuccio
Per il beccuccio è stato usato come solido di base un tubo
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/tubo%20beccuccio.png)
E' stato riposizionato, ridimensionato e ruotato in modo da farlo corrispondere all'inclinazione reale
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/rotazione.png)
E' stata ruotata la parte terminale del beccuccio
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/altra%20rotazione.png)
In seguito è stata spostata per rendere il solido uniforme
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/spostamento.png)
Lo stesso è stato eseguito per l'ultima parte del beccuccio che è inoltre stata ridimensionata per renderla più simile all'oggetto reale
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/scale%20beccuccio.png)
## RISULTATO FINALE
![](https://github.com/EleonoraAlpago/labmod17_ex1/raw/master/img/tutorial/elemento%20finale.png)






