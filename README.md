# Configurar un atles de QGIS

Un atles de QGIS, és l'eina que permet mostrar un conjunt de dades, en forma de mapa o de cartografia, i organitzada en fulls. Cadascun dels fulls que formen part de l'atles, pot venir definit per una malla de cel·les regulars (per exemple, rectangles) o bé, per polígons irregulars. En el següent exemple, es mostra com emprar el límits d'alguns barris de la ciutat de Barcelona, com a "fulls" de l'atles mostrant, a cadascun d'ells, únicament les dades del barri en qüestió.

La situació de partida d'aquest exemple, és una capa amb els usos del sòl de la ciutat de Barcelona, i una segona amb la delimitació dels barris de la ciutat.

### Construir la capa de fulls

Per crear la capa que actuarà de full en l'atles, es poden seleccionar a l'atzar, alguns dels barris de la ciutat, i crear un nova capa precisament amb aquesta selecció. A la capa exportada, se li assignarà, per exemple, el nom **barris_fulls**.

![image](/imatges/a1.png)

Una vegada carregada aquesta capa al panell de capes, amb la intenció que cada barri actuï en forma de màscara, caldrà aplicar un estil consistent en polígons invertits, sense contorn i amb un farciment de color blanc.

![image](/imatges/a2.png)

### Configurar el layout de cada full

Havent configurat la capa anterior, caldrà crear una nova composició de mapa o *layout* (*Project > New Print Layout...*), i assignar-li un nom (per exemple, **atles_barris**)

A la pàgina de *layout*, es pot configurar el color de fons del mapa (**#a19595**) i, a continuació, es selecciona l'eina **Add Map** i es pot procedir a dibuixar un espai de mapa que ocupi aproximadament dos terços del full.

![image](/imatges/a3.gif)

Si fos necessari, es pot reconfigurar més tard, l'espai de mapa per tal d'adaptar-lo a la resta d'elements del mapa: escala, llegenda, textos, ... Pel que fa al contingut de l'element mapa, no cal ajustar-ho manualment ja que serà el propi atles qui ho farà en activar-lo.

### Activar l'atles

Havent incorporat l'element de mapa, cal activar la pestanya **Atlas**, marcar la casella **Generate an atlas** i, dins de l'apartat *Coverage layer*, cal obrir el desplegable on es mostren totes les capes carregades al panell de capes, i escollir la capa preparada en el pas anterior: **barris_fulls**. Si no es configura de manera automàtica, es pot seleccionar la variable que conté els noms dels barris (**NOM**) en l'apartat *Page name*:

![image](/imatges/a4.png)

Per acabar, caldrà seleccionar novament l'element de mapa i, dins de les seves propietats, activar la casella **Controlled by Atlas**. A continuació, en fer un clic sobre la icona **Preview Atlas** visible a la barra d'eines de l'atles, automàticament l'element mapa es centrarà per tal de mostrar tota la extensió del primer barri de l'atles.

![image](/imatges/a5.gif)

Amb les eines de navegació de l'atles, o bé a través del desplegable, es pot navegar a través dels fulls per tal de veure el resultat i comprovar que tot s'ha configurat correctament.

![image](/imatges/a6.gif)


### Afegir la resta d'elements

Una vegada configurat el funcionament general de l'atles, és el moment d'incorporar la resta d'elements de la cartografia: barra d'escala i llegenda. Pel que fa a la llegenda, a banda de configurar-la manualment, és important activar la casella **Only show items inside current atlas features**, per tal que la llegenda, només mostri aquelles entrades que es puguin veure a la cartografia.

![image](/imatges/a7.png)

### Ús de les variables de l'atles

QGIS incorpora algunes variables que es poden utilitzar per a incloure textos i títols, que aquests siguin contextuals i adaptats a cadascun dels fulls de l'atles. Així, les variables *@atlas_pagename* o *@atlas_pagenumber*, emmagatzemen el nom de cada barri/full, o el número de pàgina. Així doncs, es pot incloure una caixa de text i substituir el text inicial *Lorem ipsum* pel següent text, que combina cadenes de text manuals amb els valors que emmagatzemen variables i columnes:

 **@atlas_pagename ||'\n'|| '(districte de '|| "DIST" ||')'**

 ![image](/imatges/a8.png)

Gràcies a les variables *@atlas_featurenumber* i *@atlas_totalfeatures* es pot construir un indicador de full, respecte del total de fulls de que es composa l'atles. Per a configurar-ho, cal incloure una nova caixa de text i substituir el text per defecte per la següent línia:

**'Full '||@atlas_featurenumber||'/'|| @atlas_totalfeatures**

![image](/imatges/a9.png)

### Configurar un mapa de situació

Per acabar, pot resultar recomanable incloure un mapa de situació general per tal de veure sobre quina part de la ciutat, se centra cadascun dels fulls de l'atles. Així doncs, en primer lloc cal bloquejar l'aspecte de l'element de mapa de l'atles (*Lock layers* i *Lock styles for layers*) i a la finestra principal de QGIS, caldrà preparar la capa que s'utilitzarà al mapa de situació. La capa resultant d'un procés de dissolució dels polígons de barris, igualant color de vora i de farcit (**#e9ddc7**), serà perfecte.

A continuació, de nou a la finestra de layout, cal agafar novament l'eina per afegir un mapa i dibuixar l'espai on es mostrarà el mapa de situació (angle inferior dret). Cal ajustar l'escala i la ubicació per tal que es mostri de manera adequada i, a les seves propietats, anar a l'apartat *Overviews*, fer un clic sobre el botó **Add a new overview** i a l'apartat *Map frame*, obrir el desplegable i escollir l'opció **Map 1** (o, en el cas que s'hagi reanomenat l'element de mapa, el seu corresponent nom).

![image](/imatges/a10.png)
