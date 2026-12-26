# Cambios

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/); las versiones siguen
[Versionado Semántico](https://semver.org/lang/es/).

## [1.9.1] - 2026-12-26

### Corregido
- El editor muestra las capturas en su resolución completa. Antes las reducía a unos 540 px de ancho y en tablets se
  veían pixeladas. La imagen guardada no cambia.
- El tilde abre el editor aunque haya quedado abierto, sin guardar, el de una sesión anterior. Antes ese editor se
  cerraba y no se veía ninguno.

## [1.9.0] - 2026-10-21

Primera versión pública.

### Captura
- Mosaico «Captura larga» en Ajustes rápidos que responde al toque, aunque Android no lo tenga entre los tres
  mosaicos de apps que mantiene conectados.
- Botones flotantes para cerrar, capturar y terminar, y tira de miniaturas con un botón para quitar cada captura.
- Hasta 20 capturas por sesión, sacadas con el servicio de accesibilidad. Aviso si una app bloquea las capturas.

### Unir capturas
- Editor con las capturas una debajo de la otra y una tijera en cada unión para recortar a mano, con deshacer.
- Auto: busca las uniones con la regla del unido automático de Screen Master (franja del 5 % y 98 % de parecido).
- Guardar como PNG en `Pictures/Screenshots` o compartir. El PNG se escribe fila por fila.

### Privacidad
- Sin permisos, sin Internet, sin publicidad y sin telemetría. El servicio de accesibilidad no lee el contenido de la
  pantalla.

[1.9.1]: ../../releases/tag/v1.9.1
[1.9.0]: ../../releases/tag/v1.9.0
