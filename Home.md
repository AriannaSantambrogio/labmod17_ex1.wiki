# Modellazione di un'oliera.
## Operazioni iniziali.
Per prima cosa inserisco tre immagini di riferimento relative alle viste "top", "front" e "left"; le taglio e le muovo in modo da mostrare correttamente l'oggetto da modellare.

![](https://github.com/AriannaSantambrogio/labmod17_ex1/blob/master/img/tutorial/1.JPG)

## Modellazione corpo principale.
Il corpo principale dell'oggetto è costituito da un cilindro semplice con una scanalatura orizzontale nella parte superiore.
Creo un cilindro di 11 lati e lo dimensiono facendo riferimento alle immagini.

![](https://github.com/AriannaSantambrogio/labmod17_ex1/blob/master/img/tutorial/1.5.JPG)

Per rendere la superficie curva applico il comando "TurboSmooth". Per rendere piatte le basi inferiore e superiore, tramite i comandi "Swift Loop" e "Edit Poly",   aggiungo  e muovo i loop in prossimità delle curve. Li posiziono molto vicini per avere una curvatura meno accentuata, più ad angolo retto.
Per creare la scanalatura aggiungo dei loop, li scalo e li muovo fino ad ottenere l'effetto desiderato.

![](https://github.com/AriannaSantambrogio/labmod17_ex1/blob/master/img/tutorial/2.JPG)  

Visualizzo l'oggetto modellato nascondendo le facce sul modello (Edged Faces).

![](https://github.com/AriannaSantambrogio/labmod17_ex1/blob/master/img/tutorial/3.JPG)

## Modellazione corpo superiore.
Il corpo superiore ha forma cilindrica e presenta un foro per la fuoriuscita dell'olio. La superficie in alto è curva e inclinata.
Per prima cosa creo un cilindro di 11 lati e lo posiziono sopra il corpo principale dell'oliera.

![](https://github.com/AriannaSantambrogio/labmod17_ex1/blob/master/img/tutorial/4.JPG) 

Il corpo superiore e quello inferiore si toccano in modo diretto, quindi tolgo la curvatura che si creerebbe applicando il comando "TurboSmooth" spostando un loop vicino alla base del cilindro.

![](https://github.com/AriannaSantambrogio/labmod17_ex1/blob/master/img/tutorial/6.JPG)

Inclino la base superiore usando i comadi "Edit Poly", "Ruota" e "Sposta".

![](https://github.com/AriannaSantambrogio/labmod17_ex1/blob/master/img/tutorial/5.JPG)

Rendo curva la superficie applicando il comando "TurboSmooth".

![](https://github.com/AriannaSantambrogio/labmod17_ex1/blob/master/img/tutorial/7.JPG)

La curva creata è troppo convessa rispetto alla forma reale dell'oggetto, quindi la modifico aggiungendo, ruotando e spostando nuovi loop.

![](https://github.com/AriannaSantambrogio/labmod17_ex1/blob/master/img/tutorial/7%2C5.JPG)

Per creare la superficie leggermente bombata della parte superiore opero applicando piccole modifiche tramite il comando "Edit Poly", muovendo e ruotando gli "edge" e i "polygon".

![](https://github.com/AriannaSantambrogio/labmod17_ex1/blob/master/img/tutorial/8.JPG)

![](https://github.com/AriannaSantambrogio/labmod17_ex1/blob/master/img/tutorial/10.JPG)

Per creare il il foro, aggiungo dei loop nel posto indicato dalle immagini di riferimento e cancello due superfici. 
Per rendere la forma migliore, opero sui vertici, muovendoli sino ad ottenere l'effetto desiderato.

![](https://github.com/AriannaSantambrogio/labmod17_ex1/blob/master/img/tutorial/12.JPG)

La parte superiore ha uno spessore molto piccolo, lo applico utilizzando il comando "Shell".

![](https://github.com/AriannaSantambrogio/labmod17_ex1/blob/master/img/tutorial/13.JPG)

La modellazione si conclude osservando la forma globale dell'oggetto, controllando la correttezza delle forme appena create.

![](https://github.com/AriannaSantambrogio/labmod17_ex1/blob/master/img/tutorial/14.JPG)




