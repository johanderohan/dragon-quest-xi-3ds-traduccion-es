# Dragon Quest XI para Nintendo 3DS — Traducción al castellano

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/nintendo-3ds/dragon-quest-xi-3ds)**.

Traducción del japonés al español de España de la edición de Nintendo 3DS de *Dragon Quest XI*. Permite jugar en 2D y 3D y recorrer el Laberinto del Tiempo con los cronolinos.

**[Descargar la versión 1.0.1](../../releases/tag/v1.0.1)**

## Actualizar desde la versión 1.0

**LayeredFS**. Cierra el juego y sustituye únicamente `code.ips` por el del nuevo ZIP. En Luma3DS está en `luma/titles/0004000000199200/`. En Azahar está en la carpeta de mods del título. Conserva la carpeta `romfs` y tus partidas.

**XDELTA**. La versión 1.0 sin mods no se ve afectada por este fallo de LayeredFS. Si quieres actualizar, vuelve a aplicar el parche nuevo sobre la imagen japonesa original.

## Estado

En revisión. Traducción asistida por IA, pendiente de una partida completa y de revisión humana independiente. El parche se ha preparado para el juego japonés base, revisión 00. Se necesitan el juego y una copia de seguridad de las partidas.

En la versión 1.0.1 se probó el registro de «Eleven» en una partida nueva de Azahar 2126 y el cambio de nombre de un cronolino con las dos páginas del teclado. Con Eleven se comprobaron también los menús de combate en 2D y 3D. Se verificaron los dos archivos de descarga. La corrección está pendiente de confirmación en consola física.

### Pruebas de la versión 1.0

- Azahar 2126 en Linux con LayeredFS, desde una partida nueva. Se escribió José, se recorrió el inicio de la aventura y se completó el combate de los limos tras cambiar de 2D a 3D. Se comprobó el regreso al diálogo de Gema.
- Galópolis en una partida de prueba. Compra y equipamiento de un estoque, venta de una planta medicinal, guardado en la segunda ranura y recarga tras reiniciar. Se conservaron los 120 G y el arma. Cambio a 3D en la iglesia y consulta del mapa y de los atributos.
- Horense y Galeburgo con una copia de una partida de prueba anterior. Se probaron las dos páginas del teclado de cronolinos, la ficha de efectos, el Altar de los Orígenes y el aviso de zona sin mapa en 2D.
- Acceso dirigido a la secuencia final del tercer acto. Se comprobó el desplazamiento de los créditos y el regreso al juego tras los créditos. La retrospectiva conserva imágenes de las ediciones japonesas originales.
- Arranque de la imagen reconstruida sin mods. Se compararon el título y el teclado con la instalación de LayeredFS.
- Quedan pendientes una partida completa y una revisión humana independiente. Los ensayos de escenas avanzadas usaron copias locales de partidas preparadas.
- Sin pruebas en consola física ni de intercambio StreetPass entre consolas. No se ha comprobado la compatibilidad con actualizaciones u otros parches.
- Los nombres de las partidas antiguas se mantienen. En el mapa local, los rótulos situados en los bordes pueden verse parcialmente hasta desplazar la vista.

## Instalación

Elige uno de los dos métodos. Retira otros mods del juego antes de empezar.

### LayeredFS para Luma3DS y Azahar

Descarga el ZIP de LayeredFS y descomprímelo.

* **Luma3DS**. Copia la carpeta `luma` en la raíz de la tarjeta SD. Enciende la consola manteniendo SELECT y activa «Enable game patching». Guarda los ajustes. En `luma/titles/0004000000199200/` deben quedar `code.ips` y la carpeta `romfs`.
* **Azahar**. Abre la carpeta de mods del título desde el menú contextual del juego. Copia ahí `code.ips` y `romfs` desde la carpeta `luma/titles/0004000000199200/` del ZIP. Reinicia el juego.

Para desactivar la traducción, retira los archivos instalados. Conserva una copia de las partidas antes de cambiar de versión.

### XDELTA para la imagen descifrada

Descarga el archivo `.xdelta`. Comprueba la huella de tu imagen y aplica el parche con Delta Patcher o xdelta3. Elige un destino distinto del original.

```sh
xdelta3 -d -s original.3ds Dragon-Quest-XI-3DS-ES-v1.0.1.xdelta castellano.3ds
```

Usa la imagen resultante sin activar a la vez el mod de LayeredFS.

## Compatibilidad y huellas

Código de producto `CTR-P-BTZJ`, identificador `0004000000199200`. La imagen japonesa y el resultado ocupan 4.294.967.296 bytes cada una.

| Archivo | MD5 | SHA-256 |
|---|---|---|
| Imagen japonesa descifrada | 4a192f1a5f4f08ea04c72c6e7b8a452b | 0f04b51bc6dc145106fb7bc957fa41991cd02d89e0af2c8775db9d12a37a9b74 |
| Imagen con XDELTA | 3c0c3db305d74bb3d1065c41a65b3a82 | cea7e91d1d8c615d0ebe5956d2a712d83a9ca66690a4c31b42dadf5869513ff1 |
| ZIP LayeredFS | — | 96bb6e04036f7d0a5e9c4bcf4a2a48787b8cd3e855d239a263ae60b3fa5d49d8 |
| Parche XDELTA | e006e6fdbcb1237420c3497ae060ba26 | 7e02797f3417008080b07b46ba16ca41d798a20551804bed87a34f8ac006c445 |

## Partidas y conjuros

Conviene empezar una partida nueva. Los nombres ya guardados se conservan. Algunos nombres del grupo usan dos letras en una misma celda para caber en los seis espacios del original. Los códigos de resurrección y su teclado mantienen los signos japoneses necesarios para introducirlos.

## Cambios de la versión 1.0.1

- Se corrige una colisión con LayeredFS que afectaba a 23 posiciones del teclado de nombres, incluida la «l» de «Eleven».
- Se comprobaron los destinos de las 138 teclas y las 84 referencias a textos del ejecutable al simular las escrituras de Luma3DS v13.5. Los archivos de RomFS son idénticos a los de la versión 1.0.

## Cambios de la versión 1.0

- Historia, conversaciones del grupo, habitantes, libros, misiones y resúmenes de la aventura.
- Menús, combate, equipo, Forja Fantástica, mapas y contenido de Horense.
- Tipografía y teclado adaptados al castellano.

## Elementos que conservan el japonés

El teclado de los conjuros conserva los signos que acepta el juego original. Dos textos muestran contraseñas que se deben introducir tal como aparecen. En los créditos se mantienen las firmas y los nombres japoneses junto a su grafía latina, los logotipos y las imágenes de archivo de los juegos anteriores de la saga.

## Créditos

Proyecto de aficionados de johanderohan. Los derechos del juego y las marcas corresponden a sus respectivos titulares. Esta distribución solo contiene los parches y la documentación para aplicarlos a una copia propia. Las letras latinas se han adaptado de Noto Sans Medium, bajo la [licencia SIL Open Font License 1.1](https://github.com/notofonts/latin-greek-cyrillic/blob/main/OFL.txt).
