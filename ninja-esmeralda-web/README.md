# Ninja Esmeralda · Nexoria

Juegos de navegador de Ninja Esmeralda. Abre `index.html` (el portal) para elegir sendero.

**Versión 1 · 19 de noviembre de 2026**

| Página | Qué es |
|---|---|
| `index.html` | Portal con los cuatro senderos |
| `ninja-esmeralda.html` | Sendero 01 |
| `ninja-esmeralda-plataformas.html` | Sendero 02 · Plataformas |
| `ninja-esmeralda-duelo.html` | Sendero 03 · Duelo |
| `ninja-esmeralda-3d-crear-personaje.html` | Sendero 04 · Crear personaje (3D) y elegir mundo |
| `ninja-esmeralda-3d-mundo.html` | Sendero 04 · El mundo de Nexoria (3D) |

## Nexoria 3D, en resumen

- Mundo de bloques con biomas, cuevas, formaciones rocosas, océano, pirámides y jefes (Bandido Cactus, Rey Mono, Rey Dragón, Lord Umbra…).
- Mundos guardados: **Normal** o **Libre albedrío** (con las ventanas de prueba T, C y O). Se guardan solos en el navegador.
- **Cuentas Nexoria** propias (usuario y contraseña, sin servicios externos): cada cuenta tiene sus mundos y progresos. Para jugar en otro aparato, *Exportar cuenta* descarga un archivo `.nexoria` que allí se carga con *Importar cuenta*.
- Construcción en las seis caras de los bloques, cortadora de roca (tallado), antorchas, camas, cofres, barcas.
- Combate con paradas, escudo, arco cargado, habilidades de pergamino y la clase **mago** (cinco arquetipos).
- Huerto, pesca, frutales y mascotas (conejos y ovejas domesticados con fruta).
- Alquimia: cristal de arena, frascos de agua y lava, mesa de alquimista y seis pociones.
- Tutorial (8 misiones), mapa (**U**), logros (**J**) y ventana de controles (**F1**).
- Multijugador entre navegadores con códigos (WebRTC).

## Publicarlo en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `ninja-esmeralda`), público.
2. Sube **todos** estos archivos a la raíz del repositorio (*Add file → Upload files*), incluido `.nojekyll`.
3. En el repositorio: *Settings → Pages → Build and deployment → Source: Deploy from a branch*, rama `main`, carpeta `/ (root)` → *Save*.
4. En uno o dos minutos la web estará en `https://TU-USUARIO.github.io/ninja-esmeralda/`.

Para actualizar: vuelve a subir los archivos cambiados (mismo nombre) y GitHub Pages se actualiza solo.

Todo es HTML estático: no hace falta compilar nada. El mundo 3D carga Three.js desde un CDN.

**Nota:** las cuentas y los mundos se guardan en el navegador de cada aparato (por eso existe Exportar/Importar). El multijugador va con los códigos de conexión directa; la «Sala» solo existe en la página de Claude.
