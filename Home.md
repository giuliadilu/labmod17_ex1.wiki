MODELLAZIONE DI UN CUCCHIAIO DI LEGNO: inserimento immagine

prima di tutto ho creato un piano delle stesse dimensioni della foto dell'oggetto
![](https://github.com/giuliadilu/labmod17_ex1/blob/master/img/tutorial/1.jpg)

quindi ho inserito l'immagine al suo interno, cliccando l'icona "material map" e trascinando "standard" (a lato) nello spazio centrale della scheda. Quindi ho trascinato lì anche l'immagine e l'ho collegata alla voce "diffuse color". Cliccando su "standard" ho applicato la trasparenza e poi, cliccando sull'immagine, l'ho inserita all'interno del piano (assign material to selection). Ho ripetuto con altri piani (altre viste dell'oggetto).
![](https://github.com/giuliadilu/labmod17_ex1/blob/master/img/tutorial/4.jpg)

Modellazione manico: 
ho cominciato con la modellazione del manico con il comando cilindro, e l'ho completata con "turbosmooth"
![](https://github.com/giuliadilu/labmod17_ex1/blob/master/img/tutorial/6.jpg)

MODELLAZIONE DI UN CUCCHIAIO DI LEGNO: Modellazione cucchiaio (parte superiore)

ho creato una sfera e l'ho scalata dandole una forma più ellittica
![](https://github.com/giuliadilu/labmod17_ex1/blob/master/img/tutorial/8.jpg)

Ho tagliato la sfera a metà (edit poly) e con il comando shell l'ho "duplicata" 
![](https://github.com/giuliadilu/labmod17_ex1/blob/master/img/tutorial/10.jpg)

Ho aggiunto un box e l'ho intersecato con la sfera (il box ha larghezza uguale a quella massima della sfera)
![](https://github.com/giuliadilu/labmod17_ex1/blob/master/img/tutorial/11.jpg)

Con il comando "Edit Mesh" ho modificato la faccia inferiore del box, scalandola e adattandola alla forma del cucchiaio nella foto retrostante.
![](https://github.com/giuliadilu/labmod17_ex1/blob/master/img/tutorial/12.jpg)

Quindi ho creato più edges (con edit poly-->selezionare un edge-->da comandi a destra selezionare ring e poi connect) e ho modificato i singoli vertici per rendere la forma meno squadrata e adattata a quella del cucchiaio (sempre con edit poly--> modifica vertici)
![](https://github.com/giuliadilu/labmod17_ex1/blob/master/img/tutorial/14.jpg)

Con il comando cut (edit poly) ho eliminato gli "eccessi" che nascondevano la parte concava del cucchiaio
![](https://github.com/giuliadilu/labmod17_ex1/blob/master/img/tutorial/15.jpg)

Con il comando "edit mesh" ho modificato il manico per renderlo più conforme a quello nella foto
![](https://github.com/giuliadilu/labmod17_ex1/blob/master/img/tutorial/16.jpg)
![](https://github.com/giuliadilu/labmod17_ex1/blob/master/img/tutorial/17.jpg)

Quindi con "Compound object" (menù a tendina sotto "standard primitives") ho modificato l'oggetto con le boleane (boolean): ho unito i tre elementi (manico, parte concava ed elemento intermedio) creando un unico oggetto 
![](https://github.com/giuliadilu/labmod17_ex1/blob/master/img/tutorial/18.jpg)
![](https://github.com/giuliadilu/labmod17_ex1/blob/master/img/tutorial/19.jpg)

Successivamente ho attivato il turbosmooth
![](https://github.com/giuliadilu/labmod17_ex1/blob/master/img/tutorial/20.jpg)

Dopodichè ho proseguito e terminato realizzando il piccolo dettaglio sulla parte inferiore del manico: ho creato un box che tagliasse il manico in quel punto e con il comando Compound object---> Boolean--> Subtract ho tagliato il manico.
![](https://github.com/giuliadilu/labmod17_ex1/blob/master/img/tutorial/21.jpg)

Quindi ho realizzato un piccolo cilindro che ho inserito all'interno del manico in quel punto e con edit poly---> polygon--> create ho chiuso il manico e l'ho collegato alla piccola rientranza
![](https://github.com/giuliadilu/labmod17_ex1/blob/master/img/tutorial/22.jpg)

