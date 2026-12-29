# papelitos

[Read in English](README.md)

Post-its digitales para escribir tu tesis: un color por paper, una idea por papelito, ordenados en una pared hasta que cuenten una historia.

**[Probalo ahora en tu navegador](https://florvela.github.io/papelitos/)**: sin instalar nada y sin cuenta.

![La pared de papelitos: notas de colores ordenadas en secciones](docs/wall.png)

## Cómo usarlo

Entrá a [florvela.github.io/papelitos](https://florvela.github.io/papelitos/) y empezá. Ahí también tus papers y notas quedan en tu navegador.

O bajate tu propia copia, que funciona sin internet:

1. Entrá a [github.com/florvela/papelitos](https://github.com/florvela/papelitos), hacé clic en **Code** y después en **Download ZIP**.
2. Descomprimí el archivo.
3. Hacé doble clic en `index.html`.

Se abre en tu navegador. No hay que instalar nada ni crear una cuenta.

## El método

Yo hacía esto a mano cuando estaba escribiendo: leía un paper, resaltaba lo interesante, lo pasaba a post-its y los movía en una pizarra hasta que la historia cerraba. Después escribir era mucho más fácil. Esto es lo mismo, pero digital.

1. **Dale un color a cada paper.** Rosa para uno, celeste para otro, amarillo para el siguiente.
2. **Leé y anotá una idea por papelito.** Con tus palabras o con la cita textual, y marcá de qué párrafo salió.
3. **Ordenalos en la pared.** Agrupalos en secciones y movelos hasta que cuenten una historia.
4. **Escribí mirando la pared.** La podés leer como borrador, con cada cita ya al lado de su idea.

## Qué hace

- Leés tus PDFs ahí mismo. Soltás uno, subrayás una frase y el papelito se crea solo: con el color de ese paper y el número de página. Desde el papelito podés volver a esa parte del PDF.
- Cada paper es un taco de post-its de su color. Hacés clic en el taco y sacás uno nuevo. Tus ideas propias van en papelitos blancos.
- Las ideas y las citas se ven distintas (manuscrita para tus palabras, con serifa y comillas para las del autor), así no copiás a nadie sin querer.
- Cada papelito guarda su paper, de dónde salió (párrafo o página) y, si querés, un comentario privado.
- Los papelitos nuevos caen en una bandeja de sueltos. Los arrastrás a una sección cuando sabés dónde van. También funciona con el dedo y con el teclado.
- La vista de borrador muestra la pared como un documento, con citas y lista de referencias. Podés copiar el texto, bajarlo en Markdown o imprimirlo como PDF.
- Deshacer, para cuando movés o borrás algo que no querías.
- En español y en inglés.

## Dónde quedan tus datos

En este navegador, en esta computadora (`localStorage` para las notas, IndexedDB para los PDFs). No se manda nada a ningún lado.

Eso también quiere decir que **si borrás los datos del navegador, se borran tus notas.** Guardá copias de seguridad seguido (menú, **Guardar respaldo**). Para pasarte a otra computadora o a otro navegador, llevate ese archivo y abrilo allá con **Abrir respaldo**. La versión online y la copia descargada guardan notas por separado, así que para pasar de una a otra también usá un respaldo. El respaldo guarda tus notas, tus subrayados y tus PDFs en un solo archivo `.papelitos`, así que puede ser pesado. **Guardar respaldo sin PDFs** hace uno liviano; en ese caso la app te pide cada paper cuando querés seguir leyendo.

## Preguntas frecuentes

**¿Lee PDFs?**
Sí, siempre que se pueda seleccionar el texto. Los escaneados se abren, pero no tienen texto para subrayar. La página se completa sola; el número de párrafo lo ponés vos.

**¿Se lleva con Zotero?**
Lo complementa. Dejá tu biblioteca en Zotero y usá papelitos para pensar y ordenar las ideas. Por ahora no importa nada desde ahí.

**¿Necesito internet?**
Solo para abrir la versión online o para descargar tu copia. La copia descargada funciona sin internet.

**¿Se sincroniza entre dispositivos?**
No. Usá la copia de seguridad.

**¿Me escribe la tesis?**
No. Te ayuda a ver el orden de tu argumento. Escribir te sigue tocando a vos.

**¿En qué navegadores anda?**
Está probado en Chrome. Está pensado para andar también en las versiones actuales de Safari, Firefox y Edge; si algo falla ahí, abrí un issue.

## Contribuir

Los issues y pull requests son bienvenidos, sobre todo si contás dónde te trabó el método o la app. Toda la app es un solo `index.html` con CSS y JavaScript adentro: sin nada que instalar ni paso de build. El único código de terceros es [PDF.js](https://mozilla.github.io/pdf.js/), incluido al final del archivo. Lo editás, recargás la página y listo. La idea es que siga así.

## Licencia

[MIT](LICENSE). PDF.js es de Mozilla, con [licencia Apache 2.0](licenses/PDFJS-LICENSE.txt).
