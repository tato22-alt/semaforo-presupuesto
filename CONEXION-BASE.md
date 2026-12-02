# Conexión con la base — qué cambió y por qué

Este documento registra las decisiones de la migración de `localStorage` a Supabase,
para quien retome este código después. La base es la del repo
`tato22-alt/semaforo-modelo-datos`, feature 001 (presupuesto) + 002 (numeración).

**Proyecto Supabase:** `osslhkvdclrbukjqwpnt` · **URL:** `https://osslhkvdclrbukjqwpnt.supabase.co`

La página requiere conexión a internet para funcionar. No hay modo sin conexión: la
numeración, el historial y el guardado dependen de la base. Decisión del dueño del
negocio: "casi siempre hay internet".

## Lo que se retiró, y por qué ya no hace falta

Estos cuatro mecanismos existían para proteger la numeración y el historial **dentro
de un navegador**. La base los reemplaza:

| Mecanismo retirado | Lo reemplaza |
|---|---|
| `maxEmitido` + compuerta de arranque ("¿primera vez o ya se usó?") | La base ya sabe en qué número va (arranca en 16000, nunca retrocede) |
| Bloqueo de segunda pestaña (`BroadcastChannel`) | Dos pestañas ya no pueden pedir el mismo número: cada una llama a la base, que entrega uno distinto por diseño (`nextval` no es transaccional) |
| Modo seguro por historial dañado en el navegador | El historial vive en la base, no en `localStorage` |
| Restaurar desde CSV | Era la vía de recuperación cuando el historial vivía en el navegador. Servía además para cargar historial en papel — eso es el bloque D de la spec (T011–T015), pausado a propósito por falta de datos históricos (hallazgo H16). Se puede reintroducir el día que ese bloque se retome |

**Se mantiene** la descarga de CSV como respaldo/planilla contable, ahora a partir de
lo que devuelve la base en vez de `localStorage`.

**Se retiró** "Borrar del historial" para los emitidos: un presupuesto con número es un
registro histórico y no se borra nunca (hallazgo H5 / RF-023). Lo que se puede descartar
es un **pendiente**, que nunca tuvo número (feature 006): la base lo permite con una
política restrictiva que sólo deja borrar filas sin número. Marcar un emitido como "no
concretado" se hace desde la ficha del historial (ver más abajo).

## Login

Sin sesión no se lee ni se escribe nada (RLS, T007/T008). Pantalla de email +
contraseña contra `/auth/v1/token?grant_type=password`. La sesión (access + refresh
token) se guarda en `localStorage` y se renueva sola cuando falta menos de un minuto
para que venza. Si el refresco falla, vuelve a pedir login.

Sin red, ni el login ni ninguna llamada muestran el texto crudo del navegador ("Failed
to fetch", en inglés): avisan "Sin conexión. Revisá internet y probá de nuevo", y el
botón de entrar no queda trabado. La contraseña equivocada dice "Email o contraseña
incorrectos" en vez del "Invalid login credentials" que contesta Supabase.

Al cerrar sesión con algo sin guardar, se avisa y la hoja queda en blanco: el que entra
después no ve lo de otro (RF-707). Lo mismo si la sesión vence y entra otra persona; si
vuelve a entrar la misma, encuentra todo como estaba.

Usuarios ya dados de alta y confirmados por el dueño del negocio — esta página no
tiene alta de usuarios, eso se hace desde el panel de Supabase.

## Numeración

El número se pide con `fn_proximo_numero_presupuesto()` **recién al guardar**, no al
abrir la herramienta ni al empezar un presupuesto en blanco. Hasta entonces la hoja
muestra `N° —`.

Esto es a propósito y corrige la primera versión, que lo pedía al abrir: como cada
llamada gasta el número para siempre (RF-020/RF-103), abrir la página tres veces sin
guardar nada dejaba tres números quemados. La garantía de la base no cambia — un
número pedido no se reutiliza — pero pedirlo tarde hace que sólo se gasten números
para presupuestos que de verdad se guardan. Dentro del guardado se pide después del
cliente y el vehículo, así un fallo en esos pasos tampoco lo gasta.

Un guardado que falla después de pedirlo sí deja el número quemado: eso es correcto y
es justo lo que RF-020 pide.

## Guardado — cuatro llamadas, no una transacción

Guardar un presupuesto nuevo hace, en orden:

1. `POST /rest/v1/clientes` (o `PATCH` si ya existe `id_cliente`, al reeditar).
2. Buscar `vehiculos` por `patente_norm`; si no existe, `POST`. Si existe, `PATCH` con
   el cliente de este presupuesto como `id_cliente_ultimo` (y la descripción y el chasis,
   si se cargaron), salvo al corregir uno ya emitido. Si la patente está vacía, se guarda
   sin vehículo.
3. Pedir el número (sólo si es nuevo) y `POST /rest/v1/trabajos` con él — o `PATCH`
   si es una reedición, que conserva el número que ya tenía. El `PATCH` pide la fila de
   vuelta: PostgREST contesta bien aunque no cambie nada, y si no vuelve ninguna es que
   el pendiente lo descartaron desde otro lado. Se avisa y lo cargado queda como nuevo.
   Al emitir un pendiente, el número se pide **después** de ese `PATCH` (y se graba con
   un segundo `PATCH` filtrado por `numero_presupuesto=is.null`): si el pendiente ya no
   existía, no se gasta ningún número. Antes se pedía primero y quedaba un hueco.
4. Reemplazar `trabajo_items`: `DELETE` de los existentes (si había) + `POST` de los
   actuales.

Agruparlas en una sola operación atómica es orquestación, y la constitución de la base
la deja fuera de ese repositorio (hallazgo H4) — le toca a esta página, y esto es lo
que hace. Si un paso falla después de que otro ya escribió, no hay rollback real:
- Un cliente o vehículo huérfano (se creó pero el presupuesto no) es inofensivo, sólo
  basura de datos maestros.
- Un presupuesto sin renglones (el `trabajo` se guardó pero fallaron los `items`) es
  recuperable: el número no se pierde, se reabre desde el historial y se vuelve a
  guardar.

Cada paso que falla se lo dice a quien está cargando, con el número de presupuesto de
por medio si ya se asignó, para que sepa qué reabrir.

## N° de chasis y observaciones (feature 004)

El presupuesto dejó de pedir la dirección del cliente y pide el **número de chasis**, con
un renglón de **observaciones** debajo. No fue un cambio de rótulo: son columnas nuevas
(`vehiculos.chasis`, `trabajos.txt_chasis`, `trabajos.observaciones`), porque seguir
escribiendo en `clientes.direccion` habría guardado chasis como domicilios.

Ninguno de los dos es obligatorio. El chasis se propone solo cuando el auto ya estuvo,
igual que el cliente. `clientes.direccion` sigue existiendo y la aplicación El Semáforo
puede usarla; esta herramienta ya no la escribe.

**El CSV cambió de columnas:** `direccion` pasó a `chasis`, y se agregó `observaciones`.

## Campos obligatorios (RF-024)

La base los reporta pero no los exige (`vw_presupuestos_incompletos`). Esta página sí
los exige antes de guardar: fecha, cliente (nombre y teléfono) y mano de obra mayor a
cero. Los renglones de repuestos, el chasis y las observaciones son opcionales.

## Formato de patente (RF-022)

La base normaliza y valida el formato (anterior a 2016 o Mercosur) pero no bloquea
nada — es una función de apoyo para que la aplicación avise. Esta página avisa (no
bloquea) si la patente cargada no encaja en ninguno de los dos formatos.

## Historial

Se lee de `vw_presupuestos` (últimos 200, o los que coincidan con la búsqueda). Al abrir
un presupuesto del historial para reeditarlo se trae también `trabajo_items` con una
segunda consulta.

## Descarga de CSV

No sale de `vw_presupuestos` como la lista: es **una consulta contra la tabla `trabajos`**
con `trabajo_items`, `clientes` y `vehiculos` embebidos. Antes eran dos pasos —el
historial y después un `pedirTrabajo()` por cada fila, hasta 201 pedidos desde un
celular— y heredaba el tope de 200 de la lista: pasado ese número, el CSV salía
recortado sin decirlo.

Va contra la tabla porque embeber necesita las claves foráneas, y ésas son de la tabla.
Lo que la vista deriva se arma igual que ella (migración `20260919120000`):
`cliente_actual` es `clientes.nombre`, `patente_norm` es `vehiculos.patente_norm`, y el
total es la suma de los renglones más `monto_mano_obra`. Es un derivado por presupuesto,
la misma cuenta que la página hace al guardar — no un agregado como el resumen mensual
que se retiró (ver más abajo).

Se pide **por tandas de 500**, porque Supabase corta cada respuesta en `max-rows` (1000
de fábrica) sin dar error. La primera tanda pide `Prefer: count=exact`; si al final no
llegaron tantos presupuestos distintos como dijo la base, no se descarga nada y se
avisa. Hasta 500 presupuestos es una sola consulta.

Antes de este cambio las columnas `subtotal_repuestos` y `monto_mano_obra` salían
vacías y faltaba el renglón de mano de obra: la consulta del historial no traía esos
dos campos. Ahora salen.

## Ficha interna: lo que no se sabe al emitir

Dos datos del trabajo **no se conocen cuando se emite el presupuesto**, y uno de ellos
además no debe salir impreso:

- **Si el trabajo se concretó** (`no_concretado`). Se sabe días o semanas después.
- **Si fue particular o por seguro** (`origen`). El modelo ya lo declara "nulo al nacer"
  (RF-014), y además es información interna: el cliente no tiene por qué leer "siniestro"
  en su presupuesto.

Por eso no son campos del formulario. Se cargan **desde el historial**, con el botón
*Ficha* de cada fila, que abre un panel y guarda cada cambio en el acto con un `PATCH`
sobre `trabajos`. No toca el número, ni los renglones, ni nada de lo que se imprimió: el
papel que el cliente ya tiene sigue siendo válido.

En la lista quedan visibles como marcas, para ver de un vistazo cuáles no prosperaron y
cuáles fueron por seguro.

**Para qué sirve:** son los dos datos que permiten responder qué porcentaje de lo que se
cotiza se convierte en trabajo, y cuánto de la facturación depende de las aseguradoras.
Ninguna de las dos se puede reconstruir para atrás si no se registran cuando pasan.

## El alcance de esta herramienta, y dónde termina

**Esta herramienta emite presupuestos. Nada más.**

Todo lo que necesita para producir un presupuesto correcto —numerarlo, imprimirlo,
encontrarlo después, corregirlo, y anotarle los dos datos que se saben más tarde— entra
acá. Lo que agrega, compara o decide —cobranza, estado del auto, tableros, reportes— es
de la aplicación El Semáforo, que vive en otro repositorio y consume la misma base.

Hubo un resumen mensual acá y **se retiró a propósito**, por dos motivos:

1. "Cuántos emití y por cuánto" es una pregunta de gestión, no de emisión.
2. Sumaba los montos en el navegador. Si El Semáforo calculara lo mismo por su cuenta,
   habría dos definiciones del mismo número sin forma de saber cuál manda — exactamente
   lo que el principio III de la constitución existe para evitar. Cuando ese corte
   mensual haga falta, va como una vista en la base, con su spec, y los dos consumidores
   leen lo mismo.

**Y una línea que conviene no cruzar:** que El Semáforo no emita presupuestos. Emitir son
cuatro escrituras encadenadas sin transacción (hallazgo H4); esa lógica delicada
duplicada en dos aplicaciones termina comportándose distinto en cada una.

## Búsqueda y reconocimiento del vehículo

**Buscador.** Un número de hasta 9 cifras busca por `numero_presupuesto` (uno más largo
no entra en un integer y la base daría error); cualquier otro texto va contra
`cliente_norm` y `patente_norm` con `ilike`, normalizando en el navegador igual que lo
hace la base (sin acentos, mayúsculas, espacios colapsados). Los valores van entre
comillas dobles dentro del `or=(...)`: sin ellas, una coma daba error y un paréntesis
cortaba el filtro en silencio. Comprobado contra PostgREST 12.2.3. Pega contra el índice de
trigramas que existe desde el feature 001. Espera 300 ms entre teclas para no disparar
una consulta por letra, y descarta respuestas que llegan fuera de orden.

**Reconocimiento por patente (RF-012).** Al salir del campo patente, si el vehículo ya
existe se propone el último cliente conocido (`vehiculos.id_cliente_ultimo`, que el
modelo declara "sólo para proponerlo"). Sin esto, cada presupuesto creaba una ficha de
cliente nueva y en meses habría cuatro "Juan Pérez" que no son la misma persona — y
fusionar fichas mal no tiene vuelta atrás.

La regla al guardar es conservadora: se reusa esa ficha **sólo si el nombre en pantalla
sigue siendo el propuesto**. Si cambió —el auto se vendió— se crea una ficha nueva, para
no pisar el nombre del dueño anterior. Si se vuelve a pasar por el campo patente sin
cambiarla, la propuesta aceptada se conserva; y el borrador la guarda aparte, así al
recuperarlo sigue valiendo la misma regla. Todo eso está cubierto por
`pruebas/correr.js`.

## Qué falta (documentado en MANUAL y en `mejoras-futuras.md` de la base)

- Concurrencia: si dos personas reeditan el mismo presupuesto a la vez, gana el último
  que guarda — no hay bloqueo optimista. Sin uso real todavía para que esto importe.
