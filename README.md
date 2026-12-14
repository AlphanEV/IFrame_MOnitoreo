# Iframe Monitoreo

Página web de una sola vista que muestra, en pantalla completa y en rotación automática, varios sistemas de monitoreo incrustados en `iframe`. Está pensada para una pantalla de sala de control que debe vigilar varios paneles sin intervención manual.

> **Versión de muestra.** Es una versión pública del proyecto que desarrollé durante mi servicio social. Las direcciones que aparecen son ejemplos locales; reemplázalas por las de tus propios paneles.

## Qué hace

- **Rota entre vistas.** Cambia automáticamente entre los paneles configurados (un mapa de estatus, un tablero de servidores y un radar) con una duración distinta para cada uno.
- **Cuenta regresiva** visible del tiempo que falta para el siguiente cambio.
- **Controles.** Un botón para pausar y reanudar la rotación e indicadores para saltar a una vista concreta.
- **Carga ligera.** Solo mantiene cargada la vista activa; las demás se descargan.

## Tecnologías

HTML5, CSS3 y JavaScript, en un solo archivo y sin dependencias.

## Cómo usarlo

1. Abre `index.html` y edita la lista de vistas en la configuración `CONFIG.views` (y los atributos `src` de los `iframe`):

```js
{ id: 'frameMapa', label: 'MAPA', duration: 60, url: 'http://localhost:3001/' }
```

2. Sírvelo con cualquier servidor estático, por ejemplo `python -m http.server 8080`, y abre `http://localhost:8080`.

Algunos sitios impiden mostrarse dentro de un `iframe` (cabeceras `X-Frame-Options` o `frame-ancestors`). Los paneles que quieras incrustar deben permitirlo.
