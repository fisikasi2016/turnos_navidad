# Turnos de Navidad

PWA local para una única persona organizadora. No necesita cuentas ni servidor de datos.

## Publicación en GitHub Pages
1. Descomprime el ZIP y abre la carpeta `turnos-navidad` en VS Code.
2. Crea un repositorio público vacío en GitHub, por ejemplo `turnos-navidad`.
3. En la terminal de VS Code, dentro de la carpeta, ejecuta (sustituye TU_USUARIO):

```sh
git init
git add .
git commit -m "Primera versión de Turnos de Navidad"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/turnos-navidad.git
git push -u origin main
```

4. En GitHub, Settings > Pages > Build and deployment > Deploy from a branch > main > / (root) > Save.
5. Abre `https://TU_USUARIO.github.io/turnos-navidad/` cuando GitHub publique el sitio. En Chrome/Edge usa el menú de instalación; en iPhone/iPad, Safari > Compartir > Añadir a pantalla de inicio.

## Uso
Familia > Asistencia > Turnos > Condicionantes > Generar > Cuadrante. Guarda una copia JSON en Copias. Nueva temporada copia nombres, reglas y tamaños, pero reinicia asistencia y asignaciones. Los datos no se envían a GitHub.

Excel: primera columna, primera hoja; encabezado Nombre opcional. Se admite CSV y texto. El lector/escritor XLSX se carga desde jsDelivr al usarlo por primera vez; requiere conexión inicial y luego puede quedar en caché. CSV funciona sin conexión. PDF se crea con Imprimir > Guardar como PDF. WhatsApp: copia el texto y pégalo en el grupo.

## Motor de reparto
Las restricciones obligatorias se verifican antes de mostrar una solución. Nunca se permite doble turno diario. Los objetivos por asistencia son flexibles y automáticos, sin límites individuales ni exenciones. Incluye únicamente a las personas que participan en el reparto. Al actualizar, los antiguos campos de mínimos, máximos y exención se eliminan; los nombres y demás datos se conservan. Una pareja obligatoria trabaja junta cada vez que cualquiera de las dos trabaja (incluye cierre transitivo de parejas). Una pareja incompatible puede asistir a la misma celebración, pero no al mismo turno. Las preferencias tienen penalización, no garantía. La búsqueda es heurística, aleatorizada y limitada en tiempo: no garantiza el óptimo global ni demuestra imposibilidad si agota el tiempo. Los bloqueos persisten hasta desmarcarlos; cambiar asistencia o reglas invalida el cuadrante, no los bloqueos. Para quitar bloqueos si no hay cuadrante, usa la opción de limpiar bloqueos en Generar. El histórico usa la proporción de tareas/días de temporadas anteriores por identificador estable.

## Privacidad y mantenimiento
Los datos residen en localStorage del navegador, no se sincronizan entre dispositivos. No publiques copias JSON en el repositorio. Al actualizar recursos cambia el identificador de caché en sw.js. Para probar localmente: `python -m http.server 8000` y visita http://localhost:8000. Abrir index.html directamente no habilita la instalación PWA.
