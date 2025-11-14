## 1. Optimización de Hilos y Co-rutinas para Prevenir ANRs

### Contexto

Los ANRs (Application Not Responding) son errores críticos en aplicaciones Android que ocurren cuando el hilo principal se bloquea por más de 5 segundos. Esto degrada la experiencia del usuario y puede llevar a la terminación forzada de la aplicación.

### Microoptimizaciones Realizadas

#### 1.1 Actualización de Repositorios para Usar `Dispatchers.IO`

**Archivos modificados:**
- `AlbumRepository.kt`
- `ArtistRepository.kt` 
- `CollectorRepository.kt`

**Cambios implementados:**

```kotlin
// Antes (potencial bloqueante)
val response = apiService.getAlbums()

// Después (ejecutado en hilo de fondo)
val response = withContext(Dispatchers.IO) {
    apiService.getAlbums()
}
```

**Detalles:**
- Se agregaron las importaciones necesarias: `import kotlinx.coroutines.Dispatchers` y `import kotlinx.coroutines.withContext`
- Se envolvieron todas las llamadas a la API REST (`apiService.getAlbums()`, `apiService.getArtists()`, resto de APIs) con `withContext(Dispatchers.IO)`
- Garantiza que las operaciones de red se ejecuten en el pool de hilos de E/S optimizado de Kotlin Coroutines

#### 1.2 Corrección de Iconos Deprecated

**Archivos modificados:**
- `AlbumDetailScreen.kt`
- `AlbumListScreen.kt`
- `ArtistDetailScreen.kt`
- `ArtistListScreen.kt`
- `CollectorListScreen.kt`

**Cambios implementados:**

```kotlin
// Antes (deprecated)
import androidx.compose.material.icons.filled.ArrowBack
Icons.Default.ArrowBack

// Después (actualizado)
import androidx.compose.material.icons.automirrored.filled.ArrowBack
Icons.AutoMirrored.Filled.ArrowBack
```

**Razón:** Los iconos deprecated pueden causar inconsistencias visuales y warnings en el compilador.

### Beneficios

- **Prevención de ANRs:** Las operaciones de red ya no bloquean el hilo principal
- **Mejor responsividad:** La UI permanece interactiva durante cargas de datos
- **Gestión automática de contexto:** Las co-rutinas manejan el cambio entre hilos de E/S y UI de forma transparente

---

## 2. Reducción del Consumo de Memoria

### Contexto

El consumo excesivo de memoria es un problema común en aplicaciones móviles, especialmente en dispositivos de gama baja.

### Microoptimizaciones Realizadas

#### 2.1 Agregación de Anotaciones @Immutable a Modelos de Datos

**Archivos modificados:**
- `Album.kt`
- `Track.kt`
- `Artist.kt`
- `Collector.kt`

**Cambios implementados:**

```kotlin
import androidx.compose.runtime.Immutable

@Immutable
data class Album(
    val id: Int,
    val name: String,
    // ... otros campos
)
```

**Beneficio:** Compose puede saltar recomposiciones innecesarias cuando los datos no han cambiado, reduciendo allocations de memoria.

#### 2.2 Optimización de Carga de Imágenes

**Archivos modificados:**
- `AlbumDetailScreen.kt`
- `ArtistDetailScreen.kt`

**Cambios implementados:**

```kotlin
val imageLoader = remember {
    ImageLoader.Builder(context)
        .memoryCachePolicy(CachePolicy.DISABLED)  // Deshabilitar cache de memoria
        .diskCachePolicy(CachePolicy.ENABLED)     // Mantener cache de disco
        .build()
}
```

**Razonamiento:** En pantallas de detalle, las imágenes se cargan una vez. Mantenerlas en memoria cache es innecesario y consume heap.

### Beneficios

- **Reducción de allocations:** Menos objetos creados durante updates de UI
- **Liberación de memoria:** Imágenes no permanecen en cache de memoria
- **Mantenimiento de rendimiento:** Cache de disco preserva velocidad para cargas repetidas
- **Compatibilidad con dispositivos de baja gama:** Mejor experiencia en hardware limitado

---

## Verificación

### Compilación Exitosa
- El proyecto compila sin errores usando `./gradlew build`
- Lint ejecuta limpiamente sin nuevos issues
- Todas las dependencias se resuelven correctamente
