# Diagramas de Componentes

# Iteración 1

Diagrama de componentes para la iteración 1: arquitectura de alto nivel que especifica tanto los componentes de la aplicación móvíl `VinilosTSDCMobileApp` como los componentes del backend `VinilosTSDCBackend`.

<img width="1281" height="1081" alt="MISW4203 Equipo 2 - Diagrama de Componentes Iter 1 drawio" src="https://github.com/user-attachments/assets/bfe2b633-ff77-4dcb-bc22-d11b3ff115fb" />

Observaciones:
- La aplicación móvil sigue el patrón de arquitectura MVVM con 3 capas: vista, vista-modelo y modelo.
- La capa de vista de la aplicación móvil contiene la definición de las pantallas.
- La capa vista-modelo provee datos a la vista y permite manejar eventos en las pantallas, delegando la invocación de lógica de negocio a la capa de modelo.
- La capa de modelo de la aplicación móvil provee datos a la aplicación y se comunica con el backend llamando a su API.
- El backend expone una API para cada recurso como albumes, artistas y coleccionistas.
- El backend tiene un componente de base de datos y storage de archivos.