[English](../README.md) | [Русский](README.ru.md) | **Español** | [中文](README.zh.md) | [Deutsch](README.de.md)

# SubPass

**Rastreador de suscripciones y autonomía del saldo al estilo Apple Wallet: 100 % local, sin backend**

> Sabe para cuántos cargos alcanza tu saldo y cuándo recargarlo.

![React](https://img.shields.io/badge/React-18.3.1-61DAFB?logo=react&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4.16-06B6D4?logo=tailwindcss&logoColor=white)
![htm](https://img.shields.io/badge/htm-3.1.1-673AB8)
![Lucide](https://img.shields.io/badge/Lucide-0.469.0-F56565)
![Build](https://img.shields.io/badge/build-none-brightgreen)
![Data](https://img.shields.io/badge/data-100%25_local-blue)

Una aplicación web de una sola página para quienes pagan suscripciones con saldo prepago, como el de Apple ID. Sin servidor, sin cuenta y sin compilación.

## Funciones

- **Control del saldo de Apple ID.** Mira cuánto durará el dinero, qué cargo fallará primero y cuánto falta.
- **Varios monederos.** Apple ID, Google Play, tarjeta, PayPal, efectivo y otros, cada uno con su propia previsión. Al eliminar un monedero, sus suscripciones pasan a otro (de la misma moneda si es posible) y se puede deshacer; el único monedero no se puede eliminar. Debajo de la tarjeta abierta están los botones «Recargar y editar» y «Eliminar monedero». Los nombres estándar (Efectivo, Tarjeta bancaria, etc.) cambian con el idioma de la interfaz; los que escribas tú se mantienen.
- **Control deslizante «¿Y si…?».** Prueba una recarga antes de pagarla.
- **Suscripciones.** Ciclos de 30 días, 365 días y periodo de prueba; botones «Cobrado» y «Omitir» con opción de deshacer.
- **Análisis.** Gasto mensual y anual y el dinero a reservar para los próximos 30 días.
- **Recordatorios en el calendario.** Elige las suscripciones y exporta un archivo `.ics` para el Calendario de Apple o Google.
- **Servicios predefinidos.** Los servicios populares, como SoundCloud Go+, Apple TV+, Xbox Game Pass, PlayStation Plus, Discord Nitro y Microsoft 365, rellenan un precio aproximado en EE. UU. y el ciclo de cobro.
- **Icono en la pantalla de inicio.** Añade la página a la pantalla de inicio de iOS o Android y ábrela como una app. Vuelve a tocar la pestaña Monederos para regresar a la pila de tarjetas.
- **Tres monedas.** €, $ y ₽ con los tipos de cambio que tú indiques; los importes convertidos llevan «≈».
- **Cinco idiomas.** Inglés, ruso, español, chino simplificado y alemán, detectados según el navegador.
- **Temas claro y oscuro**, diseñado primero para móvil desde 320 px.

## Privacidad

- Tus datos se guardan solo en el `localStorage` del navegador. No hay servidor ni analítica.
- Una política de seguridad de contenido (`connect-src 'none'`) impide que la página haga peticiones de red con tus datos.
- Internet solo hace falta para cargar las bibliotecas desde una CDN (unpkg.com y cdn.tailwindcss.com).
- La app no se conecta con Apple ni con ningún servicio de pago: los saldos los introduces tú.
- Si borras los datos del sitio se pierde todo, así que exporta de vez en cuando una copia JSON desde Ajustes.

## Cómo empezar

Descarga o clona el repositorio y abre `index.html` en un navegador moderno. Nada más.

Si prefieres un servidor local:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Después abre <http://localhost:8000>.

Para probar primero, pulsa **Cargar datos de ejemplo** en la pantalla vacía de Monederos.

## Estructura del proyecto

| | |
|---|---|
| `index.html` | toda la aplicación |
| `CLAUDE.md` | normas para trabajar en el código (en ruso) |
| `docs/` | documentación traducida |
