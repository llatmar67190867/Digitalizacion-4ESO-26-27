# Encriptación 
En estas prácticas cortas, el profesor nos explicó un poco sobre la encriptación, cómo funciona y para que se utiliza. Básicamente, la encriptación, en pocas palabras, es el proceso de convertir información legible en un código ilegible para protegerla de accesos no autorizados. Existen varios tipos de encriptación, de los cuales hemos trabajado 3:

## Cifrado AES
El cifrado AES es el sistema de seguridad más utilizado en la actualidad para proteger nuestra información digital. Su función principal es transformar datos normales (como un mensaje, una foto o una contraseña) en un código secreto e ilegible para evitar que personas no autorizadas puedan verlos.

### Características principales:
• Es un cifrado simétrico: Esto significa que utiliza la misma clave secreta tanto para cerrar (cifrar) la información como para volver a abrirla (descifrar).
• Trabaja por bloques: En lugar de proteger los datos letra por letra, los divide en paquetes del mismo tamaño (128 bits) antes de aplicarles el código.

### ¿Cómo protege los datos?
El sistema organiza cada bloque de datos en una cuadrícula y los somete a varias "rondas" de mezcla matemática utilizando la clave secreta. En cada ronda se sustituyen valores y se desordenan las filas y columnas hasta que el mensaje original es irreconocible.
Dependiendo de lo larga que sea la clave, el sistema hace más rondas y ofrece mayor protección (existen tres niveles: AES-128, AES-192 y AES-256, siendo este último el más seguro, usado por bancos y gobiernos).

### Ejemplos en nuestro día a día:
Aunque no lo veamos, usamos el cifrado AES constantemente:

• Al enviar mensajes privados por aplicaciones como WhatsApp.

• Al conectarnos a una red Wi-Fi protegida con contraseña.

• Al navegar por páginas web seguras (las que tienen el candado o HTTPS).

• Al guardar archivos protegidos en la nube o en un disco duro.

**La práctica que realizamos fue muy sencilla. Básicamente, nos juntamos en parejas y decidimos una contraseña. A partir de ahí, nos compartíamos la encriptación que generaba el programa y la descifrábamos con la contraseña elegida**

Aquí podemos ver la página web que utilizamos para esta práctica: [Pincha aquí](https://cifraronline.com)

## Cifrado RSA 
El cifrado RSA es uno de los sistemas de seguridad más importantes de internet, llamado así por las iniciales de sus tres creadores. A diferencia de otros métodos, está pensado para poder enviar información secreta de forma segura entre dos personas que nunca antes se habían puesto de acuerdo en una contraseña.

### Características principales:

• Es un cifrado asimétrico: Esta es su mayor diferencia. En lugar de usar una sola clave, utiliza una pareja de claves diferentes pero conectadas matemáticamente entre sí.

• Clave pública y clave privada:

  • La clave pública se comparte con todo el mundo y sirve solo para cerrar (cifrar) el mensaje.
	
  • La clave privada es secreta, solo la tiene el dueño y es la única que sirve para abrir (descifrar) ese mensaje.

### ¿Cómo protege los datos?
Se basa en un problema matemático muy fácil de hacer hacia adelante, pero casi imposible de resolver al revés: multiplicar dos números primos gigantescos.
Para entenderlo fácil, funciona como un buzón de correos: cualquier persona puede meter una carta por la ranura usando tu clave pública, pero una vez dentro, nadie puede sacarla excepto tú, que eres el único que tiene la llave de la puerta (clave privada).

### Ejemplos en nuestro día a día:
Aunque es más lento que el cifrado AES, el RSA es fundamental para iniciar conexiones seguras:

• Navegación web segura (HTTPS): Cuando entras en la web de tu banco, RSA protege el intercambio inicial de datos.

• Firmas digitales y DNI electrónico: Sirve para demostrar que un documento oficial lo has firmado tú realmente y nadie lo ha modificado.

• Correo electrónico seguro: Para enviar correos cifrados que solo el destinatario pueda leer.

• Criptomonedas: Para proteger las carteras digitales y autorizar transferencias.

**Básicamente, aquí hicimos lo básico. Generamos una clave pública y otra privada. La pública la compartimos con la clase, y un compañero nos compartía una contraseña cifrándola con la clave pública. Posteriormente, nosotros desciframos esa clave, y a partir de ahí, empezamos a mandarnos mensajes a través del cifrado AES, el anterior.**

Aquí podemos ver la página web que utilizamos para esta práctica: [Pincha aquí](https://0x0bee.com/es-ES/tools/rsa)

## Cifrado HASH
A diferencia del cifrado AES o RSA, el Hash no sirve para ocultar mensajes y volverlos a leer después, sino para crear una "huella digital" única de cualquier archivo o texto. Su objetivo principal es comprobar que los datos son auténticos y que nadie los ha modificado por el camino.

### Características principales:
• Es un proceso irreversible: Es un camino de un solo sentido. Puedes convertir un texto en un código hash, pero es matemáticamente imposible volver atrás para recuperar el texto original a partir de ese código.

• Tamaño siempre fijo: No importa si introduces una sola palabra, una foto o una película entera; el resultado del hash siempre tendrá exactamente la misma longitud (una cadena corta de letras y números).

• Efecto avalancha: Si cambias una sola letra, una coma o un punto en el archivo original, el código hash resultante cambia por completo.

### ¿Cómo funciona?
Un algoritmo matemático (como los conocidos SHA-256 o MD5) lee toda la información de un archivo y la tritura hasta resumirla en un código único.
Para entenderlo fácil, funciona como una picadora de carne: puedes meter un filete y obtener carne picada (el hash), pero es imposible volver a pegar los trozos para reconstruir el filete original. Sin embargo, si dos filetes son idénticos, producirán exactamente el mismo resultado.

### Ejemplos en nuestro día a día:
Aunque no nos demos cuenta, el hash nos protege constantemente:
• Guardar contraseñas: Las páginas web seguras no guardan tu contraseña real, sino su hash. Cuando inicias sesión, comparan los hashes sin que nadie sepa tu clave secreta.

• Descarga de archivos: Sirve para comprobar que un programa o documento que te has descargado de internet no tiene virus ni se ha dañado durante la descarga.

• Blockchain y criptomonedas: Es la base que une los bloques de información para que nadie pueda falsificar transacciones.

**Con las funciones HASH, no realizamos ninguna práctica, únicamente utilizamos la página conjuntando con la explicación del profesor en la clase**

Aquí podemos ver la página web que utilizamos para encriptar diferentes textos, no hicimos práctica como tal: [Pincha aquí](https://hashes.com/es/generate/hash)

