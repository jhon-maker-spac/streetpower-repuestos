# Street Power Repuestos

Catálogo web de repuestos para motos, organizado por marca y modelo, con productos originales y genéricos, pedidos por WhatsApp y un panel de administración aparte.

## Qué incluye

**Tienda (`index.html`)**
- Portada con el logo animado en video y efecto de neón al cargar.
- Tarjetas de marca (Bajaj, Suzuki, Honda, AKT, Hero y Universales) y selector de Marca, Modelo, Tipo y Categoría.
- Tarjetas de producto que giran: precio animado, color elegible cuando aplica y interruptor Original o Genérico si el repuesto existe en ambas versiones.
- Botón "Pedir por WhatsApp" que arma el mensaje con producto, moto, tipo, color y precio. Los agotados aparecen sin botón.
- Sección de ubicación con enlace a Google Maps.

**Panel de administración (`admin.html`)**
- Inicio de sesión con Google o correo y contraseña (se activa al conectar Firebase).
- Productos: buscar, editar precios, marcar agotado, agregar, editar y eliminar con foto.
- Ajustes: número de WhatsApp y dirección (solo dueño).
- Equipo: agregar y quitar empleados (solo dueño).
- Roles: **dueño** (todo) y **empleado** (productos y precios).

## Estructura

```
index.html           tienda pública
admin.html           panel de administración
firebase-config.js   configuración web de Firebase
firestore.rules      reglas de seguridad de Firestore
logo-negro.mp4       video del logo
```

Las páginas usan módulos de JavaScript, así que hay que abrirlas desde un servidor (Firebase Hosting o GitHub Pages), no con doble clic sobre el archivo.

## Modelo de datos

```
products/{id}
  name, brand, model, cat
  v: [{ k: "o" | "g" | "", p: precio | null }]   o = original, g = genérico
  colors?: ["Rojo", ...]
  img?: URL de la foto
  out?: true si está agotado

settings/store   { wa: "57300...", addr: "dirección" }
staff/{correo}   { role: "owner" | "staff" }
```

## Configuración de Firebase

1. Authentication: activar **solo Google** como método de acceso. Dejar apagado Correo/contraseña.
2. Firestore: crear la base en modo producción y pegar `firestore.rules` en la pestaña Reglas.
3. Crear el primer dueño: en Firestore, colección `staff`, documento con el correo en minúsculas (por ejemplo `dueno@gmail.com`) y el campo `role` con el texto `owner`.
4. Authentication, Settings, Authorized domains: agregar el dominio donde se publique la página (por ejemplo `usuario.github.io`).
5. Entrar a `admin.html` con esa cuenta de Google y pulsar "Cargar los productos iniciales".
6. Los empleados se agregan desde la pestaña Equipo del panel, con su correo de Google.

Las fotos se guardan reducidas dentro de Firestore para no necesitar el plan Blaze. La configuración web de Firebase no es secreta; lo que protege los datos son las reglas.

## Pendientes

- Poner el WhatsApp y la dirección reales desde Ajustes.
- Completar los precios que faltan y cambiar los íconos por fotos desde el panel.
