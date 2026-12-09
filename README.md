# Revistas Científicas UTEQ

Aplicación Android nativa (Kotlin + XML) que consulta las revistas científicas de la Universidad Técnica Estatal de Quevedo a través de sus servicios REST.

## Funcionamiento

1. **Revistas** (`RevistasActivity`): consume `journals.php` y muestra portada, sigla, nombre y descripción.
2. **Ediciones** (`IssuesActivity`): recibe el `journal_id` de la revista pulsada por `Intent` y consulta `issues.php?j_id=`.
3. **Artículos** (`PubsActivity`): recibe el `issue_id` de la edición pulsada y consulta `pubs.php?i_id=`. Cada artículo muestra sección, autores, fecha y DOI; al tocarlo se ve el resumen, el botón **HTML** abre la galerada en un `WebView` y el botón **PDF** la descarga con `DownloadManager`.

No hay identificadores fijos: los IDs salen siempre del elemento que el usuario toca.

## Estructura

| Modelo | Plantilla | Adaptador | Activity |
|---|---|---|---|
| `Revista.kt` | `item_revista.xml` | `RevistaAdapter.kt` | `RevistasActivity.kt` |
| `Issue.kt` | `item_issue.xml` | `IssueAdapter.kt` | `IssuesActivity.kt` |
| `Publicacion.kt` | `item_pub.xml` | `PublicacionAdapter.kt` | `PubsActivity.kt` |

Compartidos: `Api.kt` (cola única de Volley y mensajes de error), `Pantalla.kt` (configura `activity_lista.xml` y el RecyclerView), `Enlaces.kt` (valida dominio HTTPS y descarga PDF) y `HtmlActivity.kt`.

## Librerías

Volley 1.2.1, Glide 4.16.0, RecyclerView 1.4.0, Material Components 1.12.0.

## Manejo de errores

La línea de estado muestra "Cargando…", la cantidad de resultados, "Sin resultados" o el error (tiempo agotado, sin conexión, 401/403, error del servidor, JSON inválido). Tocándola se vuelve a consultar.

Autor: Emerson Jahir Guerrero Olaya · Sistemas Móviles y Ubicuos · UTEQ

## Capturas

| Revistas | Ediciones | Artículos |
|---|---|---|
| <img src="01_revistas.jpg" width="220"> | <img src="02_ediciones.jpg" width="220"> | <img src="03_articulos.jpg" width="220"> |

| Resumen del artículo | Vista HTML |
|---|---|
| <img src="04_resumen.jpg" width="220"> | <img src="05_html.jpg" width="220"> |
