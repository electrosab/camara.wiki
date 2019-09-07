# CAMARA DE CULTIVO

## REQUERIMIENTOS 

### INDICE 
1-Necesidad  
2-Caracteristicas de la camara    
3-Descripción del dispositivo   
4-Funcionalidades de hardware   
5-Firmware  

1  
**NECESIDAD**
El objetivo del proyecto, es contar con un dispositivo capaz de controlar la temperatura de una cámara de cultivo y tener la posibilidad de registrar (fecha, hora  y temperatura de la cámara) en una tarjeta SD.

2  
**CARACTERISTICAS DE LA CAMARA:**
Dimensiones: (1300mm (largo) x 1200mm (ancho) x 3000mm (alto) ).
Construida con paredes de durlock  y puerta térmica.
Tendrá un ventilador de techo para homogeneizar el ambiente.
Tendrá una lámpara de 200V (LED) con interruptor externo para iluminar el ambiente.
Tendrá un reedswitch en la puerta para indicar que se encuentra abierta mediante una luz y una señal sonora, y hará que se apaguen las salidas de potencia.
Tendrá un túnel de viento con una resistencia y un forzador de aire y un sensor de temperatura adecuado.
Tendrá un sensor de temperatura/humedad a unos 300mm debajo de las paletas del ventilador.


3  
**DESCRIPCION DEL DISPOSITIVO:**
Este dispositivo deberá ser capaz de controlar la temperatura interna de una cámara de cultivo, cuyas características técnicas se detallan a continuación.
Temperatura interna:  el usuario puede elegir, mediante la interface usuario entre (30°C y 45°C), (números enteros).  Error <+/- 1 grado
Para cumplir dentro de lo especificado, el usuario deberá mantener la temperatura del laboratorio en 25°C o bien, debe estar 5 grados por debajo de la temperatura deseada. 
Nota sobre la temperatura:  el equipo solamente podrá calentar. 
 

4  
**Funcionalidades de hardware:**
Se requiere de una interface usuario compuesta de una pantalla LCD (20x4). 3 botones, cuyas teclas son (SUBIR, BAJAR, OK). Una tarjeta Sd donde se guardarán los datos de (fecha, hora  y temperatura de la cámara).
Etapa de potencia: el equipo deberá tener la capacidad de controlar la corriente de una resistencia de 3000W (CA)
Para esta etapa se va a utilizar un TRIAC de potencia, el cual será controlado por el microcontrolador a través de un Opto-Triac, para ello, es necesario detectar en que momento la corriente proveniente de la red eléctrica pasa por cero.  Utilizaremos un Opto-transistor para esta tarea. 
Etapa de control: se necesita hacer uso de un control PID para obtener resultados dentro de las especificaciones.  El control PID tendrá un sensor de temperatura localizado a unos 200mm de distancia desde la resistencia calefactora de potencia.  

5  

**Firmware :**

Al encender el equipo, tendrá que aparecer una pantalla de bienvenida donde podemos poner un saludo inicial, por ejemplo (control de temperatura capse_06), o el nombre que deseen. 
Esta pantalla durara unos 3 segundos aproximadamente. 
Durante estos 3 segundos, si se presiona el botón OK durante dos segundos o más (deberá quedarse esperando que lo suelten) entramos a un menú oculto donde podemos elegir  MODO SERVICE, o MODO USUARIO. En este menú oculto, tendremos la posibilidad de ajustar los parámetros PID (Kp, Ki, Kd) moviendo 3 presets de ajuste y observando los valores en pantalla. Al elegir un valor, este quedara grabado en memoria, por más que alguien toque el potenciómetro después. Y podrá ser cambiado nuevamente reiniciando el equipo y volviendo a entrar en modo oculto. Luego, se podrá elegir que el equipo inicie en MODO SERVICE, o MODO USUARIO.

MODO SERVICE: en este modo, al terminar de setear los parámetros PID,  el equipo inicia a la panta principal. En esta pantalla, vamos a poder setear la temperatura desea.  Luego,  tendremos que navegar con las flechas, SUBIR, BAJAR, hasta la palabra INICIAR. Cuando damos OK, comienza a controlar la temperatura y en el display observamos la temperatura real que marca el sensor de temperatura del PID. También veremos la temperatura que marca el sensor que está en la salida del ventilador de techo. (esta es la temperatura promedio de la cámara que será la que se ve en MODO USUARIO).

 






