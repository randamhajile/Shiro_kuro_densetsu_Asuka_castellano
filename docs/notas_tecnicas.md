## Traducción
- **Pantalla de título**: se ha añadido una "U" para que salga "ASUKA" en la pantalla de título, y no "ASKA" como en el juego original.
- **Texto en vertical**: se ha modificado una rutina en la intro para que el texto aparezca de forma horizontal y no vertical como en el juego original.
- **Formato**: imagen de disco FAT12 de 720 KB. Los capítulos (NO1–NO8, AUTOEXEC.BAS) son programas MSX-BASIC tokenizados. Cada línea tiene el puntero a la siguiente, el número de línea y el cuerpo. Hay que leerlas siguiendo los punteros, porque las constantes enteras contienen bytes cero.
- **Fuente personalizada**: añade acentos, ñ, ¿ ¡ y « ». Códigos: á=0x80, é=0x81, í=0x82, ó=0x83, ú=0x84, ñ=0x86, ¿=0x88, ¡=0x89, «=0x8f, »=0x90. La comilla recta " se convierte en el glifo 0x91, así que el diálogo va entre « ». Faltan ō, à, è, ï, ô, —, … y °.
- **Dónde está el texto**:
  - NO1 lleva el texto en cadenas dentro del propio programa.
  - En el resto, los textos largos están en ficheros gráficos (T25, T34, T6, T7, T8) que se copian a VRAM. Una rutina en código máquina lee cada entrada, que es un byte de longitud seguido del texto. El programa la localiza con la constante QA=&H….
  - Cada bloque debe pesar menos de unos 27000 bytes. Más grande hace fallar la copia con «Illegal function call», y por eso se regruparon los textos.
- **Maquetación**: las líneas se ajustan a 30 caracteres y se rellenan con espacios hasta 32. Cada página tiene unas 6 líneas y termina con «Pulsa RETURN». Los menús se limitan a 8 caracteres.
- **Reinserción**: una entrada modificada se añade al final del bloque. Después se actualiza la constante QA y el tamaño del fichero.
- **Arreglos gráficos**: se hicieron editando el BASIC. Hay rellenos negros contra las franjas de paleta, COLOR=NEW al inicio de NO5 para restaurar la paleta y pantallas de título y créditos con LOCATE. Los créditos finales acaban en un bucle sin fin.
- **Créditos**: correcciones en los títulos de crédito finales por romanizaciones incorrectas del japonés.
- **Uniformidad del título**: en el juego original, se utilizaba como subtítulo "ASKA" o "Asuka no tami". Se ha decidido usar en todos los casos "Asuka".
- **Referencias a la cuarta entrega**: en la versión original de cinta de casete, se hacía referencia a la cuarta entrega con el título "Harumagedon" (Apocalipsis); en cambio, en la versión de disquete, se cambió ese título a "Hametsu" (Destrucción). Como al final nunca apareció dicha entrega para MSX, se ha optado por usar el primer título. Más información sobre ello [aquí](un_poco_de_contexto.md).

## Corrección de bugs
- Texto vacío antes de «¡Espera, Hyakki!…»: el original mostraba un cuadro vacío. Ahora tiene el texto correspondiente, siguiendo un *gameplay* del juego original en cinta de casete
- Aparición prematura de Hyakki en el mundo del rencor, lo que impedía leer conversaciones con dos personajes. Ahora Hyakki aparece donde debería.
- Textos que pasaban demasiado rápido o se veían mal:
  - Pausa tras la frase de Belgarder («…zanjaré mi rencor hacia ti con Sagihime»): ahora hay un «Pulsa RETURN».
  - Esperas que faltaban: añadidas en NO8, líneas 581 y 1340, donde el texto no daba tiempo a leerlo.
  - Páginas descompensadas: la paginación de los textos largos se reequilibró para que las líneas se repartan mejor entre una pantalla y otra.
