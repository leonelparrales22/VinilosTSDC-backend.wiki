# Inventario de Pruebas Sprint 2

## Aplicación Bajo Prueba

- Nombre App: VinilosTSDC
- Versión: v1.0.0

## Configuración del Ambiente

Las pruebas E2E de app móvil se ejecutaron en entorno local utilizando el Emulador de Android Studio con la siguiente configuración:

- Windows 11 - macOS Sequoia 15.7
- Android Studio 2025.x
- Device Emulator Android API 36.0 - Dispositivo físico Xiaomi Mi 9T

Para el backend se utilizó el repositorio [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils) sin modificaciones. El backend se levanta mediante docker-compose con el comando `docker-compose -f docker.compose.yml up`. La configuración del ambiente para el backend es la siguiente:

- Windows 11 - macOS Sequoia 15.7
- Docker Engine 28.x

## Escenarios de Prueba

### Funcionalidad HU03

Los siguientes son los escenarios de prueba E2E implementados con la API de Jetpack Compose Test para la [HU03](https://github.com/users/leonelparrales22/projects/2/views/1?filterQuery=HU03&pane=issue&itemId=132420502&issue=leonelparrales22%7CVinilosTSDC-backend%7C3) trabajada en el [Sprint 2](https://github.com/leonelparrales22/VinilosTSDC-backend/wiki/Sprint-2).

| ID | Descripción | Funcionalidad Asociada | Archivo de Pruebas |
| -- | ----------- | ---------------------- | ------------------ |
| HU03_TestCase1 | **Título**: Listado - Al abrir la pantalla hay un listado con 1 artista.<br><br>Dado que se abre la aplicación por primera vez<br>Cuando se abre la pantalla de listado de artistas<br>Se espera que el listado tenga 1 item. | HU03 | [`ArtistListScreenTest`](https://github.com/leonelparrales22/VinilosTSDC-backend/blob/feature/HU03-Tests/app/src/androidTest/java/com/example/vinilostsdc_frontend/ArtistListScreenTest.kt) |
| HU03_TestCase2 | **Título**: Filtrar items - Buscar el artista de nombre "Sol".<br><br>Dado que se encuentra en la pantalla de listado de artistas<br>Cuando se ingresa el término "Sol" en el campo de búsqueda<br>Se espera que el listado de artistas esté vacío. | HU03 | [`ArtistListScreenTest`](https://github.com/leonelparrales22/VinilosTSDC-backend/blob/feature/HU03-Tests/app/src/androidTest/java/com/example/vinilostsdc_frontend/ArtistListScreenTest.kt) |
| HU03_TestCase3 | **Título**: Filtrar items - Buscar artista de nombre "Blades".<br><br>Dado que se encuentra en la pantalla de listado de artistas<br>Cuando se ingresa el término "Blades" en el campo de búsqueda<br>Se espera que el listado tenga 1 item con ese término en el nombre del artista. | HU03 | [`ArtistListScreenTest`](https://github.com/leonelparrales22/VinilosTSDC-backend/blob/feature/HU03-Tests/app/src/androidTest/java/com/example/vinilostsdc_frontend/ArtistListScreenTest.kt) |
| HU03_TestCase4 | **Título**: Detalle - Abrir pantalla de detalle del artista al seleccionarlo.<br><br>Dado que se encuentra en la pantalla de listado de artistas con un item de nombre "Rubén Blades Bellido de Luna"<br>Cuando se hace click en este item<br>Se espera se abra la pantalla de detalle con el artista seleccionado. | HU03 | [`ArtistListScreenTest`](https://github.com/leonelparrales22/VinilosTSDC-backend/blob/feature/HU03-Tests/app/src/androidTest/java/com/example/vinilostsdc_frontend/ArtistListScreenTest.kt) |

**Evidencias de ejecución**

- [Video ejecución tests cases HU03](https://drive.google.com/file/d/1QpjGOzrG1sJ54raQLkalhbiYqZdccD5v/view?usp=sharing)
- [Screenshots ejecución test cases H03](https://drive.google.com/file/d/1G06CxU5FyMq5fQ6nYZ2OnUvPd-8pmcc1/view?usp=sharing)

<img width="910" height="175" alt="Consola Resultados Test Cases HU03" src="https://github.com/user-attachments/assets/9367a45d-7e59-4f42-9e03-9036957111e2" />

### Funcionalidad HU05

Los siguientes son los escenarios de prueba E2E implementados con la API de Jetpack Compose Test para la [HU05](https://github.com/users/leonelparrales22/projects/2/views/1?filterQuery=HU05&pane=issue&itemId=132420504&issue=leonelparrales22%7CVinilosTSDC-backend%7C5) trabajada en el [Sprint 2](https://github.com/leonelparrales22/VinilosTSDC-backend/wiki/Sprint-2).

| ID | Descripción | Funcionalidad Asociada | Archivo de Pruebas |
| -- | ----------- | ---------------------- | ------------------ |
| HU05_TestCase1 | **Título**: Test Case 1: Listado - Al abrir la pantalla hay un listado con 2 coleccionistas.<br><br>Dado que se abre la aplicación por primera vez<br>Cuando se abre la pantalla de listado de coleccionistas<br>Se espera que el listado tenga 2 items. | HU05 | [`CollectorListScreenTest`](https://github.com/leonelparrales22/VinilosTSDC-backend/blob/feature/HU05-Tests/app/src/androidTest/java/com/example/vinilostsdc_frontend/CollectorListScreenTest.kt) |
| HU05_TestCase2 | **Título**: Filtrar items - Buscar coleccionista de nombre "Monte".<br><br>Dado que se encuentra en la pantalla de listado de coleccionistas<br>Cuando se ingresa el término "Monte" en el campo de búsqueda<br>Se espera que el listado de coleccionistas esté vacío. | HU05 | [`CollectorListScreenTest`](https://github.com/leonelparrales22/VinilosTSDC-backend/blob/feature/HU05-Tests/app/src/androidTest/java/com/example/vinilostsdc_frontend/CollectorListScreenTest.kt) |
| HU05_TestCase3 | **Título**: Filtrar items - Buscar coleccionista de nombre "Bellon".<br><br>Dado que se encuentra en la pantalla de listado de coleccionistas<br>Cuando se ingresa el término "Bellon" en el campo de búsqueda<br>Se espera que el listado tenga 1 item con ese término en el nombre del coleccionista. | HU05 | [`CollectorListScreenTest`](https://github.com/leonelparrales22/VinilosTSDC-backend/blob/feature/HU05-Tests/app/src/androidTest/java/com/example/vinilostsdc_frontend/CollectorListScreenTest.kt) |

**Evidencias de ejecución**

- [Video ejecución tests cases HU05](https://drive.google.com/file/d/1kYpmKnK_VHPL8wbTAGTeil1pE4MG4fv4/view?usp=sharing)
- [Screenshots ejecución test cases H05](https://drive.google.com/file/d/1Nb6KPGEB_tiJRmQOM_ixTk6QbTnZA6M0/view?usp=sharing)

<img width="910" height="160" alt="Consola Resultados Test Cases HU05" src="https://github.com/user-attachments/assets/759085f1-c9af-4166-ace6-79cec172ea29" />