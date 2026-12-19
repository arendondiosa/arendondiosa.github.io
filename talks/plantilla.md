---
titulo: Cómo escribo mis charlas en *markdown*
fecha: 2026-12-18
evento: Plantilla de ejemplo
lugar: rendon.co
resumen: Una charla de muestra que enseña el formato. Cópiala, cámbiale el nombre y escribe la tuya.
etiquetas: [Markdown, Presentaciones, Web]
idioma: es
color: crema
borrador: true
datos:
  - 1 | archivo .md por charla: el artículo, los datos y las diapositivas viven juntos
  - 0 | pasos de compilación: GitHub Pages sirve el archivo tal cual
  - 16:9 | las diapositivas se ajustan a cualquier pantalla, del celular al proyector
enlaces:
  - Guía del formato | LEEME.md
---

Esta parte de arriba es el **artículo**: lo que la gente lee cuando entra a la charla desde la web. Aquí va el contexto, lo que no cupo en las diapositivas, los enlaces y las fuentes.

## Cómo está armado el *archivo*

1. Arriba, entre dos líneas `---`, van los datos de la charla: título, fecha, evento, lugar, resumen, etiquetas y la lista de **datos interesantes**.
2. Después viene este artículo, en markdown normal.
3. La línea `<!-- diapositivas -->` marca dónde empiezan las diapositivas. Cada diapositiva se separa con una línea `---`.

> Las notas para el presentador se escriben al final de cada diapositiva, después de `Notas:`. Solo se ven en la vista de presentador.

## Presentar desde la *web*

Abre la charla y pulsa **Presentar**. Se pone en pantalla completa y avanzas con las flechas, la barra espaciadora o un clicker. Con la tecla `S` se abre la vista de presentador en otra ventana, con tus notas, la siguiente diapositiva y un cronómetro. Las dos ventanas se mueven juntas.

<!-- diapositivas -->

<!-- .portada -->
# Cómo escribo mis charlas en *markdown*

Plantilla de ejemplo · rendon.co

![](../img/faces/presentacion.webp)

Notas: Esta es la portada. La clase `portada` le da el fondo crema y el título con contorno, igual que la página principal.

---

## Una charla = *un archivo*

- El artículo para leer
- Los datos interesantes
- Las diapositivas y sus notas

Notas: Todo vive en un solo archivo .md dentro de la carpeta charlas.

---

<!-- .pasos -->
## Los pasos para *publicar*

1. Copia `plantilla.md` con otro nombre
2. Escribe el contenido
3. Agrega el nombre a `charlas.json`
4. Sube los cambios

Notas: Con la clase `pasos`, cada punto aparece al avanzar. Sirve para no adelantar el chiste.

---

<!-- .dato .azul -->
# 0

pasos de compilación: GitHub Pages sirve el archivo tal cual

Notas: La clase `dato` pone un número gigante. Combínala con un color: azul, naranja, morado, rosa o crema.

---

## Una imagen y *texto*

Si una diapositiva tiene una imagen y texto, la imagen se acomoda sola a la derecha.

Así no hay que pensar en columnas.

![](../img/faces/idea.webp)

---

<!-- .oscura -->
## También hay *código*

```js
// avanza con →, espacio o un clicker
addEventListener('keydown', e => {
  if (e.key === 'ArrowRight') next();
});
```

Notas: La clase `oscura` usa el fondo ciruela de la banda de proyectos.

---

<!-- .cita .rosa -->
> La mejor diapositiva es la que se entiende en tres segundos.

una regla que intento cumplir

---

<!-- .centro .portada -->
# ¡*Gracias*!

@arendondiosa · rendon.co/talks

Notas: Cierra con tus redes para que la gente te encuentre.
