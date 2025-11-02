# Inventario de Pruebas Sprint 1

## Aplicación Bajo Prueba

- Nombre App: VinilosTSDC
- Versión: v1.0.0

## Configuración del Ambiente

Las pruebas E2E de app móvil se ejecutaron en entorno local utilizando el Emulador de Android Studio con la siguiente configuración:

- Windows 11
- Android Studio 2025.x
- Device Emulator Android API 36.0

Para el backend se utilizó el repositorio [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils) sin modificaciones. El backend se levanta mediante docker-compose con el comando `docker-compose -f docker.compose.yml up`. La configuración del ambiente para el backend es la siguiente:

- Windows 11
- Docker Engine 28.x

## Escenarios de Prueba

### Funcionalidad HU01

Los siguientes son los escenarios de prueba E2E implementados con la API de Jetpack Compose Test para la [HU01](https://github.com/users/leonelparrales22/projects/2/views/1?filterQuery=HU01&pane=issue&itemId=132420500&issue=leonelparrales22%7CVinilosTSDC-backend%7C1) trabajada en el [Sprint 1](https://github.com/leonelparrales22/VinilosTSDC-backend/wiki/Sprint-1).

| ID | Descripción | Funcionalidad Asociada | Archivo de Pruebas |
| -- | ----------- | ---------------------- | ------------------ |
| HU01_TestCase1 | **Título**: Inicio - Al abrir la pantalla hay un listado con 4 álbumes.<br><br>Dado que se abre la aplicación por primera vez<br>Cuando se abre la pantalla de listado de álbumes<br>Se espera que el listado tenga 4 items. | HU01 | [`AlbumListScreenTest`](https://github.com/leonelparrales22/VinilosTSDC-backend/blob/develop/app/src/androidTest/java/com/example/vinilostsdc_frontend/AlbumListScreenTest.kt)
| HU01_TestCase2 | **Título**: Filtrar items - Buscar el álbum de nombre "at".<br><br>Dado que se encuentra en la pantalla de listado de álbumes<br>Cuando se ingresa el término "at" en el campo de búsqueda<br>Se espera que el listado tenga 2 items con ese término en el nombre del álbum. | HU01 | [`AlbumListScreenTest`](https://github.com/leonelparrales22/VinilosTSDC-backend/blob/develop/app/src/androidTest/java/com/example/vinilostsdc_frontend/AlbumListScreenTest.kt)
| HU01_TestCase3 | **Título**: Filtrar items - Buscar el álbum de nombre "Destiny".<br><br>Dado que se encuentra en la pantalla de listado de álbumes<br>Cuando se ingresa el término "Destiny" en el campo de búsqueda<br>Se espera que el listado de álbumes esté vacío. | HU01 | [`AlbumListScreenTest`](https://github.com/leonelparrales22/VinilosTSDC-backend/blob/develop/app/src/androidTest/java/com/example/vinilostsdc_frontend/AlbumListScreenTest.kt)
| HU01_TestCase4 | **Título**: Filtrar items - Buscar el álbum de nombre "América".<br><br>Dado que se encuentra en la pantalla de listado de álbumes<br>Cuando se ingresa el término "América" en el campo de búsqueda y se hace click en el botón buscar<br>Se espera que el listado tenga 1 item con ese término en el nombre del álbum. | HU01 | [`AlbumListScreenTest`](https://github.com/leonelparrales22/VinilosTSDC-backend/blob/develop/app/src/androidTest/java/com/example/vinilostsdc_frontend/AlbumListScreenTest.kt)
| HU01_TestCase5 | **Título**: Abrir pantalla de detalle de un álbum al dar click en el listado.<br><br>Dado que se encuentra en la pantalla de listado de álbumes con un item de nombre "Buscando América"<br>Cuando se hace click en este item<br>Se espera se abra la pantalla de detalle con el álbum "Buscando América". | HU01 | [`AlbumListScreenTest`](https://github.com/leonelparrales22/VinilosTSDC-backend/blob/develop/app/src/androidTest/java/com/example/vinilostsdc_frontend/AlbumListScreenTest.kt)

**Evidencias de ejecución**

- [Video ejecución tests cases HU01](https://drive.google.com/file/d/1f1hfPrFAsb_Bmd0yF5CL5dYHUrDiCV-3/view?usp=sharing)
- [Screenshots ejecución test cases H01](https://drive.google.com/file/d/11n4fcRrDN5IhI4Ie-RyTHd8jZxGXK-aq/view?usp=sharing)

<img width="914" height="145" alt="Consola Resultados Test Cases HU01" src="https://github.com/user-attachments/assets/815961ad-0a38-4bf5-9686-ea8332a634c4" />

### Funcionalidad HU02

Los siguientes son los escenarios de prueba E2E implementados con la API de Jetpack Compose Test para la [HU02](https://github.com/users/leonelparrales22/projects/2/views/1?filterQuery=HU02&pane=issue&itemId=132420501&issue=leonelparrales22%7CVinilosTSDC-backend%7C2) trabajada en el [Sprint 1](https://github.com/leonelparrales22/VinilosTSDC-backend/wiki/Sprint-1).

