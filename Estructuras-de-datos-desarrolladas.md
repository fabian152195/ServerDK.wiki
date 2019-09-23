
## JSON - Estructura de Comunicación

Esta es la estructura de comunicación utilizada tanto para lo necesario del manejo lógico como la interfaz gráfica. El servidor envía este JSON con toda la información necesaria para graficar a todos jugadores/observadores de cada sala de juego activa.

---

{"UPDATE":{"FRUITS":[["1","614","23"],["2","312","143"]],<br/>
"GAME":["3","6900","17","5"],<br/>
"CROCODILES":[["r","45","654"],["b","510","52"],["B","342","354"],["R","153","197"]],<br/>
"DKJR":[null,"0","552"],<br/>
"FRUITPOINTS":[["6000","81","352"],["10000","302","223"]]}}<br/>

---

Esta es la estructura predominante entre la comunicación Java/C, compuesta por JavaArrays principalmente como se observa en el ejemplo anterior. 

## Listas - (LinkedList<String>)

Se utilizan estas listas que están compuestas por elementos tipo string para cuando el servidor (administrador) desea editar alguna de las salas de juego activas, agregando cocodrilos/frutas o bien eliminando estas útlimas. 
