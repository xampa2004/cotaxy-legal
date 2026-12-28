# Publicar Cota XY en Google Play · guía

## 1. Firestore: reglas y aprobación manual

1. Abre la consola de Firebase del proyecto de Cota XY → **Firestore Database → Reglas**.
2. Pega el contenido de `docs/firestore.rules` y pulsa **Publicar**.
   - `allowed_users/{correo}`: cada usuario solo puede leer y borrar su propio permiso; el administrador crea los permisos desde la consola.
   - `access_requests/{correo}`: cuando alguien entra sin permiso, la app crea una solicitud con estado `pending`. El administrador la revisa en la consola.
3. Para aprobar a alguien:
   - Ve a **Firestore Database → Datos → access_requests**, localiza la solicitud (ID = correo en minúsculas).
   - Crea en **allowed_users** un documento con ese mismo ID (correo en minúsculas) y un campo cualquiera, por ejemplo `activo: true`.
   - Opcional: borra la solicitud de `access_requests`.
   - Avisa a la persona para que vuelva a pulsar «Continuar con Google».
4. La app no pide conexión a Firestore para usar funciones offline; solo para entrar, revalidar y solicitar acceso.

## 2. Páginas legales y URL para Google Play

Sube la carpeta `docs/` a un repositorio público de GitHub y activa **GitHub Pages**
(Settings → Pages → Deploy from a branch: `main` / carpeta `/docs`).

Las URL quedarán así (sustituye USUARIO y REPO):

- Política de privacidad: `https://USUARIO.github.io/REPO/privacidad.html`
- Términos: `https://USUARIO.github.io/REPO/terminos.html`
- Aviso legal: `https://USUARIO.github.io/REPO/aviso-legal.html`
- Eliminar cuenta: `https://USUARIO.github.io/REPO/eliminar-cuenta.html`
- Índice: `https://USUARIO.github.io/REPO/`

En Play Console:
- **Política de privacidad**: URL de `privacidad.html`.
- **Eliminación de cuenta**: URL de `eliminar-cuenta.html` (y marca que también se puede desde la app).
- Rellena **Seguridad de los datos** con lo que sale del móvil: correo e identificador de usuario (Firebase) y ubicación (servicios de previsión, mapas y rutas). La ficha de emergencia, el perfil de calorías y las fotos que solo están en el móvil no cuentan como datos recogidos.
- **Acceso a la aplicación**: da al revisor una cuenta de Google ya autorizada en `allowed_users`, con instrucciones.
- Declara también **apps de salud** y los **servicios en primer plano** (descripción y vídeo de demostración).
- Vale cualquier alojamiento de páginas (GitHub Pages, Cloudflare Pages o Netlify). Sube **solo** las páginas: nunca `keystore/`, `keystore.properties` ni `google-services.json` a un repositorio público.

## 3. Ficha de Google Play (borrador)

- **Nombre**: Cota XY
- **Descripción corta (80 car.)**: Rutas de montaña, GPS, mapas offline y vídeos. Sin anuncios.
- **Descripción larga**: prepárala resaltando: rutas GPX/TCX/KML/FIT, mapas offline por zona, grabación GPS, estadísticas, avisos AEMET, previsión Open-Meteo, retos, cronología de Google Maps, vídeo, tarjeta resumen, buscador de rutas, identificación de cimas, mapa de lo recorrido, cómo llegar, convocatoria de grupo, gestor de espacio, ficha de emergencia y SOS (menciona solo lo que ya esté en la versión que subas). Aclara que es acceso privado con aprobación.
- **Categoría**: Mapas y navegación (o Salud y bienestar / Viajes y guías).
- **Gratis**, sin anuncios ni compras integradas en esta versión.
- **Clasificación de contenido**: cuestionario de Play; declarar que no hay contenido generado por usuarios público ni chat.
- **Público objetivo**: mayores de 18 años.
- **Recursos**: icono 512×512, imagen destacada 1024×500, al menos 2 capturas de móvil.
- **Cuenta**: como aún no tienes cuenta de Play Console, créala (25 USD pago único) y ten a mano la carpeta `keystore/` y `keystore.properties`; guarda una copia de seguridad fuera del proyecto.

## 4. Permisos que Play pedirá justificar

- **Ubicación** (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`): grabar rutas y mostrar el mapa. Solo en uso; no hay permiso de ubicación en segundo plano.
- **Servicio en primer plano de ubicación**: la grabación sigue con la pantalla apagada; muestra notificación persistente.
- **Servicio en primer plano de datos**: generación del vídeo en el móvil.
- **Cámara**: fotos opcionales para el vídeo.
- **Notificaciones**: avisos de grabación y de puntos de interés.

## 5. Pendiente antes de publicar

- [ ] Generar Android App Bundle firmado (`.aab`) con `bundleRelease`, sin tocar `applicationId` ni la clave de firma.
- [ ] Probar en un móvil real: login, solicitud de acceso, aprobación, eliminación de cuenta, grabación en segundo plano y generación de vídeo.
- [ ] Revisar los textos legales con un profesional antes de publicar.
- [ ] Publicar las páginas de `docs/` y pegar las URL en Play Console.
- [ ] En Firma de apps de Play, usar **la clave actual** y añadir a Firebase el SHA-1 que muestre Play.
- [ ] Si la cuenta personal es posterior al 13/11/2023: prueba cerrada con 12 testers durante 14 días seguidos antes de pedir producción.
- [ ] Probar «Eliminar cuenta» con una sesión iniciada hace días.
- [ ] Subir el `.aab`, completar la ficha y solicitar revisión.
