# AnimeDev 2.0

Aplicación Android que recomienda anime según las preferencias y el uso de cada persona, con trivias y fichas culturales.

| | |
|---|---|
| Trabajo de grado | AnimeDev: aplicación móvil para recomendación adaptativa de anime, trivias y fichas culturales |
| Autor | Daniel José Cuestas Parada |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y escuela | Universidad del Valle, sede Tuluá. Escuela de Ingeniería de Sistemas y Computación |
| Año | 2026 |
| Repositorios del trabajo | [C42-AnimeDev2.0](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev2.0) (aplicación Android), [C42-AnimeDev2.0_Backend](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev2.0_Backend) (API y recomendador), [C42-AnimeDev](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev) (primera versión de la aplicación) y [C42-AnimeDev_Backend](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev_Backend) (versión anterior de la API) |
| Repositorio original | [dancuest/AnimeDev2.0](https://github.com/dancuest/AnimeDev2.0) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C42-animedev-web/ |

## De qué trata

Plataformas como MyAnimeList o Crunchyroll ofrecen catálogos amplios y clasificaciones. Según el documento del trabajo (junio de 2026), no siempre unen la recomendación personalizada con contenido que ayude a entender el contexto de cada anime. El objetivo fue diseñar e implementar un prototipo móvil de recomendación adaptativa que integrara gestión de preferencias, consulta de información, búsqueda de anime, favoritos, trivias y fichas culturales sobre una arquitectura cliente-servidor.

Este repositorio contiene la aplicación. La lógica de recomendación está en [C42-AnimeDev2.0_Backend](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev2.0_Backend).

## Qué rama mirar

| Rama | Estado |
|---|---|
| `master` | Interfaz con datos de ejemplo, hasta febrero de 2026. No se conecta al servidor |
| `develop` | Versión completa, con cambios hasta agosto de 2026. Consume la API y maneja sesiones de usuario |

## Cómo funciona

| Pantalla | En `master` | Qué agrega `develop` |
|---|---|---|
| Acceso | No existe | Registro, inicio de sesión y recuperación de contraseña |
| Preferencias iniciales | Géneros y duración | Se guardan en el servidor |
| Home | Anime destacado y secciones por género | Datos de la API y búsqueda de anime |
| Detalle | Sinopsis, episodios y notas culturales | Datos de la API |
| Favoritos | Lista en memoria | Se registran como interacciones |
| Trivias | Tres niveles, con tres preguntas por nivel | Propuesta de preguntas, reportes y moderación |
| Ajustes y perfil | Datos de un usuario de ejemplo | Cuenta del usuario |

En `master`, el catálogo de ejemplo tiene seis títulos y vive en `FakeDataSource.kt`. Las preguntas de trivia se arman a partir de los datos de cada anime y de unas fichas culturales escritas en el código. Todo se pierde al cerrar la aplicación.

En `develop`, la aplicación usa la API por defecto y conserva los repositorios de ejemplo como alternativa; el interruptor es la constante `USE_REMOTE` de `AppContainer.kt`.

## Tecnologías

Kotlin 2.0.21, Jetpack Compose con Material 3, Navigation Compose, ViewModel y Coil. La rama `develop` añade Retrofit y OkHttp. La aplicación apunta a Android SDK 36, con mínimo SDK 24.

## Estructura del repositorio

El código está en `app/src/main/java/com/example/animedev20/ui/theme/`:

- `data/`: datos de ejemplo, contenedor de dependencias y repositorios. En `develop`, `data/remote/` define las llamadas a la API.
- `domain/`: modelos, interfaces y casos de uso.
- `feature/`: una carpeta por pantalla, con su vista y su ViewModel.
- `navigation/`: rutas y barra inferior.

## Cómo ejecutarlo

Los pasos salen de los archivos de Gradle y no se volvieron a probar. Hace falta Android Studio o un JDK con el SDK 36 de Android.

```bash
git switch develop        # versión completa; omitir para la interfaz de ejemplo
./gradlew assembleDebug
```

En `develop`, la dirección del servidor está en `data/remote/ApiConfig.kt`. Para usar un backend propio se cambia ese valor.

## Resultados

Las cifras son del documento del trabajo (junio de 2026).

- Veinte personas respondieron una encuesta de usabilidad de 13 preguntas, con escala de 1 a 5. El promedio general fue 4,48. La navegación obtuvo el valor más alto (4,65) y los mensajes de la aplicación, el más bajo (4,25).
- Con cinco perfiles sintéticos, el recomendador alcanzó una Precisión@5 promedio de 0,64. El detalle por perfil está en el repositorio del backend.

## Limitaciones

- La encuesta es exploratoria: la muestra no es representativa y no todos los participantes recorrieron todos los módulos.
- El prototipo se validó en un entorno controlado, sin pruebas de carga.
- Solo hay versión para Android. Las únicas pruebas automatizadas son las de la plantilla de Android Studio.

## Licencia

El repositorio no declara licencia.
