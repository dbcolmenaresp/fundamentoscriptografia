# fundamentoscriptografia
Fundamentos de la criptografia

Fundamentos de la Criptografía
La Criptografía (del griego kryptós, 'oculto', y graphein, 'escribir') es la disciplina que se ocupa de las técnicas de cifrado o codificado destinadas a alterar las representaciones lingüísticas de los mensajes con el fin de proteger su confidencialidad, integridad y autenticidad.

En esencia, la criptografía moderna es una rama de la matemática aplicada y la informática que utiliza algoritmos complejos para asegurar la información en entornos no seguros.

🎯 Objetivos Criptográficos Fundamentales
La criptografía no solo se trata de ocultar mensajes; su propósito se extiende a garantizar propiedades críticas en la comunicación y el almacenamiento de datos. Estos se conocen como los pilares de la seguridad de la información (CIA Triad y adiciones):

1. Confidencialidad (Confidentiality)
Definición: Asegurar que la información solo sea accesible por las entidades autorizadas.

Mecanismo Clave: Cifrado (Encryption). El mensaje (texto plano) se transforma en un formato ilegible (texto cifrado) mediante un algoritmo y una clave. Solo el poseedor de la clave correcta puede revertir el proceso (descifrado).

2. Integridad (Integrity)
Definición: Garantizar que los datos no han sido alterados, modificados, eliminados o destruidos de manera no autorizada durante la transmisión o el almacenamiento.

Mecanismo Clave: Funciones Hash y Códigos de Autenticación de Mensajes (MAC).

3. Autenticación (Authentication)
Definición: Verificar la identidad de las partes involucradas en una comunicación o transacción.

Mecanismo Clave: Firmas Digitales. Permite al receptor confirmar quién envió el mensaje.

4. No Repudio (Non-Repudiation)
Definición: Evitar que una entidad niegue haber realizado una acción (ej. enviar un mensaje o firmar un contrato).

Mecanismo Clave: Firmas Digitales combinadas con certificados digitales.

⚙️ Tipos de Cifrado (Algoritmos)
La criptografía se divide principalmente según el tipo de clave utilizada para cifrar y descifrar:

1. Criptografía de Clave Simétrica (Cifrado de Clave Secreta)
Principio: Se utiliza una única clave para cifrar y descifrar la información.

Ventajas: Es extremadamente rápida y eficiente, ideal para cifrar grandes volúmenes de datos.

Desventajas: El principal desafío es la distribución segura de la clave. Si la clave es interceptada, la seguridad del mensaje se pierde.

Ejemplos de Algoritmos: AES (Advanced Encryption Standard), DES (Data Encryption Standard).

2. Criptografía de Clave Asimétrica (Cifrado de Clave Pública)
Principio: Se utiliza un par de claves matemáticamente relacionadas:

Clave Pública: Se comparte libremente y se utiliza para cifrar mensajes.

Clave Privada: Se mantiene secreta y se utiliza para descifrar los mensajes cifrados con su clave pública correspondiente.

Ventajas: Resuelve el problema de la distribución de claves y permite la autenticación y el no repudio (usando la clave privada para firmar).

Desventajas: Es mucho más lenta que la criptografía simétrica.

Ejemplos de Algoritmos: RSA, ECC (Elliptic Curve Cryptography).

💡 Nota: En la práctica, los sistemas modernos (como SSL/TLS en HTTPS) utilizan un cifrado híbrido: la criptografía asimétrica se usa solo para intercambiar de forma segura una clave simétrica (mucho más corta), y luego la criptografía simétrica se usa para cifrar el grueso de los datos.

🔑 Herramientas Criptográficas Adicionales
1. Funciones Hash Criptográficas
Definición: Son algoritmos que toman una entrada de cualquier tamaño (mensaje, archivo) y producen una cadena de bytes de tamaño fijo y único (llamado hash o digest).

Propiedades Esenciales:

Unidireccionalidad: Es computacionalmente inviable revertir el hash para obtener el mensaje original.

Resistencia a Colisiones: Es prácticamente imposible que dos entradas diferentes produzcan el mismo hash.

Uso: Se utilizan para verificar la integridad (si un solo bit del archivo cambia, el hash cambia drásticamente) y para almacenar contraseñas de forma segura.

Ejemplos: SHA-256, SHA-3.

2. Infraestructura de Clave Pública (PKI)
Definición: Es el sistema necesario para gestionar, distribuir, revocar y verificar certificados digitales basados en criptografía asimétrica.

Uso: Es lo que permite a los navegadores web confiar en un sitio (candado verde en el navegador) y lo que soporta el uso de las Firmas Digitales para asegurar la autenticidad y el no repudio.

La criptografía, por lo tanto, no es solo un conjunto de códigos secretos, sino una ciencia matemática fundamental que proporciona los cimientos esenciales para la seguridad en el mundo digital y las comunicaciones.

El Cifrado César Modular

El Cifrado César (también conocido como cifrado por desplazamiento o código de cambio) es uno de los métodos de cifrado por sustitución más simples y antiguos. Recibe su nombre de Julio César, quien lo utilizaba para comunicarse con sus generales. La característica que lo convierte en modular es la aplicación de la aritmética modular para asegurar que la sustitución se mantenga dentro del límite del alfabeto. 

I. Fundamentos Matemáticos

El Cifrado César se basa en la aritmética modular. Para fines criptográficos, se establece un conjunto finito de símbolos, que en este caso son las letras del alfabeto (usualmente sin distinción entre mayúsculas y minúsculas y sin incluir espacios o puntuación, aunque en la práctica moderna sí se incluyen).

A. El Módulo (m)

El módulo m se define como el tamaño del alfabeto.
* Para el alfabeto latino estándar de A-Z, m = 26.

 B. La Clave (k)

La clave k es el valor de desplazamiento fijo. Es un número entero que indica cuántas posiciones se moverá cada letra en el alfabeto.

II. Fórmulas de Cifrado y Descifrado

Para aplicar las fórmulas, primero se debe mapear cada letra del alfabeto a un índice numérico x, donde A = 0, B = 1, ..., Z = 25.

A. Fórmula de Cifrado (C)

El cifrado se calcula sumando el índice numérico del texto plano (P) y el valor de la clave (k), y luego tomando el resultado módulo 26.

C = (P + k) mod(m)

Donde:
* C: Índice numérico del texto cifrado.
* P: Índice numérico del texto plano.
* k: Valor del desplazamiento (la clave).
* m: Tamaño del alfabeto (26).

El operador módulo (mod(m)) es crucial. Si la suma P + k excede 25 (el índice de Z), la operación módulo provoca que el índice "envuelva" y regrese al inicio del alfabeto.

B. Fórmula de Descifrado (P)

El descifrado es la operación inversa, donde la clave k se resta del índice del texto cifrado (C).

P = (C - k) mod(m)

Al igual que en el cifrado, la operación módulo garantiza que el resultado se mantenga dentro del rango [0, m-1]. En la implementación práctica en programación, para evitar resultados negativos del módulo (que pueden comportarse de manera diferente según el lenguaje), a menudo se suma explícitamente el tamaño del alfabeto (m) antes de aplicar la operación módulo:

P = (C - k + m) (m)

Esto asegura que el resultado sea siempre un índice positivo o cero.

---

### III. Seguridad Criptográfica y Limitaciones

Desde una perspectiva académica, el Cifrado César modular posee una seguridad criptográfica extremadamente baja.

1.  Espacio de Claves Reducido: El número de claves posibles es igual al tamaño del alfabeto, m=26. En la práctica, solo hay 25 claves útiles (la clave k=0 no produce cifrado).
2.  Ataque por Fuerza Bruta: Debido al reducido espacio de claves, un atacante puede probar todas las 25 claves posibles en muy poco tiempo, recuperando el mensaje original sin esfuerzo computacional significativo.
3.  Análisis de Frecuencia: Al ser un cifrado monoalfabético (cada letra siempre se sustituye por la misma letra cifrada), es altamente vulnerable al análisis de frecuencia. La letra más común en el texto cifrado probablemente corresponde a la letra más común en el idioma del mensaje (por ejemplo, 'E' en español o inglés).

En conclusión, el Cifrado César Modular es una excelente herramienta para fines didácticos e ilustrar los principios de la aritmética modular en la criptografía, pero es completamente inadecuado para proteger información sensible en cualquier contexto moderno.
