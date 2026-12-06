# App Empleados (Angular + Firebase)

Aplicación web de gestión de empleados construida con **Angular 11** y **Cloud Firestore** (Firebase). Permite listar, crear, editar y eliminar empleados en tiempo real, con formularios reactivos y notificaciones toast.

Proyecto generado con [Angular CLI](https://github.com/angular/angular-cli) **11.0.2**.

---

## Características

- **Listado de empleados** ordenados por fecha de creación (ascendente), con actualización en vivo vía `snapshotChanges()` de Firestore.
- **Alta de empleado** con formulario reactivo y validación de campos obligatorios.
- **Edición de empleado** reutilizando el mismo componente de creación (`/editEmpleado/:id`).
- **Eliminación** de registros desde la tabla.
- **Feedback visual** con [ngx-toastr](https://github.com/scttcper/ngx-toastr) (éxito, info, eliminación).
- UI con **Bootstrap** (clases en plantillas) e iconos **Font Awesome**.

---

## Stack tecnológico

| Tecnología | Uso |
|---|---|
| Angular ~11.0 | Framework SPA |
| TypeScript ~4.0 | Lenguaje |
| AngularFire / `@angular/fire` ^6.1 | Integración con Firebase |
| Firebase / Firestore | Persistencia en la nube |
| Reactive Forms | Formulario de alta/edición |
| RxJS ~6.6 | Observables y streams |
| ngx-toastr | Notificaciones |
| Bootstrap / Font Awesome | Estilos e iconos (referenciados en la UI) |

---

## Requisitos previos

- **Node.js** compatible con Angular 11 (recomendado **Node 12.x–14.x**). Con Node 18+ pueden aparecer errores de OpenSSL / módulos internos al ejecutar `ng serve`.
- **npm** (incluido con Node).
- Cuenta de **Firebase** y un proyecto con **Cloud Firestore** habilitado.
- Reglas de seguridad de Firestore adecuadas para desarrollo o producción (ver sección Firebase).

---

## Instalación

```bash
# Clonar o abrir el repositorio
cd empleados

# Instalar dependencias
npm install
```

Si hay conflictos de peer dependencies en entornos modernos:

```bash
npm install --legacy-peer-deps
```

---

## Configuración de Firebase

La app se inicializa con la configuración de `src/environments/environment.ts` (desarrollo) y `src/environments/environment.prod.ts` (producción).

Estructura esperada:

```ts
export const environment = {
  production: false,
  firebase: {
    apiKey: '...',
    authDomain: '...',
    projectId: '...',
    storageBucket: '...',
    messagingSenderId: '...',
    appId: '...'
  }
};
```

Pasos sugeridos en la consola de Firebase:

1. Crear un proyecto (o usar uno existente).
2. Agregar una app web y copiar el objeto de configuración.
3. Activar **Cloud Firestore** (modo de prueba solo para desarrollo local).
4. Pegar la configuración en `environment.ts` y `environment.prod.ts`.

La colección utilizada es:

| Colección | Descripción |
|---|---|
| `empleados` | Documentos de empleados |

### Modelo de documento

| Campo | Tipo | Descripción |
|---|---|---|
| `nombre` | string | Nombre (obligatorio) |
| `apellido` | string | Apellido (obligatorio) |
| `documento` | string | Documento de identidad (obligatorio) |
| `salario` | number | Salario (obligatorio) |
| `fechaCreacion` | Date | Se asigna al crear |
| `fechaActualizacion` | Date | Se actualiza al crear/editar |

---

## Scripts disponibles

| Comando | Descripción |
|---|---|
| `npm start` / `ng serve` | Servidor de desarrollo en `http://localhost:4200/` con recarga en caliente |
| `ng build` | Build de desarrollo → `dist/empleados/` |
| `ng build --prod` | Build de producción (usa `environment.prod.ts`) |
| `ng test` | Unit tests con Karma / Jasmine |
| `ng lint` | Análisis estático (TSLint en este proyecto) |
| `ng e2e` | Pruebas e2e con Protractor |

---

## Arranque en desarrollo

```bash
npm start
```

Abrir el navegador en:

```text
http://localhost:4200/
```

La ruta raíz (`/`) redirige automáticamente a `/list-empleados`.

---

## Rutas de la aplicación

| Ruta | Componente | Descripción |
|---|---|---|
| `/` | — | Redirección a `list-empleados` |
| `/list-empleados` | `ListEmpleadosComponent` | Tabla de empleados (CRUD listado + delete) |
| `/create-empleado` | `CreateEmpleadoComponent` | Formulario de alta |
| `/editEmpleado/:id` | `CreateEmpleadoComponent` | Formulario de edición (mismo componente) |
| `/**` | — | Cualquier ruta desconocida → `list-empleados` |

---

## Estructura del proyecto

```text
empleados/
├── src/
│   ├── app/
│   │   ├── components/
│   │   │   ├── create-empleado/   # Alta y edición (formulario reactivo)
│   │   │   ├── list-empleados/    # Listado, editar y eliminar
│   │   │   └── navbar/            # Barra superior "App Empleados - Firebase"
│   │   ├── services/
│   │   │   └── empleado.service.ts  # Acceso a Firestore (CRUD)
│   │   ├── app-routing.module.ts
│   │   ├── app.module.ts
│   │   └── app.component.*
│   ├── environments/
│   │   ├── environment.ts         # Config Firebase (dev)
│   │   └── environment.prod.ts    # Config Firebase (prod)
│   ├── index.html
│   ├── main.ts
│   ├── polyfills.ts
│   └── styles.css
├── angular.json
├── package.json
└── README.md
```

---

## Capas principales

### `EmpleadoService`

Servicio inyectable (`providedIn: 'root'`) que encapsula todas las operaciones sobre la colección `empleados`:

| Método | Acción |
|---|---|
| `agregarEmpleado(empleado)` | `collection('empleados').add(...)` |
| `getEmpleados()` | Listado ordenado por `fechaCreacion` asc + cambios en tiempo real |
| `getEmpleado(id)` | Lectura de un documento por id |
| `actualizarEmpleado(id, data)` | `doc(id).update(...)` |
| `eliminarEmpleado(id)` | `doc(id).delete()` |

### `ListEmpleadosComponent`

- Suscribe el stream de empleados y arma un arreglo local con `{ id, ...data }`.
- Muestra mensaje vacío si no hay registros.
- Acciones: navegar a edición o eliminar (toast de confirmación visual).

### `CreateEmpleadoComponent`

- Formulario reactivo con `nombre`, `apellido`, `documento`, `salario` (todos `Validators.required`).
- Si la ruta trae `:id`, carga el empleado y cambia el título a “Editar Empleado”.
- Spinner de carga durante operaciones async.
- Tras guardar, redirige a `/list-empleados` y muestra toast.

### `NavbarComponent`

Barra fija con el título de la aplicación.

---

## Flujo funcional (resumen)

1. El usuario entra a la app → listado de empleados desde Firestore.
2. **Agregar** → formulario → validación → `agregarEmpleado` → toast de éxito → vuelve al listado.
3. **Editar** (icono) → carga datos por id → `actualizarEmpleado` → toast informativo → listado.
4. **Eliminar** (icono) → `eliminarEmpleado` → toast de eliminación; el listado se actualiza solo por el snapshot de Firestore.

---

## Build de producción

```bash
ng build --prod
```

Los artefactos quedan en `dist/empleados/`. Puedes servir esa carpeta en cualquier hosting estático (Netlify, Firebase Hosting, etc.).

Para Firebase Hosting (si usas las herramientas del proyecto):

```bash
# Requiere firebase-tools y proyecto vinculado
firebase deploy
```

---

## Notas y limitaciones conocidas

- Es un proyecto de **Angular 11**; no está migrado a versiones actuales del framework.
- En máquinas con **Node moderno (18/20/24)** es frecuente que `ng serve` falle (OpenSSL legacy / `http_parser`). La solución estable es usar un Node compatible con Angular 11, no “parchear” el stack de producción.
- Las keys de Firebase en `environment*.ts` son de cliente; aun así conviene restringir el acceso con **reglas de Firestore** y no dejar el proyecto en modo abierto en producción.
- No hay autenticación de usuarios en la UI: el acceso a datos depende de las reglas configuradas en Firebase.

---

## Scaffolding y ayuda de Angular CLI

```bash
ng generate component nombre-componente
ng generate service nombre-servicio
# También: directive | pipe | class | guard | interface | enum | module
```

Más información: [Angular CLI Overview](https://angular.io/cli) o `ng help`.

---

## Licencia

Proyecto privado (`"private": true` en `package.json`). Uso interno / educativo según el contexto del repositorio.
