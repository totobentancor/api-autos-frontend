# Sistema de Automóviles

Aplicación web para consultar, agregar, modificar y eliminar autos, consumiendo una API REST externa con `fetch`.

Trabajo práctico de Programación III, Tecnicatura Universitaria en Programación (UTN Avellaneda).

## Qué se puede hacer

| Página | Función | Petición |
|---|---|---|
| `consulta.html` | Ver todos los autos ordenados por ID | `GET /autos` |
| `consulta.html` | Buscar un auto por ID | `GET /autos/:id` |
| `alta.html` | Agregar un auto | `POST /autos` |
| `modificar.html` | Cambiar marca, precio y color | `PUT /autos/:id` |
| `eliminar.html` | Eliminar con confirmación previa | `DELETE /autos/:id` |

## Tecnologías

HTML5, CSS3 y JavaScript (sin frameworks).

## Cómo ejecutarlo

1. Clonar el repositorio.
2. Abrir la carpeta en Visual Studio Code.
3. Abrir `index.html` con la extensión Live Server.

API utilizada: `https://api-autos-tgwd.onrender.com/autos`. Está en un servicio gratuito, así que la primera respuesta puede tardar unos segundos.

## Autor

Thomas Bentancor - [github.com/totobentancor](https://github.com/totobentancor)
