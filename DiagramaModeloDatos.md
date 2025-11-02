# Diagrama de Modelo de Datos

# Iteración 1

Diagrama de modelo de datos para la iteración 1: contiene la entidades de datos y sus asociaciones que maneja la aplicación móvil `VinilosTSDCApp` y el backend `VinilosTSDCBackend`.

<img width="1601" height="761" alt="MISW4203 Equipo 2 - Diagrama de Modelo Datos Iter 1 drawio" src="https://github.com/user-attachments/assets/a5b2c424-b9fd-4517-86d1-2bd02c17e955" />

Entidades principales

| Entidad | Descripción |
| ------- | ----------- |
| `Album` | Agrupación de canciones (tracks), producidas por varios autores (performers) y adquiridas por coleccionistas (collectors). |
| `Track` | Canción que hace parte de un album. |
| `Collector` | Usuario que colecciona y registra albumes en el sistema, también modifica el listado de canciones de los albumes. |
| `Comment` | Comentario realizado por un coleccionista sobre la calidad de un album calificando con un puntaje. |
| `Performer` | Autor de los albumes, puede ser un solista (musician) o una banda (band). |