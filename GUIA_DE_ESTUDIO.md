# Guía de estudio · Luna y Papel

Las rutas parten de la raíz del repositorio del proyecto: https://github.com/amindiaz/Tienda-Luna-y-Papel

## 1. El proyecto en una frase

Es la tienda web de una papelería: la gente ve productos, hace pedidos y envía mensajes, y el personal los administra. Está dividida en una **página web** (frontend), **cinco programas que atienden las peticiones** (microservicios, el backend) y una **base de datos**.

Piénsalo como un local:

| Parte | En el local sería | En el proyecto |
|---|---|---|
| Frontend | El mostrador que ve el cliente | Next.js, puerto 3000 |
| Backend | Las oficinas, cada una con su tarea | 5 microservicios, puertos 8081 a 8085 |
| Base de datos | Los archivadores | PostgreSQL en Docker, puerto 5433 |
| Token | La credencial que te identifica | JWT |

## 2. Lenguajes y tecnologías

### Lenguajes

| Lenguaje | Dónde se usa |
|---|---|
| Java 21 | Todo el backend |
| JavaScript, con JSX | Todo el frontend y las pruebas web. JSX permite escribir algo parecido a HTML dentro de JavaScript |
| CSS (con Tailwind) | El diseño |
| SQL | Solo `backend/docker/crear-bases.sql`, que crea las 5 bases. El resto de las consultas las genera Java |
| YAML | Configuración: `application.yml` y `docker-compose.yml` |
| PowerShell | Scripts `iniciar.ps1` y `detener.ps1` |
| HTML | El prototipo antiguo, en `frontend/prototipo-html/` |

### Herramientas

| Herramienta | Qué es | Para qué la usamos |
|---|---|---|
| Spring Boot 3.5 | Marco de trabajo de Java | Crear los microservicios y sus APIs |
| Spring Security | Parte de Spring | Revisar tokens y roles |
| Spring Data JPA / Hibernate | Traductor entre objetos Java y tablas | Guardar y leer sin escribir SQL |
| Lombok | Generador de código | Evitar escribir a mano getters y setters |
| springdoc (Swagger) | Documentación interactiva | Ver y probar cada API en el navegador |
| Maven (`mvnw`) | Gestor de Java | Descargar librerías, compilar y probar |
| Next.js 16 | Marco de trabajo sobre React | Páginas, rutas y código de servidor |
| React 19 | Librería de interfaces | Componentes reutilizables |
| Tailwind CSS 4 | Clases de estilo | Diseño adaptable a celular |
| Node.js y npm | Ejecutar JavaScript e instalar paquetes | Correr el frontend |
| PostgreSQL 17 | Base de datos relacional | Guardar la información |
| Docker | Contenedores | Levantar PostgreSQL sin instalarlo en el equipo |
| JUnit 5, Mockito, H2 | Pruebas de Java | Probar cada microservicio. H2 es una base en memoria |
| QUnit 3 y Testing Library | Pruebas web | Probar componentes y reglas |
| Git y GitHub | Control de versiones | Guardar el historial y compartir el código |

## 3. Conceptos que te van a preguntar

- **Frontend / backend:** lo que se ve, y lo que procesa y guarda.
- **Microservicio:** un programa pequeño e independiente con una sola responsabilidad, su propio puerto y su propia base de datos.
- **API REST:** la forma en que los programas se hablan por HTTP. La dirección dice sobre qué se actúa (`/api/productos`) y el verbo dice qué hacer.

| Verbo | Significa |
|---|---|
| GET | Leer |
| POST | Crear |
| PUT | Reemplazar o editar |
| PATCH | Cambiar una parte, como el estado |
| DELETE | Eliminar |

| Código | Significa |
|---|---|
| 200 | Correcto |
| 201 | Creado |
| 204 | Correcto, sin contenido de respuesta |
| 400 | Datos inválidos |
| 401 | No has iniciado sesión o el token no sirve |
| 403 | Tienes sesión, pero tu rol no puede |
| 404 | No existe |
| 409 | Conflicto, por ejemplo sin stock |
| 503 | Un servicio no está disponible |

- **JSON:** el formato de texto en que viajan los datos: `{ "productoId": "cuaderno-punteado", "cantidad": 2 }`.
- **CRUD:** crear, leer, actualizar y eliminar.

## 4. Cómo se conecta todo

```
Navegador
   |  cookies
   v
Next.js (3000)  ------ HTTP + token ------>  auth        (8081) --> luna_auth
                                             productos   (8082) --> luna_productos
                                             inventario  (8083) --> luna_inventario
                                             pedidos     (8084) --> luna_pedidos
                                             contacto    (8085) --> luna_contacto

pedidos   --> productos   (pregunta el precio)
pedidos   --> inventario  (reserva stock, con clave interna)
productos --> inventario  (borra el stock de un producto eliminado)
todos     --> auth        (descargan la llave pública para revisar tokens)
```

Tres ideas centrales:

1. **El navegador nunca habla con los microservicios.** Solo habla con el servidor de Next.js, y ese servidor llama al backend. El punto único es `frontend/src/servidor/backend.js`, función `pedir`, que usa `fetch`, agrega el token en la cabecera `Authorization: Bearer ...` y espera como máximo 8 segundos.
2. **Cada microservicio se conecta a su propia base** con la dirección que está en su `application.yml`, por ejemplo `jdbc:postgresql://127.0.0.1:5433/luna_pedidos`.
3. **Entre microservicios** se llaman por HTTP. Las rutas `/api/interno/**` exigen una clave compartida (`X-Clave-Interna`).

No hay API Gateway: el servidor de Next.js es quien reúne las llamadas.

## 5. El backend

### Capas de cada microservicio

Una petición pasa en este orden:

```
seguridad --> web (controlador) --> dto (validación) --> servicio (reglas) --> repositorio --> base de datos
```

| Paquete | Qué hace | Ejemplo |
|---|---|---|
| `seguridad` | Decide qué rol puede usar cada ruta | `ConfiguracionSeguridad` |
| `web` | Recibe la petición y devuelve la respuesta | `PedidoControlador` (`@RestController`) |
| `dto` | Define qué datos entran y salen, y los valida | `PedidoSolicitud` (`@NotBlank`, `@Min`) |
| `servicio` | Reglas del negocio | `PedidoServicio` |
| `repositorio` | Lee y guarda | `PedidoRepositorio` |
| `modelo` | Clases que representan tablas | `Pedido` |
| `cliente` | Llama a otro microservicio | `ClienteInventario` |

### La carpeta `comun`

No es un microservicio. Es código compartido: errores con un formato único (`ManejadorErrores`), revisión de tokens y roles (`SeguridadComun`) y configuración de Swagger.

### Qué hace cada microservicio

**auth-service (8081): usuarios y sesiones**
- Registro, inicio y cierre de sesión, usuarios y roles.
- Las contraseñas se guardan cifradas con BCrypt (no se pueden leer).
- Tras 5 intentos fallidos la cuenta se bloquea 5 minutos.
- Quien se registra solo puede ser `CLIENTE`.
- Es el único que crea tokens.
- Tablas: `usuarios`, `tokens_refresco`.

**productos-service (8082): catálogo**
- Cualquiera puede ver; solo `ADMIN` crea, edita o elimina.
- El id sale del nombre: "Cuaderno Punteado" es `cuaderno-punteado`.
- No permite nombres repetidos ni borrar una categoría con productos.
- Tablas: `productos`, `categorias`.

**inventario-service (8083): stock**
- Lleva las unidades disponibles y las reservas.
- Si no alcanza el stock responde 409.
- Bloquea la fila mientras la cambia (`StockRepositorio.bloquear`), para que dos pedidos no vendan la misma unidad.
- Repetir una reserva con la misma referencia no descuenta dos veces.
- Cada cambio queda registrado.
- Tablas: `stock`, `reservas`, `movimientos`.

**pedidos-service (8084): pedidos**
- Un pedido tiene un producto y entre 1 y 10 unidades.
- El precio lo consulta al catálogo y el dueño sale del token: no confía en el navegador.
- Guarda una copia del nombre y precio, así el historial no cambia si cambia el catálogo.
- Estados: `PENDIENTE` → `EN_PREPARACION` → `LISTO` → `ENTREGADO`, y `CANCELADO` antes de entregar.
- Un cliente solo ve y cambia sus pedidos, y solo mientras están pendientes.
- Tabla: `pedidos`.

**contacto-service (8085): mensajes**
- Cualquiera envía; el personal cambia el estado (`NUEVO`, `LEIDO`, `RESPONDIDO`) y agrega una nota.
- No envía correos.
- Tabla: `mensajes`.

## 6. La base de datos

Un solo contenedor PostgreSQL con **cinco bases separadas**. Las tablas las crea Hibernate a partir de las clases de `modelo` (`ddl-auto: update`).

Entre bases distintas no hay claves foráneas: por ejemplo, `pedidos.producto_id` apunta a un producto de otra base, y la relación la mantienen los servicios.

Docker guarda los datos en un volumen, por eso no se pierden al apagar. `detener.ps1 -BorrarDatos` sí los elimina.

## 7. El frontend

### Carpetas (`frontend/src/`)

| Carpeta o archivo | Contenido |
|---|---|
| `app/` | Cada carpeta es una página: `app/productos/page.jsx` es `/productos` |
| `app/acciones/` | Funciones que corren en el servidor cuando se envía un formulario (`"use server"`) |
| `components/` | Piezas reutilizables: tarjetas, menú, formularios |
| `servidor/` | Llamadas al backend y manejo de la sesión |
| `utils/` | Reglas simples: validaciones, permisos, cálculos |
| `proxy.js` | Se ejecuta antes de cada página: renueva la sesión y bloquea rutas |

### Ideas de React que debes dominar

- **Componente:** una función que devuelve parte de la pantalla.
- **Propiedades (props):** datos que un componente recibe, como el nombre y precio en `TarjetaProducto`.
- **Estado (`useState`):** datos que cambian y hacen redibujar, como los campos en `FormularioPedido`.
- **Componente de servidor y de cliente:** por defecto se dibujan en el servidor; los que tienen `"use client"` funcionan en el navegador porque responden a clics y escritura.

### Páginas y quién entra

| Ruta | Quién |
|---|---|
| `/`, `/productos`, `/contacto`, `/pedido` | Todos (confirmar un pedido exige sesión) |
| `/ingresar`, `/registro` | Quien no ha iniciado sesión |
| `/mis-pedidos` | Con sesión |
| `/admin`, pedidos, inventario, mensajes | Vendedor y administrador |
| `/admin/productos`, `/admin/usuarios` | Administrador |

## 8. Dos recorridos completos

### A. Ver el catálogo

1. El navegador pide `/productos`.
2. `app/productos/page.jsx` llama a `obtenerProductos()`.
3. `backend.js` hace `GET http://127.0.0.1:8082/api/productos`.
4. El controlador pide los datos al servicio, y este al repositorio.
5. Vuelve un JSON; Next.js arma la página con `ListaProductos` y `TarjetaProducto`.
6. Si el servicio está apagado, se muestra un aviso.

### B. Confirmar un pedido (el más importante)

1. El cliente completa `FormularioPedido`, que valida y calcula un total de referencia.
2. Al confirmar se ejecuta la acción `confirmarPedido` (`app/acciones/pedidos.js`).
3. La acción lee el token desde la cookie y envía `POST /api/pedidos` **sin precio ni total**.
4. `pedidos-service` verifica el token y el rol.
5. `PedidoServicio.crear` pide el producto a `productos-service` y calcula el total.
6. Pide a `inventario-service` reservar las unidades.
7. Guarda el pedido. Si guardar falla, libera la reserva: eso se llama **compensación**.
8. Responde 201 y la tienda muestra el número y el total.

¿Por qué compensación? Porque pedidos e inventario usan bases distintas y no existe una sola transacción para las dos.

## 9. Seguridad y sesión

### Dos tokens

| | Token de acceso | Token de renovación |
|---|---|---|
| Qué es | Un JWT firmado | Un código aleatorio |
| Dura | 15 minutos | 7 días |
| Contiene | Id, nombre, correo y rol | Nada |
| Sirve para | Demostrar quién eres | Pedir otro token de acceso |
| Se guarda en la base | No | Solo su huella (SHA-256) |

- **JWT:** texto con datos del usuario y una firma. Cualquiera puede leerlo, pero si lo modifica la firma deja de coincidir.
- **RS256:** `auth` firma con una **llave privada** y los demás verifican con la **llave pública**. Así solo `auth` puede crear tokens.
- **Rotación:** cada token de renovación sirve una vez. Si se reutiliza uno viejo (pasados 10 segundos), se asume robo y se cierran todas las sesiones del usuario.
- **Cookies `httpOnly`** (`lp_acceso`, `lp_refresco`): el JavaScript de la página no puede leerlas, lo que protege contra robo por scripts. Por eso la sesión sigue al recargar.

### Iniciar sesión, paso a paso

1. El formulario ejecuta `iniciarSesion`.
2. `auth` compara la contraseña con BCrypt y entrega los dos tokens.
3. Next.js los guarda en cookies.
4. En cada página, `proxy.js` renueva el token si le quedan 30 segundos o menos.
5. `obtenerSesion` confirma al usuario con `GET /api/auth/yo`.
6. Al salir, se anula el token de renovación y se borran las cookies.

### Tres capas de protección

1. **Interfaz:** el menú muestra solo lo permitido.
2. **Servidor de Next.js:** `proxy.js` y `requerirRol` redirigen.
3. **Backend:** Spring Security responde 401 o 403.

Frase para la presentación: *"Ocultar un botón no protege; la protección real está en el servidor."*

## 10. Pruebas

| Prueba | Comando | Qué demuestra | Resultado 29-11 |
|---|---|---|---|
| QUnit | `npm run test:web` (en `frontend`) | Componentes y reglas | 19 de 19 |
| JUnit | `.\mvnw.cmd verify` (en `backend`) | Cada microservicio por separado | 19 de 19 |
| Integración | `node pruebas/integracion.mjs` | Los cinco juntos con PostgreSQL | 103 de 103 |

- **Cobertura:** porcentaje del código que las pruebas ejecutan. En componentes y utilidades: 86,29 % de sentencias.
- **Mock o doble:** un reemplazo falso de una dependencia. El backend usa Mockito en pedidos y productos; el frontend no usa mocks (decisión del equipo).
- La pauta puede pedir herramientas distintas (el historial registra diferencias con QUnit, Tailwind y los mocks). Confirma con tu docente qué está autorizado antes de exponer.

## 11. Cómo encenderlo para la demostración

1. Abrir Docker Desktop.
2. En `repositorio\backend`: `.\iniciar.ps1`.
3. En `repositorio\frontend`: `npm ci`, `npm run build`, `npm start`.
4. Abrir http://localhost:3000. Swagger: http://localhost:8081/swagger-ui.html (y 8082 a 8085).
5. Cuentas de prueba en `backend/.env.example`.

Qué mostrar:

1. Catálogo sin iniciar sesión.
2. Como cliente: pedido y «Mis pedidos».
3. Como cliente, entrar a `/admin`: aparece «No tienes permiso».
4. Como administrador: ver el pedido y cambiar su estado.
5. En Swagger: login, botón **Authorize** y crear un producto.
6. Con F12, en Application → Cookies, mostrar que son `httpOnly`.

## 12. Preguntas probables

| Pregunta | Respuesta corta |
|---|---|
| ¿Por qué microservicios? | Cada uno tiene una responsabilidad y su base; se pueden cambiar por separado. La desventaja es que hay que coordinarlos |
| ¿Qué pasa si se cae inventario? | No se puede crear el pedido (503); el catálogo sigue funcionando |
| ¿Cómo evitan vender sin stock? | Reserva con bloqueo de fila; si no alcanza, 409 |
| ¿Pueden cambiar el precio desde el navegador? | No: el backend lo consulta al catálogo |
| ¿Diferencia entre 401 y 403? | 401: no sé quién eres. 403: sé quién eres, pero no puedes |
| ¿Qué es un DTO? | Una clase que define qué datos entran o salen, separada de la tabla |
| ¿Qué es JPA? | La forma de guardar objetos Java en tablas sin escribir SQL |
| ¿Para qué sirve Docker? | Para tener la misma base de datos en cualquier equipo con un comando |
| ¿Qué es Swagger? | Una página que documenta la API y permite probarla |
| ¿Qué le falta para producción? | HTTPS, claves reales, cerrar Swagger y migraciones de base de datos. No hay pagos ni correos |

## 13. Qué estudiar según los commits

| Cuenta | Backend | Frontend |
|---|---|---|
| amindiaz | `comun`, `auth-service`, Docker y base | `proxy.js`, `servidor/`, sesión, roles, usuarios |
| francisscaorregoo-gif | `productos-service`, `inventario-service` | Catálogo, panel, inventario |
| estefaniiiaaa | `pedidos-service`, `contacto-service`, pruebas de integración | Pedidos, contacto, mensajes, pruebas web |

La presentación es individual: cada persona debería poder explicar los dos recorridos de la sección 8.

## 14. Plan de estudio

1. Leer las secciones 1, 3 y 4 y dibujar el diagrama de memoria.
2. Encender el proyecto y hacer la demostración de la sección 11.
3. Seguir el recorrido B abriendo cada archivo.
4. Estudiar tus carpetas.
5. Responder las preguntas de la sección 12 en voz alta.
