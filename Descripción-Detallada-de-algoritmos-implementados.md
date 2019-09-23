## Flujo de ejecución del juego

Se procede a explicar el funcionamiento del algoritmo de ejecución implementado para la resolución del problema "DonCEy Kong Jr".

![planIteraciones](https://github.com/fabian152195/ServerDK/blob/master/algoritmosDesarrollados.png)

Inicialmente el juegador desde la interfáz inicial, aclara que desea ser un observador o un jugador. Envia un mensaje tipo JSON al servidor con la solicitud. Este último, verifica:
> Que tiene una sala disponible para un jugador activo.
> Que existe una sala activa, con menos de dos observadores, para el caso que el cliente elija ser espectador.

A continuación, el servidor envía cada 10 milisegundos un mensaje al cliente conteniendo las posiciones de todo lo que debe graficar (posición de dkjunior, frutas y cocodrilos).

Este a su vez se encuentra escuchando las instrucciones que vienen de parte del cliente. Una vez que recibe una instrucción de parte del cliente, valida las colisiones, altera los valores que mantiene en su 'base de datos' (posiciones de frutas, cocodrilos y dkjunior) para enviar nuevamente al cliente el json con lo que debe graficar.

Por su parte el servidor también se mantiene atento a instrucciones que el administrador del juego (el que maneja el servidor) envie al cliente. Este indica si desea:
1. Agregar una fruta
2. Eliminar una fruta
3. Agregar un cocodrilo

Lo anterior es factible en cualquier punto de un juego activo. El flujo de ejecución finaliza una vez que dkJnr llega a donde DK padre. 