Bitacora 28/8
Investigamos sobre el protocolo de Mqtt y en que se iba usar en nuestro esquema grafico .
Donde tenemos la Rpi con AWS greengras instalado , con su shadow donde va guardando datos offline si se pierde la conectividad y cuando la recupera, los manda todos juntos ala  nube , de IotCore , eso se hace haciendo un publisher con el protocolo mqtt y con un suscriber se pondra el dato sensado en el servidor web, y se guardara en la base de datos , para posteriores analisis si corresponde.

Bitacora 7/9
Investigamos sobre las bases de datos relacionales y no relacionales . Decidimos usar mysql que es la que nos recomendo la catedra.

Bitacora 11/9
Investigamos sobre AWS Green Grass  y la configuracion del entorno del rpi con Iot Core. Necesitariamos una rpi, cable hdmi , una sd de 8 gb en adelante , el sensor dht11 .

Tomamos como referencia el ejemplo de que nos dio de la clase python+docker y modificamos la base de datos para crear valores aleatorios del sensor de temperatura y que se muestren en la pantalla.


