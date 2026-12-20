# RutaCerca

**Conectamos destinos, acercamos personas.**

Prototipo web responsive para una plataforma de transporte en zonas rurales y remotas. Incluye una página pública de presentación, demostraciones de los flujos de pasajero y transportista, selección de asientos, ticket de demostración y manifiesto de pasajeros.

## Estructura del proyecto

```text
RutaCerca/
├── index.html       # Página principal
├── styles.css       # Estilos de la aplicación
├── app.js           # Interacciones y lógica de demostración
├── README.md        # Este documento
└── assets/
    ├── logo.svg
    └── images/
        └── rutacerca-hero.png
```

## Ejecutar localmente

1. Descarga o clona este repositorio.
2. Abre `index.html` en un navegador moderno.
3. Para desarrollo local, también puedes usar la extensión Live Server de Visual Studio Code.

No requiere instalar dependencias para visualizar el prototipo.

## Publicar en GitHub Pages

1. Sube todos los archivos y carpetas del proyecto al repositorio.
2. En GitHub abre **Settings → Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**.
4. Selecciona la rama `main` y la carpeta `/ (root)` y guarda.

## Importante: alcance de esta versión

Esta entrega es un **prototipo frontend**. Los datos de demostración y el almacenamiento local del navegador no constituyen un servicio multiusuario. Antes de operar con pasajeros reales se debe implementar y probar, como mínimo:

- Backend y base de datos centralizada.
- Registro, inicio de sesión y control de permisos seguro.
- Integración real de pagos y comprobantes.
- GPS, geolocalización y notificaciones.
- Validaciones, protección de datos, seguridad y pruebas.

No introduzcas contraseñas, claves API ni secretos en el repositorio. Si el proyecto pasa a producción, utiliza variables de entorno y servicios backend seguros.

## Licencia

No se especifica una licencia de código abierto. Añade una licencia si deseas permitir legalmente la reutilización o distribución del proyecto.
