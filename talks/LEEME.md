# Charlas

Cada charla es un archivo `talks/<nombre>.md`. Para publicarla, agrega `<nombre>` a `charlas.json`.
La página `talks/` las lista y `talks/?c=<nombre>` muestra una.

## Formato

```markdown
---
titulo: Título de la *charla*       # lo que va entre *asteriscos* sale en letra manuscrita
fecha: 2026-12-18
evento: Nombre del evento
lugar: Ciudad
resumen: Una o dos frases para la tarjeta y para buscadores.
etiquetas: [IA, Web]
idioma: es                          # es | en (opcional)
color: azul                         # crema | azul | naranja | morado | rosa | lila | #hex
borrador: true                      # se oculta de la lista en rendon.co (se ve con ?borradores)
datos:                              # "Datos interesantes": número | texto
  - 73% | de algo sorprendente
  - 3x | más rápido que antes
enlaces:                            # texto | url
  - Video | https://youtube.com/...
  - Repositorio | https://github.com/arendondiosa/...
---

Artículo en markdown: lo que se lee en la web.

<!-- diapositivas -->

<!-- .portada -->
# Primera diapositiva

---

## Segunda diapositiva

- punto
- punto

Notas: esto solo se ve en la vista de presentador.
```

Si no pones `<!-- diapositivas -->`, todo el cuerpo se toma como diapositivas.

## Clases de diapositiva

Se ponen con un comentario dentro de la diapositiva, y se pueden combinar: `<!-- .dato .azul -->`

| Clase | Qué hace |
|---|---|
| `portada` | fondo crema con puntos y título con contorno |
| `oscura` | fondo ciruela |
| `crema` `azul` `naranja` `morado` `rosa` | fondo pastel |
| `centro` | todo centrado |
| `dato` | número gigante + texto |
| `cita` | cita grande (usa `>`) |
| `pasos` | los puntos de la lista aparecen uno por uno |
| `grande` | la imagen ocupa toda la diapositiva |

Una imagen junto a texto se acomoda sola a la derecha. Las imágenes de cada charla pueden ir en `talks/img/`.

## Presentar

Botón **Presentar** (o tecla `F`) abre la pantalla completa.

| Tecla | Acción |
|---|---|
| `→` `espacio` `PgDn` `Enter` | siguiente (los clickers usan PgDn/PgUp) |
| `←` `PgUp` | anterior |
| `Inicio` / `Fin` | primera / última |
| `O` | ver todas |
| `S` | vista de presentador (otra ventana, con notas, siguiente y cronómetro) |
| `B` | pantalla negra |
| `Esc` | salir |
| `?` | ayuda |

En el celular se avanza tocando o deslizando. El enlace `talks/?c=<nombre>&presentar#5` abre directo en la diapositiva 5.

## Probar en local

Desde la raíz del sitio: `python3 -m http.server 8000` y abre http://localhost:8000/talks/
(en local se ven también los borradores).
