# Encriptación 
En estas prácticas cortas, el profesor nos explicó un poco sobre la encriptación, cómo funciona y para que se utiliza. Básicamente, la encriptación, en pocas palabras, es el proceso de convertir información legible en un código ilegible para protegerla de accesos no autorizados. Existen varios tipos de encriptación, de los cuales hemos trabajado 3:

## Cifrado AES
El cifrado AES es el sistema de seguridad más utilizado en la actualidad para proteger nuestra información digital. Su función principal es transformar datos normales (como un mensaje, una foto o una contraseña) en un código secreto e ilegible para evitar que personas no autorizadas puedan verlos.

**Características principales:**
• Es un cifrado simétrico: Esto significa que utiliza la misma clave secreta tanto para cerrar (cifrar) la información como para volver a abrirla (descifrar).
• Trabaja por bloques: En lugar de proteger los datos letra por letra, los divide en paquetes del mismo tamaño (128 bits) antes de aplicarles el código.

**¿Cómo protege los datos?**
El sistema organiza cada bloque de datos en una cuadrícula y los somete a varias "rondas" de mezcla matemática utilizando la clave secreta. En cada ronda se sustituyen valores y se desordenan las filas y columnas hasta que el mensaje original es irreconocible.
Dependiendo de lo larga que sea la clave, el sistema hace más rondas y ofrece mayor protección (existen tres niveles: AES-128, AES-192 y AES-256, siendo este último el más seguro, usado por bancos y gobiernos).

**Ejemplos en nuestro día a día:**
Aunque no lo veamos, usamos el cifrado AES constantemente:

• Al enviar mensajes privados por aplicaciones como WhatsApp.

• Al conectarnos a una red Wi-Fi protegida con contraseña.

• Al navegar por páginas web seguras (las que tienen el candado o HTTPS).

• Al guardar archivos protegidos en la nube o en un disco duro.

