# OEE / KOSU Tracker — iPhone

Interfaz web progresiva (PWA) para capturar producción por hora y consultar OEE/KOSU desde iPhone.

## Incluye

- Registro de piezas buenas por bloque horario.
- Cálculo de meta, brecha, KOSU real y OEE.
- Indicadores acumulados y gráfico de actividad del turno.
- Historial de turnos guardados en el navegador.
- Gráficas de producción y OEE.
- Configuración de descansos y KOSU estándar.
- Exportación CSV.
- Tema claro/oscuro.
- Diseño adaptable a pantallas iPhone y opción de instalar como app.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub, por ejemplo `oee-kosu-iphone`.
2. Sube **todo el contenido** de esta carpeta a la raíz del repositorio.
3. En GitHub abre **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
6. Espera a que GitHub Pages publique el sitio. La URL tendrá el formato `https://TU-USUARIO.github.io/oee-kosu-iphone/`.

## Instalar en iPhone

1. Abre la URL publicada con Safari en el iPhone.
2. Pulsa **Compartir**.
3. Selecciona **Añadir a pantalla de inicio**.
4. Pulsa **Añadir**. Se abrirá en modo independiente, similar a una app.

## Desarrollo local

Puedes abrir `index.html` para una vista rápida. Para probar correctamente el service worker/PWA, usa un servidor local, por ejemplo:

```bash
python3 -m http.server 8000
```

Después abre `http://localhost:8000`.

## Datos y privacidad

La aplicación conserva configuración e historial en `localStorage` del navegador del dispositivo. No hay backend ni sincronización entre dispositivos. Si borras los datos del sitio o cambias de navegador/dispositivo, el historial local puede perderse. Exporta tus turnos a CSV periódicamente.

## Dependencias externas

La interfaz original usa Tailwind CSS, Chart.js y Google Fonts desde CDN; la primera carga requiere conexión a internet para descargar esos recursos.
