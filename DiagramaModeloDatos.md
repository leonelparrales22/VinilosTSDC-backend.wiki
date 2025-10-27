# Diagrama de Modelo de Datos

# Iteración 1

Diagrama de modelo de datos para la iteración 1: contiene la entidades de datos y sus asociaciones que maneja la aplicación móvil `VinilosTSDCApp` y el backend `VinilosTSDCBackend`.

<img width="1362" height="761" alt="MISW4203 Equipo 2 - Diagramas Modelo Datos v1 0 drawio" src="https://github.com/user-attachments/assets/2ee95740-eae4-4660-a1c5-83051a2cfd11" />

Entidades principales

| Entidad | Descripción |
| ------- | ----------- |
| `Album` | Agrupación de canciones (tracks), producidas por varios autores (performers) y adquiridas por coleccionistas (collectors). |
| `Track` | Canción que hace parte de un album. |
| `Collector` | Usuario que colecciona y registra albumes en el sistema, también modifica el listado de canciones de los albumes. |
| `Comment` | Comentario realizado por un coleccionista sobre la calidad de un album calificando con un puntaje. |
| `Performer` | Autor de los albumes. |