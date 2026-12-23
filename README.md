<p align="center"><img src="docs/icon.svg" alt="Icono de LitroLow" width="120"></p>

<h1 align="center">LitroLow</h1>

App Android nativa para encontrar la gasolina más barata de España con los precios oficiales del Ministerio. Compara miles de gasolineras, incluidas las low cost, muestra las cercanas en un mapa y avisa cuando un precio baja del máximo que elijas.

## Capturas

| Lista | Detalle | Mapa | Alertas | Más |
|-------|---------|------|---------|-----|
| <img src="docs/screenshots/lista.png" alt="Lista de gasolineras" width="170"> | <img src="docs/screenshots/detalle.png" alt="Ficha de una gasolinera" width="170"> | <img src="docs/screenshots/mapa.png" alt="Mapa con los precios" width="170"> | <img src="docs/screenshots/alertas.png" alt="Alertas de precio" width="170"> | <img src="docs/screenshots/mas.png" alt="Pestaña Más" width="170"> |

## Funcionalidades

- **Lista de gasolineras** con los precios de Gasolina 95, Gasolina 98, Diésel y Diésel Premium, y un distintivo con la inicial y el color de cada marca para reconocerla de un vistazo.
- **Ahorro en euros**: al buscar una localidad o provincia, la cabecera muestra la más barata de esa zona y lo que ahorras frente a su media, en euros por repostaje, según los litros que sueles echar (de 1 a 200, se cambian desde el icono del surtidor de la barra superior). Si eliges una marca, también la compara con la más barata de todas. Cada ficha indica lo que ahorras o pagas de más frente a la media de su provincia. Las calles con ese nombre en otra provincia aparecen en la lista, pero no se comparan.
- **Semáforo de precios**: verde, ámbar o rojo según lo barato que es cada precio en su zona, también en el mapa y en el detalle.
- **Acciones directas**: desde la lista puedes marcar una favorita o crear una alerta sin abrir la gasolinera.
- **Filtros** por marca (sacadas de los datos reales) y por combustible, con orden de menor a mayor precio.
- **Búsqueda** por localidad, dirección o marca, sin distinguir tildes ni mayúsculas, y con el artículo delante o detrás («las palmas»). La lista indica hace cuánto se actualizaron los precios.
- **Mapa con OpenStreetMap**: muestra las gasolineras a menos de 10 km con su precio sobre el mapa y destaca la más barata. Funciona con tu ubicación o escribiendo una dirección, así que el permiso de ubicación es opcional.
- **Historial de precios** de cada gasolinera en una gráfica.
- **Alertas de precio**: eliges gasolinera, combustible y precio máximo, y recibes una notificación cuando se cumple; al tocarla se abre esa gasolinera. Los precios se comprueban cada hora aproximadamente aunque la app esté cerrada. Cada alerta indica su precio actual y si está cumplida o cuánto le falta. Puedes tener varias alertas por gasolinera, editarlas y borrarlas; la app rechaza las repetidas y los precios superiores a 10 €, que suelen ser erratas.
- **Favoritas** guardadas en el móvil, que se quitan con un toque desde su propia lista.
- **Detalle** con dirección, horario, si está abierta ahora, precios y botón para abrir la ruta en la app de mapas.
- **Estados claros** de carga, error (sin internet o fallo de la API) y lista vacía. Si falla la red, se muestran los últimos datos guardados.
- **Tema oscuro por defecto** y tema claro a un toque; la elección se recuerda.
- **Pestaña Más** con la versión de la app, su creador, los enlaces a GitHub y a las actualizaciones, y las fuentes de los datos.

## Tecnologías

| Área | Tecnología |
|------|------------|
| Lenguaje | Kotlin, corrutinas y Flow |
| Interfaz | Jetpack Compose y Material 3 |
| Navegación | Navigation Compose |
| Red | Retrofit, OkHttp y Kotlinx Serialization |
| Base de datos | Room |
| Tareas en segundo plano | WorkManager |
| Mapa | osmdroid (OpenStreetMap, sin clave de API) |
| Gráficas | Vico |
| Arranque | API SplashScreen |
| Tests | JUnit y kotlinx-coroutines-test |

Requiere Android 8.0 (API 26) o superior y está compilada para la API 37. Solo funciona en vertical.

## Instalación

### Instalar la APK

1. Descarga la APK desde [Releases](https://github.com/peter1323/LitroLow/releases/latest):

   | Archivo | Para qué dispositivo |
   |---------|----------------------|
   | `universal` | Cualquiera. Es la opción recomendada si tienes dudas |
   | `arm64-v8a` | La mayoría de móviles actuales |
   | `armeabi-v7a` | Móviles antiguos de 32 bits |

2. Ábrela en el móvil y permite la instalación desde esa fuente si Android lo pide.

## Fuente de los datos

- **Precios:** [API REST de precios de carburantes](https://sedeaplicaciones.minetur.gob.es/ServiciosRESTCarburantes/PreciosCarburantes/EstacionesTerrestres/) del Ministerio, pública, gratuita y sin clave. Se actualiza cada media hora.
- **Mapas:** © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright).

Los nombres de las marcas son los que publica el Ministerio. LitroLow no tiene relación con el Ministerio ni con ninguna de estas marcas.

## Autoría

Copyright © 2026 peter1323. Todos los derechos reservados. No se permite copiar, modificar ni redistribuir esta app o su código sin permiso del autor; consulta el archivo [LICENSE](LICENSE).
