# Bitácora Técnica 2: Auditoría de Redes
**Asignatura:** Sistemas Informáticos
---
**Ismael Frías Fernández**

---

## Misión 1: Descubriendo la Identidad Local (IP Privada)

### Resultados y Análisis
* **¿Cuál es tu dirección IPv4 privada?**
    * Respuesta: 192.168.18.249
* **¿A qué clase de red privada (A, B o C) pertenece y por qué?**
    * Respuesta: C
* **Dirección IP en formato binario (32 bits):**
    * Respuesta: 11000000.10101000.00010010.11111001

---

## Misión 2: El Guardián de la Puerta (Puerta de Enlace)

### Resultados y Análisis
* **¿Cuál es la dirección IP de tu puerta de enlace?**
    * Respuesta: 192.168.18.1
* **Explicación del dispositivo y su función:**
    * Respuesta: 
    El dispositivo es tu router.
    Es (coloquialmente hablando) la entrada de tu casa, si esta no aparece de destino cuando algun aparato quiere hablar con el tuyo, ese paquete se lo pasa al router para que el se encargeue de llevarlo.

---

## Misión 3: La Cara Pública y la Magia del NAT

### Resultados y Análisis
* **¿Cuál es tu dirección IP Pública?**
    * Respuesta: 185.191.252.146
* **¿Aparece alguna dirección IPv6?**
    * Respuesta: No. Al ser una compañia pequeña y al ser tan cara y lenta la transición no han decidido actualizar su infraestructura.

### El Reto: Explicación del Protocolo NAT
* **Explicación (Ejemplo del mundo real):**
    > Cuando quieres visitar una web, mandas un mensaje pero no puedes utilizar el numero de escritorio porque fuera de las oficinas nadie sabe que numero de escritorio tienes. El nat actua como traductor del mensaje, lo que realiza es cambiar el numero del escritorio por la IP pública y se guarda una nota para que cuando le llegue la respuesta al mensaje debe poner el numero del escritorio de nuevo. Asi muchas personas de la oficina pueden mandar mensajes desde distintos escritorios utilizando la misma IP pública sin que los datos se mezclen a la vuelta. Todo esto es gracias al NAT.
---

## Misión 4: El Viaje del Paquete (Rastreo de Rutas)

### Resultados y Análisis
* **¿Cuántos "saltos" ha dado tu paquete hasta llegar al destino?**
    * Respuesta: 15
* **Fíjate en el primer salto. ¿Coincide con la Misión 2? ¿Por qué?**
    * Respuesta: Si coincide debido a que el primer salto que realiza es al router para poder salir.
* **¿En qué salto crees que tu paquete abandonó la red de tu proveedor?**
    * Respuesta: En el 3.
