# Parche de traducción al castellano de *Shiro to kuro no densetsu (La Leyenda de la luz y la oscuridad) - Asuka* (MSX)
Traducción completa no oficial al castellano del juego *Shiro to kuro no densetsu: Asuka hen* (Soft Wing, 1987) de MSX, que salió en versión de cinta de casete y en una recopilación en disquete. En este caso se ha hecho a partir de la versión de disquete. Dicho juego es la tercera entrega de la saga y es un *Adventure Game*, tal como se definía en la época.

El repositorio **no incluye el juego**: solo el parche IPS que convierte el juego al idioma castellano, con instrucciones para aplicarlo. Se ha probado su funcionamiento en el emulador openMSX con un Sony HB-F500 (MSX2 japonés).

## Portadas
| | |
|---|---|
| ![Pantalla de título](capturas/cf_raw20190930-0010.webp) | ![Portada de la edición recopilatoria en formato disquete](capturas/shiro_soshu.png) |
| Portada del juego en la edición en cinta de casete | Portada de la edición recopilatoria en formato disquete |

## Capturas
| | |
|---|---|
| ![Pantalla de título](capturas/captura1.png) | ![Primera aparición de Hyakki](capturas/Hyakki.png) |
| Pantalla de título | Hyakki |
| ![Shiratori](capturas/Shiratori.png) | ![Belgarder](capturas/sagihime.png) |
| Shiratori | Sagihime |
| ![Shiratori](capturas/meguro.png) | ![Belgarder](capturas/murakami.png) |
| Meguro | Murakami |

## Qué necesitas

El juego correspondiente a la recopilación de la saga en formato DSK, exactamente este:

| | Valor |
| --- | --- |
| Nombre habitual | `Legend of White and Black Compilation- Asuka-Hen (1991)(Soft Studio WING).dsk` |
| Tamaño | 737 280 bytes |
| CRC32 | `50fd1ae3` |
| MD5 | `d7ce6d4fd5b6ee57f247df9a0e243be0` |
| SHA-1 | `88b62a8625ee574e6660d184165f4a2997a06b9a` |

El parche es [`releases/SKD_Asuka_ES_v1.0.ips`](releases/SKD_Asuka_ES_v1.0.ips), también disponible en la página de la release v1.0.

## Cómo aplicar el parche

Elige una de estas formas:


**Con Floating IPS o Lunar IPS** (Windows): «Apply Patch», elige el `.ips` y después el DSK en japonés. Trabaja sobre una copia, porque Lunar IPS modifica el fichero elegido.


El resultado debe ser este:

| | Valor |
| --- | --- |
| Tamaño | 737 280 bytes |
| CRC32 | `50715f6f` |
| MD5 | `a8520437acb361ad5d4839ceb4af3cff` |
| SHA-1 | `ffde5d783efb4213c67389dd62d3e96e30abf112` |

## Qué hay en el repositorio

- `releases/SKD_Asuka_ES_v1.0.ips`: el parche.
- `docs/`: solución, notas técnicas y otros datos.

**No se incluyen ni el disquete original ni el traducido.**

## Pruebas

Partida completa terminada por randamhajile en el ordenador MSX2 japonés Sony HB-F500 (emulador openMSX), aplicando la solución que se encuentra en el fichero de [solución](docs/solucion.pdf).

## Créditos

* **Juego original:** 白と黒の伝説 ～アスカ編～ (Shiro to kuro no densetsu: Hyakki), Soft Studio Wing, 1987.
* **Traducción inicial y corrección de bugs:** Claude.
* **Traducción final, revisión y edición:** randamhajile.
* **Imágenes de carátula:** Escaneos obtenidos con fines informativos y de preservación cultural a través de [Game Preservation Society (gamepres.org)](https://gamepres.org).
* **Licencia:** Este es un proyecto de traducción realizado por fans sin ánimo de lucro. No se distribuye ningún archivo original del juego; para aplicar el parche es necesario disponer de una copia legítima del mismo.
