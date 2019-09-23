### Conexión Cliente (en C) y Servidor (en Java)
- Descripción detallada: Al establecer la conexión entre cliente y servidor (indistinto de la plataforma o lenguaje) se espera que se envíe con éxito los JSON, no obstante, los strings se enviaban incompletos o con otros caracteres no relacionados a los que se ingresaron. Debido a que no cuenta con "Strings" sino que utiliza "char arrays" y C utiliza un /0 como condición de terminación de estos arreglos se ve la necesidad de pasar en un formato de red estándar lo que desea pasarse entre cliente servidor y luego interpretarlo individualmente según la arquitectura de cada lenguaje.
- Intentos de solución sin éxito.
  -- Se trató de enviar inicialmente del Servidor a C tratándo lo que se enviaba como si fuera String para C.

- Soluciones encontradas con su solución detallada.
  -- Se recurrió a traducir los mensajes como formato de red y luego "traducirlo" a String y a char array según se necesitara.

- Recomendaciones.
  -- Manejar JSON para facilitar el envio de mensajes.
- Conclusiones.
  -- Para la comunicación entre cliente y servidor deben contemplarse las diferencias de los lenguajes.

- Bibliografía consultada para este problemas específico.
  -- (s.f) Ejemplos java y C/linux v. 7.3 recuperado de http://www.chuidiang.org/java/sockets/cpp_java/cpp_java.php 

