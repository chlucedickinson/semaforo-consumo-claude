# Semáforo de consumo para Claude

Un semáforo pequeño que flota en tu escritorio (Windows o Mac) y te avisa si estás gastando tu uso de Claude más rápido de lo que dura.

- 🟢 **Verde:** vas a buen ritmo.
- 🟡 **Ámbar:** vas algo adelantado (5–15 puntos por encima de lo esperado).
- 🔴 **Rojo:** frena; a este ritmo te quedarás sin uso antes del reinicio (más de 15 puntos por encima, o más del 90 %).

Compara el porcentaje gastado de la **sesión** (ventana de 5 h) y de la **semana** con el tiempo transcurrido de cada una, y enciende la peor de las dos luces. También pone un semáforo en miniatura en la bandeja del sistema (junto al reloj).

## Instalación

El semáforo es un **artefacto de Claude**: la ventana flotante y el icono de la bandeja solo funcionan instalándolo desde la **app de escritorio de Claude**. Si abres `index.html` directamente en el navegador solo verás el semáforo grande, sin flotar.

### Opción A: usar el artefacto publicado (recomendado)

1. Abre en la app de escritorio de Claude: https://claude.ai/artifact/Pd5W4Dew2r1erEDeCnrFGa
2. Pulsa **Instalar en el escritorio** y luego **Fijar en escritorio** (acepta los permisos de ventana flotante e icono en la bandeja).

Recibirás las actualizaciones automáticamente.

### Opción B: crear tu propia copia

1. Descarga `index.html` de este repositorio.
2. En la app de escritorio de Claude, pide: *«Crea un artefacto con este archivo index.html y declárale la capacidad `desktop`»* y adjunta el archivo.
3. Abre el artefacto e instálalo como en la opción A.

## Uso

- Copia tus porcentajes de **Configuración › Uso** en el formulario (la primera vez se abre solo).
- Para actualizarlos: **doble clic** en el semáforo, o **clic derecho** en su icono de la bandeja › *Actualizar datos*.
- Para moverlo: arrástralo desde el borde negro.
- ¿Te estorba? Clic derecho en el icono de la bandeja › *Ocultar semáforo flotante (solo bandeja)*.

Claude no ofrece una forma de leer el consumo automáticamente, así que los porcentajes se introducen a mano. El tiempo transcurrido se recalcula solo cada minuto, y la sesión vuelve a cero sola al reiniciarse. Tus datos se guardan solo en tu computadora.
