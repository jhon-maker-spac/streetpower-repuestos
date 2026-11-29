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
index.html      tienda pública
admin.html      panel de administración
assets/         video del logo y fotos de productos
README.md
```

## Estado actual

- La tienda lee los productos de un bloque JSON dentro de la propia página.
- El panel funciona en **modo demostración**: guarda los datos solo en el navegador y no cambia la tienda.
- Pendiente: conectar Firebase para que el panel y la tienda compartan los mismos datos.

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

## Conectar Firebase

1. Crear el proyecto en [Firebase](https://console.firebase.google.com) y registrar una app web.
2. Activar **Authentication** (Google y correo/contraseña).
3. Crear la base **Firestore** y las colecciones `products`, `settings` y `staff`.
4. Si se van a subir fotos, activar **Storage** (exige el plan Blaze) o guardar fotos reducidas dentro de Firestore.
5. Pegar la configuración web del proyecto en `admin.html` e `index.html`.
6. En `admin.html`, reemplazar el objeto `DB` por llamadas a Firebase. Está aislado para eso.
7. En `index.html`, leer `products` y `settings` de Firestore en lugar del bloque JSON.
8. Crear en `staff` el documento del dueño con su correo y `role: "owner"`.

### Reglas de seguridad sugeridas

```
function role() {
  return get(/databases/$(database)/documents/staff/$(request.auth.token.email)).data.role;
}
match /products/{id} { allow read: if true; allow write: if request.auth != null && role() in ['owner','staff']; }
match /settings/{d}  { allow read: if true; allow write: if request.auth != null && role() == 'owner'; }
match /staff/{e}     { allow read, write: if request.auth != null && role() == 'owner'; }
```

La configuración web de Firebase no es secreta; lo que protege los datos son estas reglas. Conviene revisarlas antes de publicar.

## Probar en local

Abre `index.html` o `admin.html` directamente en el navegador. En el panel, entra con "Entrar como dueño" o "Entrar como empleado" (modo demostración).

## Pendientes

- Cargar los precios que faltan y confirmar qué productos son originales o genéricos.
- Poner el número de WhatsApp y la dirección reales.
- Cambiar los íconos por fotos de los productos, sin el precio impreso en la imagen.
- Conectar Firebase y publicar en Firebase Hosting.
