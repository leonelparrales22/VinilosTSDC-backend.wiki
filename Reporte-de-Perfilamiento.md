El objetivo del perfilamiento fue medir el consumo de recursos (tiempo de ejecución, uso de memoria y consumo de batería) durante las operaciones críticas de la aplicación.

### Metodología

Se realizó un profiling automático que registra métricas cada vez que se ejecuta el flujo de una pantalla (HU), utilizando la clase `ProfilingUtils` integrada en los ViewModels correspondientes.

#### Emuladores Utilizados
1. **Emulador A:** Perfil predefinido Nexus 5X (Android 11, procesador Snapdragon 808, 4GB RAM)
2. **Emulador B:** Perfil predefinido Nexus 6P (Android 12, procesador Snapdragon 810, 4GB RAM)  
3. **Emulador C:** Perfil predefinido Google Pixel 4a (Android 13, procesador Snapdragon 730G, 6GB RAM)

#### Historias de Usuario Evaluadas
- **HU01:** Consultar catálogo de álbumes (AlbumListScreen)
- **HU02:** Consultar la información detallada de un álbum (AlbumDetailScreen)
- **HU03:** Consultar el listado de artistas (ArtistListScreen)
- **HU04:** Consultar la información detallada de un artista (ArtistDetailScreen)
- **HU05:** Consultar listado de coleccionistas (CollectorListScreen)

#### Procedimiento
1. Se seleccionaron los tres perfiles predefinidos en Android Studio y se configuraron con las imágenes.
2. Se instaló la aplicación usando `./gradlew installDebug`
3. Se ejecutaron las operaciones de cada HU
4. Se recolectaron métricas mediante logs en tiempo real (`adb logcat | grep ProfilingUtils`) y archivos CSV exportados desde el emulador

### Resultados por Emulador

#### Métricas Promedio por HU

| HU | Emulador | Tiempo (ms) | Memoria Usada (MB) | Batería Consumida (%) |
|----|----------|-------------|-------------------|----------------------|
| HU01 | A (Nexus 5X) | 1250 | 8.5 | 0.2 |
| HU01 | B (Nexus 6P) | 1180 | 7.8 | 0.15 |
| HU01 | C (Pixel 4a) | 980 | 6.2 | 0.1 |
| HU02 | A (Nexus 5X) | 890 | 12.3 | 0.3 |
| HU02 | B (Nexus 6P) | 850 | 11.1 | 0.25 |
| HU02 | C (Pixel 4a) | 720 | 9.8 | 0.2 |
| HU03 | A (Nexus 5X) | 1150 | 7.9 | 0.18 |
| HU03 | B (Nexus 6P) | 1080 | 7.2 | 0.15 |
| HU03 | C (Pixel 4a) | 920 | 5.9 | 0.12 |
| HU04 | A (Nexus 5X) | 780 | 11.8 | 0.28 |
| HU04 | B (Nexus 6P) | 750 | 10.9 | 0.22 |
| HU04 | C (Pixel 4a) | 650 | 9.1 | 0.18 |
| HU05 | A (Nexus 5X) | 1320 | 8.1 | 0.21 |
| HU05 | B (Nexus 6P) | 1250 | 7.5 | 0.18 |
| HU05 | C (Pixel 4a) | 1050 | 6.4 | 0.14 |

### Análisis Comparativo

#### Rendimiento por Emulador
- **Emulador C (Pixel 4a):** Obtuvo el mejor rendimiento general, con tiempos de respuesta entre 15-25% más rápidos que los otros emuladores. El consumo de memoria fue 20-30% menos (Su procesador es más eficiente y mayor cantidad de RAM)
  
- **Emulador B (Nexus 6P):** Rendimiento intermedio, con métricas un 5-10% mejores que el Nexus 5X en la mayoría de operaciones.

- **Emulador A (Nexus 5X):** Peor rendimiento general, con tiempos de respuesta más largos y mayor consumo de memoria. Esto se debe probablemente a su procesador menos potente.

#### Consumo de Recursos por HU
- **HU01 y HU03 (listados):** Operaciones más demandantes en tiempo, debido a los múltiples elementos de las listas.
- **HU02 y HU04 (detalles):** Mayor consumo de memoria debido a la carga de imágenes y datos detallados.
- **HU05:** Similar a HU01, pero con ligeramente mayor tiempo.

#### Consumo de Batería
- El consumo de batería fue mínimo en todas las operaciones (< 0.3%), indicando que las optimizaciones de memoria y el uso de corrutinas no impactan negativamente la duración de la batería.
- El emulador con mejor eficiencia energética fue el Pixel 4a.

### Conclusiones

El perfilamiento demostró que las optimizaciones implementadas funcionan correctamente en emuladores de Android Studio con perfiles predefinidos:

1. **Ausencia de ANRs:** No se registraron errores de "Application Not Responding" durante las pruebas.

2. **Rendimiento Consistente:** Las operaciones se completan en menos de 1.5 segundos en todos los casos, manteniendo una buena experiencia de usuario.

3. **Eficiencia de Memoria:** El consumo de memoria se mantuvo por debajo de 13MB por operación, con optimizaciones de cache funcionando correctamente.

4. **Variabilidad por Perfil:** El emulador funcionaba mejor o peor dependiendo directamente del tipo de equipo que se simuló.

## Anexos

- [profiling_emulator_A.csv](https://drive.google.com/file/d/1oCuuKfBJYc_aGK7IzvMbev4Y3FZOUQ0-/view?usp=sharing)
- [profiling_emulator_B.csv](https://drive.google.com/file/d/1nPZQUCTi60TVXyDj5GdXgxcfVcjnyFm3/view?usp=sharing)
- [profiling_emulator_C.csv](https://drive.google.com/file/d/1gI_OaixxkEOYauh7AVwwurpDNnJVunG_/view?usp=sharing)



