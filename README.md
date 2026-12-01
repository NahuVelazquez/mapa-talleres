# Mapa de talleres culturales

Sitio web que reúne talleres, clases y espacios culturales de la zona en un catálogo de tarjetas conectado a un mapa interactivo.

**[Ver la demo en vivo](https://nahuvelazquez.github.io/mapa-talleres/mapa.html)**

> **Es un prototipo de front-end.** Fue hecho como maqueta para un trabajo práctico: los talleres, las direcciones y los teléfonos son datos de ejemplo cargados en el código, y no hay base de datos ni servidor. El formulario de carga de talleres y las pantallas de inicio de sesión y registro no guardan datos.

![Captura del mapa de talleres](docs/captura.png)

## Qué se puede hacer

- **Explorar el catálogo:** cada taller aparece en una tarjeta con su dirección y horario. Al tocarla se expande y muestra la foto, la descripción, el teléfono y las redes.
- **Ver dónde queda:** al tocar una tarjeta, el mapa vuela hasta el marcador del taller y abre su ventana con los datos.
- **Ir del mapa al catálogo:** al tocar un marcador, se resalta y expande su tarjeta en la lista.
- **Buscar:** el buscador filtra las tarjetas y los marcadores a medida que se escribe (por ejemplo, "guitarra").

## Tecnologías

HTML · CSS · JavaScript (sin frameworks) · [Leaflet](https://leafletjs.com) · OpenStreetMap · GitHub Pages

## Cómo ejecutarlo

Es un sitio estático: alcanza con abrir `mapa.html` en el navegador, o servir la carpeta con cualquier servidor local (por ejemplo, la extensión Live Server de VS Code).

## Equipo y mi parte

Trabajo práctico de **Ingeniería de Software (UNGS, abril de 2026)**, hecho en equipo de tres. El repositorio original es [d4v1dr4m0s-cpu/TP1-Ingenier-a-de-software](https://github.com/d4v1dr4m0s-cpu/TP1-Ingenier-a-de-software) y este es un fork.

Mis aportes fueron:
- El catálogo de talleres en tarjetas y su conexión con el filtro de búsqueda.
- El vínculo entre tarjetas y marcadores del mapa, en los dos sentidos, y la expansión de las tarjetas.
- El panel lateral de talleres y su maquetación con CSS.

Después del TP agregué las descripciones de los talleres, la imagen del centro cultural, una página de inicio que redirige al mapa y este README.
