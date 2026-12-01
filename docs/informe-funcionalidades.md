# Mocca Go Front — Informe de funcionalidades

**Taller:** Frontend con Next.js
**Docente:** Gustavo Adolfo González Medina
**Fecha de entrega:** 1 de diciembre de 2026
**Integrantes:** Sebastián (Killiam-Toshiro), Paula (Pauli55), Daniel (damaral2005)
**Repositorio:** https://github.com/Killiam-Toshiro/Mocca-Go-Front
**Despliegue:** _[completar con la URL pública cuando esté desplegado]_
**Back que consume:** Mocca Go (NestJS), taller anterior

---

## 1. Resumen

**Mocca Go** es una aplicación web de domicilios de café y snacks dentro del campus de la Universidad Icesi. Una persona hace su pedido desde el celular, paga, sigue el pedido en vivo y lo recibe en un punto del campus. El personal prepara, despacha y entrega los pedidos, y la administración gestiona el catálogo, las zonas y los usuarios, y analiza las ventas.

El frontend está hecho con **Next.js 16 (App Router), React 19 y TypeScript estricto**, con Tailwind CSS 4 y componentes accesibles. Consume la API REST del back mediante una capa intermedia propia (BFF), con autenticación por JWT, cuatro roles y estado gestionado con TanStack Query y Context API.

**Datos del producto:**

- Moneda: pesos colombianos (COP), sin decimales.
- Zona horaria: America/Bogota.
- Diseño responsive desde 360 px; botones táctiles de al menos 48 px.
- Estados siempre con texto e ícono, nunca solo con color.

---

## 2. Tecnologías

| Área | Tecnología |
|---|---|
| Framework | Next.js 16.4 (App Router), React 19, TypeScript 5.9 (modo estricto) |
| Estilos y componentes | Tailwind CSS 4, componentes base con Radix UI y class-variance-authority |
| Datos del servidor | TanStack Query v5 |
| Formularios y validación | react-hook-form y zod |
| Gráficas | Recharts (carga diferida) |
| Exportación | ExcelJS (carga diferida) |
| Contrato con el back | `openapi-typescript`: los tipos se generan desde el OpenAPI del back |
| Pruebas | Vitest (unitarias y de componente), Playwright (E2E) |
| Calidad | ESLint, Prettier, auditoría de dependencias, GitHub Actions, Dependabot |

---

## 3. Arquitectura

El navegador nunca habla directamente con el back. Entre los dos hay un **BFF** (*Backend For Frontend*): la ruta `/api/[...path]` de Next.js.

```
Navegador (React)  ──►  Next.js (BFF)  ──►  API NestJS
                        · lee la cookie httpOnly
                        · añade Authorization: Bearer <JWT>
                        · solo reenvía rutas permitidas
```

Por qué se diseñó así:

- **Seguridad:** el JWT queda en una cookie `httpOnly` y el JavaScript del navegador nunca puede leerlo, por lo que un ataque XSS no lo puede robar.
- **Sin CORS:** el navegador solo habla con su propio origen.
- **Proxy restringido:** solo se reenvían combinaciones de método y ruta que existen en el contrato OpenAPI del back (la tabla `routes.generated.ts` se genera automáticamente). Cualquier otra se rechaza.
- **Protección CSRF:** `SameSite=Lax`, comprobación de `Origin` y `Content-Type: application/json` en métodos no seguros.
- **Cabeceras de seguridad:** CSP con nonce por petición, `X-Frame-Options`, `Referrer-Policy` y `Permissions-Policy`.

**Organización del código:**

```
src/
  app/          rutas: (public), (auth), (app)/{cliente,operador,repartidor,admin}, api/
  components/   interfaz por dominio: menu, cart, orders, kitchen, inventory, dispatch, metrics…
  lib/          lógica por dominio: api/, auth/, cart/, orders/, sse/, live/, metrics/, export/…
  proxy.ts      primera capa de guardas y cabeceras de seguridad
tests/mock-api/ servidor simulado de la API para pruebas
e2e/            pruebas de extremo a extremo
specs/          especificaciones por incremento (spec, plan y tareas)
docs/           notas de cada incremento y registro de decisiones
```

Cada dominio mantiene su lógica en funciones puras (con pruebas) y sus hooks de datos en `lib/<dominio>`, y su interfaz en `components/<dominio>`.

---

## 4. Funcionalidades por rol

La aplicación tiene cuatro roles. Cada uno tiene su propio panel y su propia navegación.

### 4.1 Visitante (sin sesión)

- **Menú público** (`/`): todos los productos organizados por categoría (Combos, Cafés, Bebidas, Panadería, Pastelería, Snacks), con ícono por categoría, precio en COP y marca «Agotado» cuando corresponde.
- **Detalle de producto** en un panel, con sus componentes si es un combo.
- **Carrito:** un visitante puede armar su carrito; al iniciar sesión se conserva.
- **Registro** de cuenta de cliente (`/registro`) e **inicio de sesión** (`/login`).

### 4.2 Cliente

| Funcionalidad | Descripción |
|---|---|
| **Menú y carrito** | Agregar y quitar productos, cambiar cantidades, ver el total. El carrito se guarda en el navegador porque el back no tiene carrito. Se reconcilia con el menú: si un producto se retiró se quita con aviso, si se agotó se marca y no suma al total, y si cambió el precio se avisa. «Continuar» se bloquea mientras haya productos no disponibles. |
| **Pedido y pago** | Una sola página con zona, punto de entrega (con piso si el punto tiene pisos), notas y pago con tarjeta de demostración (`4242 4242 4242 4242` aprueba). Botón único «Pagar $X». |
| **Protección contra doble cobro** | Cada intento lleva una `Idempotency-Key`. Si la red falla y se reintenta con los mismos datos, se reenvía la misma clave y el back no cobra dos veces. |
| **Manejo de errores del pago** | Tarjeta rechazada (402) junto al campo; menú o zona cambiados (409/404) refrescan datos y explican; demasiados intentos (429). Nada de lo escrito se pierde. |
| **Mis pedidos** | Lista de 10 en 10 con «Ver más», estado con texto e ícono, fechas en hora de Bogotá. |
| **Detalle y seguimiento en vivo** | Línea de tiempo con los eventos del pedido, que se actualiza sola mediante canal SSE (indicador «En vivo» / «Reconectando…»). Cuando va «En camino» muestra el repartidor, su teléfono y la hora estimada. |
| **Cancelar pedido** | Solo mientras está «Recibido», con confirmación en línea. Pasa a «Cancelado» y el pago a «Reembolsado». |
| **Encuesta de satisfacción** | En un pedido entregado, calificación de 1 a 5 estrellas y comentario opcional (hasta 300 caracteres). Después queda de solo lectura. |
| **Mi perfil** | Ver y editar nombre y celular (se envían solo los campos modificados) y cambiar la contraseña sin cerrar la sesión actual. |

### 4.3 Operador

| Funcionalidad | Descripción |
|---|---|
| **Cocina** | Tablero de tres columnas: *Por preparar*, *En preparación* y *Listos*, ordenado del más antiguo al más nuevo. Cada tarjeta muestra número de pedido, tiempo de espera, productos (con los componentes de los combos), nota, punto de entrega y datos del cliente, sin precios. |
| **Acciones de cocina** | «Empezar», «Marcar listo» y «Cancelar» (con motivo obligatorio y aviso de reembolso). El doble clic no duplica la petición. Si otro operador ya cambió el pedido (409), se avisa y se refresca. |
| **Tiempo real en cocina** | Un pedido nuevo aparece en segundos con aviso para lectores de pantalla y contador en el título de la pestaña. La espera larga (más de 5 min por preparar, más de 15 en preparación) se marca con texto e ícono. |
| **Pedidos y rondas** | Lista paginada de todos los pedidos con filtro por estado y detalle completo, con cancelación; lista de rondas de despacho con filtro Activas/Finalizadas y detalle de cada ronda. |
| **Productos agotados** | Interruptor «Agotado» por producto. |
| **Inventario** | Registro de movimientos (producción, merma o salida) con motivo obligatorio y motivos sugeridos, saldo «Disponibles» por producto e historial de movimientos. |
| **Producción del día («Preparar el día»)** | Un campo «Para hoy» por producto, con la diferencia visible, resumen previo y aplicación en lote, un movimiento por producto. Tolera errores parciales: cada fila muestra su resultado y, si hubo un corte de red, no se reenvía hasta confirmar. |
| **Mi cuenta** | Datos propios y cambio de contraseña. |

### 4.4 Repartidor

| Funcionalidad | Descripción |
|---|---|
| **Cola de despacho** | Pedidos listos agrupados por zona, con la zona sugerida marcada. Se puede «Salir con la sugerencia» o «Elegir pedidos» (de 1 a 5 de una misma zona). Máximo 2 rondas activas, con explicación cuando se alcanza. |
| **Mis rondas** | Ronda activa con zona, hora de salida, llegada estimada (marcada «Vencida hace N min» si se pasa) y avance. Cada pedido muestra punto, piso, indicación, y el nombre y teléfono del cliente con enlaces `tel:` y WhatsApp. |
| **Cerrar entregas** | «Entregado» con confirmación en línea y «No entregado» con motivo obligatorio. Cuando todos los pedidos de una ronda terminan, se anuncia «Ronda terminada: N entregados, M no entregados». |
| **Tiempo real** | Un pedido que la cocina marca como listo aparece sin recargar. |
| **Mi cuenta** | Datos propios y cambio de contraseña. |

### 4.5 Administrador

| Funcionalidad | Descripción |
|---|---|
| **Usuarios** | Lista paginada de 20 con búsqueda (usuario, nombre, teléfono, correo) y filtro por rol, ambos en el servidor. Crear personal, editar, restablecer contraseña, **cambiar rol** y eliminar. Un administrador no puede modificarse a sí mismo ni dejar al sistema sin administradores; esos casos se explican con el texto del back. |
| **Catálogo** | Lista paginada con búsqueda y filtros por categoría y estado. Crear productos simples y **combos** (de 2 a 10 componentes distintos, con suma de precio y costo en vivo), editar solo lo modificado, recomponer combos, activar o desactivar y eliminar. Al desactivar un producto se avisa de los combos que lo contienen. Muestra costo y margen. |
| **Zonas y puntos de entrega** | Una tarjeta por zona con sus puntos. Crear, renombrar, mover puntos entre zonas, activar o desactivar y eliminar, con confirmaciones. Antes de ocultar algo avisa cuántos puntos se verán afectados y si los clientes quedarían sin dónde pedir. |
| **Cocina, Inventario, Pedidos y Rondas** | Las mismas vistas que el operador. |
| **Encuestas** | Lista paginada de las respuestas de los clientes, con filtros por fecha. |
| **Métricas** | Panel con filtros de periodo y gráficas (con Recharts) sobre ventas y operación. Cada gráfica tiene un texto alternativo y una tabla equivalente para accesibilidad; los valores sin información se muestran como «Sin datos». Los filtros viven en la URL, por lo que se pueden compartir. |
| **Exportar a Excel** | Descarga de métricas y de encuestas en archivos `.xlsx` para análisis aparte. Pagina las encuestas de 100 en 100 con tope de 10.000, muestra progreso y se puede cancelar. Neutraliza los textos que empiezan por `= + - @` para evitar inyección de fórmulas. |
| **Mi cuenta** | Datos propios y cambio de contraseña. |

### 4.6 Funcionalidades transversales

- **Navegación por rol:** cada rol ve solo sus secciones; en celular se agrupa en un menú.
- **Paginación** en pedidos, usuarios, catálogo, encuestas, rondas e historial de inventario.
- **Validación** en todos los formularios, con mensajes bajo el campo.
- **Mensajes de error** en pantalla (regiones `role="alert"`); la aplicación **no usa `window.alert` ni `confirm()`**: las confirmaciones son en línea.
- **Estados de carga** con esqueletos y errores con botón «Reintentar».
- **Sin reintentos automáticos en escrituras:** tras un corte de red se consulta el estado real antes de ofrecer reintentar.
- **Accesibilidad:** etiquetas, foco gestionado tras cada acción, anuncios para lectores de pantalla, contraste verificado por pruebas sobre los tokens de color.
- **Consistencia visual:** paleta de marca (naranja ámbar `#fd8000` y marrones café) definida como tokens de diseño.

---

## 5. Autenticación

### 5.1 Qué se implementó

- Inicio de sesión (`/login`) y registro (`/registro`).
- Cierre de sesión que revoca el token en el back.
- Rutas protegidas: sin sesión válida no se accede a ningún panel.
- Control del vencimiento de la sesión.

### 5.2 Dónde se guarda el JWT

El back emite un JWT (`accessToken` y `expiresIn`). El servidor de Next lo guarda en cookies:

| Cookie | Contenido | Atributos |
|---|---|---|
| `session` | El JWT | `HttpOnly`, `SameSite=Lax`, `Secure` y prefijo `__Host-` en producción |
| `session_exp` | Solo la hora de vencimiento | Legible por el navegador; no contiene el token |

El token no se guarda en `localStorage` ni en `sessionStorage`: se descartó deliberadamente por el riesgo de XSS.

### 5.3 Flujo de inicio de sesión

1. El formulario valida con react-hook-form y zod. Hay un único campo «Usuario o correo»: si contiene `@` se envía como `email`, si no como `username`.
2. El navegador llama a `POST /api/auth/login`, una ruta propia de Next.
3. La ruta comprueba `Origin` y `Content-Type` y reenvía al back únicamente `username`, `email` y `password`.
4. Si el back acepta las credenciales, el servidor guarda el token y el vencimiento en las cookies. **El token no se devuelve en el cuerpo de la respuesta.**
5. El servidor consulta `GET /auth/me` para conocer el rol. El rol sale de ahí y no se decodifica del JWT, de modo que el front no depende del formato interno del token.
6. Se redirige al home del rol (`/cliente`, `/operador`, `/repartidor` o `/admin`).

Después de registrarse, la persona inicia sesión automáticamente.

### 5.4 Rutas protegidas: dos capas de guarda

**Capa 1, `proxy.ts`.** Se ejecuta antes de renderizar. Comprueba que exista la cookie de sesión; si no existe, redirige a `/login?next=<ruta>`. También añade las cabeceras de seguridad y la CSP.

**Capa 2, layouts de servidor.** Es la validación real. El layout privado llama a `requireAccess()`, que lee la cookie y consulta al back `GET /auth/me`. Una función pura, `decideAccess`, decide:

| Resultado de la sesión | Acción |
|---|---|
| Sin token | Redirige a `/login?next=…` |
| Token vencido (401 del back) | Redirige a `/api/auth/expired`, que borra las cookies y lleva al login; así no hay bucle de redirecciones |
| El back no responde | Muestra «backend no disponible» sin expulsar a la persona al login |
| Sesión válida, rol incorrecto | Redirige al home de su propio rol |
| Sesión válida, rol correcto | Renderiza la página |

`getSession` está envuelta en `cache()` de React: aunque varios layouts la pidan, solo hay **una consulta al back por petición**.

### 5.5 Vencimiento de la sesión

El back no ofrece *refresh token*, así que el front vigila el vencimiento:

- `SessionProvider` programa un temporizador con `session_exp` y, al llegar la hora, lleva a `/login?expired=1`.
- Como los temporizadores se retrasan en pestañas ocultas, también se revisa al volver a la pestaña.
- Si se inicia sesión en otra pestaña, la cookie se renueva y el temporizador se reprograma.
- Si cualquier petición recibe un 401, se dispara el cierre de sesión **una sola vez**, aunque fallen varias a la vez.

### 5.6 Cierre de sesión

`useLogout` pide al servidor que revoque el token y borre las cookies. Después, **pase lo que pase** (incluso si la llamada falla), vacía el carrito, descarta toda la caché de datos y navega a `/login`. Así nadie ve información de una sesión anterior en un equipo compartido.

---

## 6. Autorización

### 6.1 Roles

Existen cuatro roles, definidos en `src/lib/auth/roles.ts`:

| Rol | Home | Qué puede hacer |
|---|---|---|
| `cliente` | `/cliente` | Menú, carrito, pedidos, encuesta, perfil |
| `operador` | `/operador` | Cocina, pedidos, rondas, productos, inventario |
| `repartidor` | `/repartidor` | Cola de despacho y rondas propias |
| `admin` | `/admin` | Usuarios, catálogo, zonas, métricas, encuestas, exportación y las vistas del operador |

### 6.2 Cómo se asignan los roles

- Los **clientes** se registran solos y quedan con el rol `cliente`.
- El **personal** (`admin`, `operador`, `repartidor`) lo gestiona un administrador desde el módulo **Usuarios**: lo crea con un rol y puede **cambiarlo** después. El cambio de rol cierra las sesiones de esa persona.

### 6.3 Permisos por ruta

Cada rol tiene un prefijo de rutas (`ROLE_PREFIXES`). Cada panel tiene un layout que exige su rol, por ejemplo:

```ts
// cliente/layout.tsx
const access = await requireAccess('cliente');
```

Si un cliente escribe `/admin/usuarios` en la barra de direcciones, el layout detecta que el rol no corresponde y lo redirige a `/cliente`. La tabla de roles, homes y prefijos está en un único archivo, que es la fuente de verdad.

### 6.4 Interfaz según el rol

- La navegación se define como `NAV[rol]`: cada rol ve únicamente sus propias secciones.
- Los componentes obtienen el usuario y el rol con `useSession()` y muestran u ocultan elementos. Por ejemplo, el carrito no aparece para el personal.

Ocultar elementos es solo una comodidad de la interfaz. La protección real está en el servidor, que valida el rol en cada layout, y en el back, que aplica sus propios permisos en cada endpoint.

---

## 7. Gestión del estado

### 7.1 Principio de diseño

No se usó Redux ni Zustand. La razón es que **la mayor parte del estado de la aplicación pertenece al servidor** (menú, pedidos, usuarios, inventario…). Copiar esos datos a un store global obligaría a escribir a mano acciones, reducers, estados de carga y error, reintentos y lógica de refresco, y crearía el riesgo de que el front y el back queden desincronizados.

Por eso se divide el estado según su origen y se usa la herramienta más simple para cada caso:

| Capa | Herramienta | Qué guarda |
|---|---|---|
| Sesión | Cookie `httpOnly` y validación en el servidor | Token y vencimiento |
| Autenticación y autorización | Context API (`SessionProvider`) | Usuario, rol y vencimiento ya validados |
| Datos del servidor | TanStack Query v5 | Menú, pedidos, productos, usuarios, inventario, métricas… |
| Estado del cliente | `useSyncExternalStore`, `sessionStorage`, URL y `useState` | Carrito, borradores, filtros y modales |

### 7.2 Estado de autenticación y autorización (centralizado)

La sesión se decide **en un único punto del servidor** (`requireAccess` y `decideAccess`) y se reparte desde ahí a los componentes mediante `SessionProvider`, un contexto de React que expone `{ user, expiresAt }`. Cualquier componente del área privada lee la sesión con `useSession()`. El usuario que recibe ya fue validado por el back, por lo que no existe un estado de sesión duplicado que pueda quedar desactualizado en el navegador.

### 7.3 Estado de los datos principales: TanStack Query

La caché funciona como un diccionario cuya clave identifica el dato:

```
['menu']          → el menú
['orders']        → páginas de «Mis pedidos»
['order', id]     → un pedido concreto
['users', filtro] → usuarios con sus filtros
```

Cada pantalla solicita lo que necesita con un hook (`useMenu`, `useOrders`, `useOrder`, `useUsers`…). La librería se ocupa de:

| Necesidad | Configuración del proyecto |
|---|---|
| Evitar peticiones repetidas | Un único `QueryClient`; las consultas iguales se deduplican |
| Frescura de los datos | `staleTime` de 30 s |
| Datos al volver a la pestaña | `refetchOnWindowFocus` (así «Agotado» se actualiza sin recargar) |
| Fallos de red | Hasta 2 reintentos, nunca en errores 4xx, porque no mejoran al reintentar |
| Estados de carga y error | Los expone el propio hook |
| Paginación | `useInfiniteQuery` en pedidos y páginas de 20 en usuarios |

Todas las consultas pasan por `requestJson`, que centraliza el manejo de errores (`ApiError`) y la reacción al 401. El proyecto tiene alrededor de 40 consultas y 9 mutaciones.

**Escrituras.** Las operaciones que modifican datos usan `useMutation` y, al terminar, sincronizan la caché de dos maneras:

- `setQueryData(clave, dato)`: escribe en la caché la respuesta del back, de modo que el resultado se ve al instante.
- `invalidateQueries(clave)`: marca el dato como viejo para que se vuelva a pedir.

### 7.4 Ejemplo: el estado de un pedido

1. **Crear.** `useCreateOrder` envía `POST /orders` con una `Idempotency-Key`. En `onSuccess` guarda el pedido con `setQueryData(['order', id])` e invalida `['orders']`.
2. **Ver el detalle.** `useOrder(id)` lee `['order', id]`, que ya está en la caché, y muestra «Recibido».
3. **Seguimiento en vivo.** Un único canal SSE por pestaña, hacia `/api/orders/stream`. Cuando llega un evento **no se usa su contenido**: solo se invalidan las claves `['orders']` y `['order']`, y TanStack Query vuelve a pedir el pedido al back. Así la pantalla siempre muestra datos reales del back.
4. **Cambios de estado.** Cuando la cocina o el repartidor cambian el estado, el canal avisa, la caché se actualiza y el componente se vuelve a pintar solo.
5. **Respaldo.** Si el canal no está conectado, se consulta el pedido cada 15 s mientras no esté en un estado final (`entregado`, `cancelado`, `no_entregado`). Con el canal conectado no hay sondeo.
6. **Cancelar.** `useCancelOrder` actualiza la caché con la respuesta; si el back responde 409 porque el estado ya cambió, se trae el pedido real.

El canal SSE se reconecta con espera creciente de 1 a 30 s (con ±20 % de variación), reconecta si pasan 60 s sin latido y se cierra tras 45 s con la pestaña oculta.

### 7.5 Estado propio del cliente

| Estado | Mecanismo | Motivo |
|---|---|---|
| Carrito | Store propio con `localStorage`, leído con `useSyncExternalStore` | El back no tiene carrito; sobrevive a recargas |
| Intento de pedido | `sessionStorage` | Evita el doble cobro |
| Borrador del pedido | `sessionStorage` con respaldo en memoria | Conserva lo escrito; **la tarjeta nunca se guarda** |
| Filtros de métricas y encuestas | La URL (`useSearchParams`) | Se pueden compartir y el botón «atrás» funciona |
| Formularios | react-hook-form y zod | Validan en el cliente y no pierden lo escrito si el back rechaza |
| Estado del canal en vivo | Contexto (`LiveContext`) | Lo leen varias consultas para decidir el sondeo |
| Modales y selecciones | `useState` local | Solo importan dentro de su pantalla |

El carrito mantiene una variable de estado y un conjunto de suscriptores; cada cambio notifica a los suscriptores y `useSyncExternalStore` hace que los componentes se actualicen sin inconsistencias. Se vacía al cerrar sesión.

### 7.6 Cómo se conectan las capas

```
SERVIDOR                              NAVEGADOR
────────                              ─────────
cookie httpOnly ─► getSession() ─► /auth/me
decideAccess()
Layout ──────────► <SessionProvider user, expiresAt>      ← autenticación
                          │
                          ├─ useSession() → rol → NAV[rol] y elementos visibles
                          └─ <QueryProvider>                ← datos
                                │
              useQuery(['menu'])   useMutation(crear pedido)
                                │
                  requestJson('/api/…') ─► BFF añade Bearer ─► API
                                │
                  401 → queryClient.clear() → /login
```

El 401 es el punto de unión: si el back indica que la sesión terminó, se descarta el estado de datos y se redirige al login.

### 7.7 Justificación

- **Una sola fuente de verdad:** el back manda; el front guarda una copia en caché que se actualiza o se invalida, nunca una versión propia que pueda contradecirlo.
- **Menos código y menos errores:** no se escriben a mano acciones, reducers ni lógica de carga, error y reintento.
- **Más seguridad:** el token nunca forma parte del estado accesible desde JavaScript.
- **Mantenibilidad:** la lógica de decisión (acceso, reconciliación del carrito, espera de reconexión, reglas de sondeo) está en funciones puras con pruebas unitarias.

---

## 8. Metodología y calidad

El desarrollo siguió **Spec-Driven Design**: para cada incremento se escribe una especificación con criterios de aceptación, se aprueba, se hace el plan y las tareas, se implementa con pruebas y se documenta antes de pasar al siguiente. En `specs/` están los 15 incrementos; en `docs/commits/` la evidencia de cada uno; y en `docs/decisions.md` el registro de decisiones con su motivo.

| Incremento | Contenido |
|---|---|
| 001 | Base, login y registro, rutas por rol |
| 002 | Menú y carrito |
| 003 / 003b | Pedido y pago / Seguimiento en vivo (SSE) |
| 004 / 004b / 004c | Cocina / Inventario y productos agotados / Producción del día |
| 005 | Repartidor: cola de despacho y rondas |
| 006 | Cliente: encuesta y perfil |
| 007a / 007b / 007c / 007d | Admin: usuarios / catálogo y combos / zonas y puntos / pedidos y rondas |
| 008 / 008b | Encuestas y métricas / Exportar a Excel |
| 009 | Despliegue (en curso) |

### Pruebas

| Tipo | Herramienta | Alcance |
|---|---|---|
| Unitarias y de componente | Vitest | Más de 1.100 pruebas en unos 120 archivos: decisión de acceso, rutas por rol, hooks de datos, carrito, canal en vivo, reconexión, formularios, formatos y exportación |
| Extremo a extremo | Playwright | Cerca de 300 pruebas en 24 archivos: autenticación y seguridad, carrito, pedido, seguimiento en vivo, cocina, despacho, inventario, usuarios, catálogo, zonas, métricas y exportación |
| Servidor simulado | `tests/mock-api` | API con estado que reproduce las reglas y textos del back real, para probar sin depender de él |

### Integración continua

El workflow `.github/workflows/ci.yml` se ejecuta en cada cambio y corre: formato (Prettier), lint (ESLint), tipos (TypeScript), contrato de la API al día, pruebas unitarias, auditoría de dependencias, build, verificación de que ningún secreto del servidor llegue al bundle del cliente, y las pruebas E2E con Playwright. Dependabot mantiene las dependencias actualizadas.

### Seguridad aplicada

JWT en cookie `httpOnly`, protección CSRF, CSP con nonce, proxy con lista de rutas permitidas, validación en dos capas, tarjeta de pago que nunca se almacena, neutralización de fórmulas en las exportaciones, y auditoría de dependencias sin vulnerabilidades altas ni críticas.

---

## 9. Cómo ejecutar y probar

Requiere Node 24.

```bash
git clone https://github.com/Killiam-Toshiro/Mocca-Go-Front.git
cd Mocca-Go-Front
npm ci
cp .env.example .env.local
```

**Opción A, con el back real** (repositorio Mocca-Go): levantarlo en el puerto 3000 y en `.env.local` poner:

```
API_URL=http://127.0.0.1:3000/api/v1
```

**Opción B, con la API simulada** (no necesita el back):

```bash
node tests/mock-api/server.mts        # en otra terminal, puerto 4010
# en .env.local:
API_URL=http://127.0.0.1:4010/api/v1
```

Luego:

```bash
npm run dev       # abre http://localhost:3001
```

Los usuarios de prueba por rol están en la cabecera de `tests/mock-api/server.mts`.

**Calidad y pruebas:**

```bash
npm run lint
npm run typecheck
npm test                              # unitarias y de componente
npx playwright install chromium
npm run e2e                           # extremo a extremo
npm run build && npm run check:bundle
```

### Guía rápida para probar cada funcionalidad

| Para probar… | Entrar como | Pasos |
|---|---|---|
| Menú y carrito | Visitante o cliente | Abrir `/`, agregar productos, abrir el carrito |
| Pedido y pago | Cliente | Carrito → Continuar → elegir zona y punto → «Usar tarjeta de prueba» → Pagar |
| Seguimiento en vivo | Cliente y operador, en dos navegadores | El cliente abre su pedido; el operador pulsa «Empezar» y «Marcar listo» en Cocina; el cliente ve los cambios sin recargar |
| Cocina | Operador | `/operador/cocina` |
| Despacho | Repartidor | `/repartidor/cola` → «Salir con la sugerencia» → `/repartidor/rondas` → «Entregado» |
| Encuesta | Cliente | Abrir un pedido entregado y calificar |
| Inventario y producción | Operador | `/operador/inventario` |
| Usuarios y roles | Administrador | `/admin/usuarios` → crear usuario → cambiar su rol |
| Catálogo y combos | Administrador | `/admin/catalogo` → crear un combo |
| Zonas y puntos | Administrador | `/admin/zonas` |
| Métricas y Excel | Administrador | `/admin/metricas` → «Exportar a Excel» |
| Autorización | Cualquier rol | Escribir en la barra la ruta de otro rol: redirige al home propio |

---

## 10. Estado del proyecto y trabajo pendiente

Todos los incrementos funcionales (001 al 008b) están implementados y cubiertos por pruebas automatizadas.

**Pendiente:**

- **Despliegue (incremento 009):** publicar el front en un servicio en la nube y automatizar el despliegue desde el pipeline. El plan es un contenedor Node persistente en Railway junto al back, con el front hablando con la API por la red privada. _[Actualizar esta sección con la URL y el resultado cuando se complete.]_
- **Pruebas manuales** de algunos incrementos y revisión con lector de pantalla, anotadas en `docs/commits/`.
- **Adaptación a los cambios del back más recientes**, entre ellos la fecha del último inicio de sesión en `/auth/me` y el rechazo cuando un administrador cambia su propia contraseña por el endpoint de usuarios (debe usar `PATCH /auth/password`).

---

## 11. Participación del equipo

El trabajo se repartió por incrementos de la especificación, con una carga levemente mayor para Sebastián. Cada integrante sube sus commits con su propia autoría y puede sustentar cualquier parte de la aplicación.

| Integrante | Incrementos |
|---|---|
| Sebastián (Killiam-Toshiro) | Preparación del repositorio, 001 (base y autenticación), 003b (seguimiento), 007d (pedidos y rondas del admin) |
| Paula (Pauli55) | 002 (menú), 003 (pedidos y pago), 004b/004c (inventario y producción), 006 (cliente: encuesta y perfil), 007b (catálogo) |
| Daniel (damaral2005) | 004 (cocina), 005 (repartidor), 007a (usuarios), 007c (zonas y puntos), 008/008b (métricas y exportación) |
