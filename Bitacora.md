Bitacora 28/8
Investigamos sobre el protocolo de Mqtt y en que se iba usar en nuestro esquema grafico .
Donde tenemos la Rpi con AWS greengras instalado , con su shadow donde va guardando datos offline si se pierde la conectividad y cuando la recupera, los manda todos juntos ala  nube , de IotCore , eso se hace haciendo un publisher con el protocolo mqtt y con un suscriber se pondra el dato sensado en el servidor web, y se guardara en la base de datos , para posteriores analisis si corresponde.

Bitacora 7/9
Investigamos sobre las bases de datos relacionales y no relacionales . Decidimos usar mysql que es la que nos recomendo la catedra. 

Bitacora 11/9
Averiguamos los puertos del sensor dht11 y cuales son los pines que necesitamos para conectar con la rpi ,un pin de data (va a dar los valores de temperatura y humedad), de vcc(va de 3,5 a 5,5v) y uno de gnd.
Utiliza una corriente de operacion de 0,3 mA(midiendo) y en (stand by)60 uA. Su rango de temperatura va estar dado entre 0 y 50 grados °C.Tiene una resolucion de 16 bits y un error de +/- 1°C +/- 1%.Necesitariamos 3 cables hembra-hembra para conectar el sensor.Cable de alimentacion para la rpi

Investigamos sobre AWS Green Grass  y la configuracion del entorno del rpi con Iot Core. Necesitariamos una rpi, cable hdmi , una sd de 8 gb en adelante .

Tomamos como referencia el ejemplo de que nos dio de la clase python+docker y modificamos la base de datos para crear valores aleatorios del sensor de temperatura y que se muestren en la pantalla.

Nuestro orden de prioridad en el trabajo sera primero hacer toda la parte del servidor web y con su respectiva interface web y despues tratar de hacer en paralelo la parte de la instalacion del greengrass en la rpi.

A futuro vamos a dejar mas estetico el front end y trabajaremos en el back end de la pagina para la persistencia de los datos en la bases de datos 


