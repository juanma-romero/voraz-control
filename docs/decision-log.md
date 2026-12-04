# Registro de decisiones

**Formato append-only**: las entradas no se reescriben ni se borran; si una decisión se
revierte, se agrega una entrada nueva que la reemplaza y se referencia la anterior.

Cada entrada: **fecha · decisión · por qué · alternativa descartada**.

---

## 2026-10-07 — Hermes corre en local, no en la VM

- **Decisión**: el agente Hermes vive en la PC de desarrollo. Accede a la VM por SSH para
  diagnosticar, y los cambios viajan por Git.
- **Por qué**: la VM tiene 2 vCPU, 8 GB RAM (4 GB disponibles) y el disco al 85%, con 19
  contenedores de producción. Un contenedor de Hermes pide 2–4 GB de RAM y trae Chromium:
  competiría con el ERP. Además, un agente *dentro* de producción contradice la propia
  regla de "no tocar producción".
- **Descartado**: (a) Hermes en un contenedor en la VM — riesgo de desestabilizar el ERP y
  de llenar el disco; (b) backend de terminal remoto por SSH desde Hermes local — cada
  escritura del agente caería directo en producción.

## 2026-10-07 — MCP por API REST, no una app Frappe

- **Decisión**: la conexión de Hermes a ERPNext usa el MCP server que habla la **API REST**
  (`erpnext-mcp-server`, TypeScript), en lugar de instalar una app Frappe dentro del ERP.
- **Por qué**: ERPNext corre en **Docker** (`frappe_docker`), así que instalar una app
  implica reconstruir imágenes — con el disco al 85% eso es riesgoso y toca producción. La
  vía REST logra lo mismo sin modificar el ERP.
- **Descartado**: app nativa Frappe (mejores permisos por rol y audit log) — queda como
  alternativa futura si se necesita escritura con permisos finos.

## 2026-10-07 — El MCP arranca en solo lectura

- **Decisión**: exponer a la IA únicamente `get_doctypes`, `get_doctype_fields`,
  `get_documents`, `get_document` y `run_report`.
- **Por qué**: reducir superficie de riesgo. Las herramientas de escritura existen en el
  server pero quedan fuera de la whitelist hasta que se habiliten explícitamente.
- **Descartado**: exponer todo el catálogo del server.

## 2026-10-07 — Se rota la API key de ERPNext y se sacan los secretos del compose

- **Decisión**: rotar la API key/secret de ERPNext (estaba filtrada) y mover los secretos
  que estaban en texto plano en `docker-compose.yml` a `~/voraz/.env`.
- **Por qué**: la credencial se expuso en salidas de diagnóstico, y la integración corría
  con el usuario **Administrator** (el más privilegiado del ERP). Los valores salidos del
  compose fueron `MONGODB_URI`, `CHATWOOT_API_TOKEN` y `CHATWOOT_INBOX_IDENTIFIER`;
  verificados byte a byte (hash) después del cambio.
- **Descartado**: dejar el compose con valores inline y rotar después.

## 2026-10-07 — Al rotar credenciales de Frappe NO usar el ORM

- **Decisión**: las credenciales se escriben con `frappe.db.set_value` + 
  `set_encrypted_password`, y se verifican con `curl` antes de tocar los consumidores.
- **Por qué**: `generate_keys()` devuelve el secreto nuevo pero **el ORM no persiste los
  campos `read_only`**. El resultado fue un 401 para todas las credenciales y la integración
  caída. Usar `bench console` (IPython) además rompe al pegar bloques multilínea.
- **Descartado**: `generate_keys()` vía `bench console`.
- **Procedimiento completo**: `runbook.md` §6.

## 2026-10-07 — Se eliminan los usuarios `juanma` y `demian` de la VM

- **Decisión**: borrar esos dos usuarios con shell.
- **Por qué**: `juanma` era un duplicado del acceso del propio usuario, creado por un
  asistente anterior (tenía su clave local y aterrizaba en un home vacío en vez de
  `~/voraz`); `demian` era el usuario de su PC anterior. Ambos tenían `sudo` sin contraseña.
  Nada los referenciaba. Se conservó únicamente `ubuntu` (estándar de la imagen GCP, sin
  claves).
- **Descartado**: dejarlos "por si acaso".

## 2026-10-07 — La estructura local espeja la de la VM

- **Decisión**: `Documentos/voraz/` es el working copy del repo `voraz-control` (como
  `~/voraz/` en la VM) y `backend` se anida como `backend/backend`.
- **Por qué**: así el compose de producción y el override local usan **rutas idénticas** —
  cero divergencia y el compose puede versionarse. Se aceptó la fealdad del doble nivel a
  cambio de no tocar producción para arreglarlo.
- **Descartado**: mantener layouts distintos y un compose local aparte (dos fuentes de
  verdad).

## 2026-10-07 — La documentación se organiza por durabilidad, no por tema

- **Decisión**: reemplazar `memory-bank/` (secciones 01–06) y `SKILL.md` por `docs/` con
  `arquitectura.md`, `servicios.md`, `runbook.md`, `decision-log.md` y `backlog.md`, más
  `AGENTS.md` como puerta de entrada.
- **Por qué**: los documentos "de estado" hay que reescribirlos enteros para que sigan
  valiendo, y por eso se pudren (había una sección vacía desde 2025 y el índice apuntaba a
  una carpeta inexistente). Un registro append-only (`decision-log`) y un backlog no
  envejecen. Se elimina además la colisión de nombre `SKILL.md`, que confunde con las
  skills reales de Hermes.
- **Descartado**: seguir con el memory bank y "acordarse de actualizarlo".

## 2026-10-07 — Los Dockerfile se versionan

- **Decisión**: quitar `Dockerfile` de los `.gitignore` de `backend`, `erp-service` e
  `ia-service` y commitearlos.
- **Por qué**: estaban **solo en la VM**. Si se perdía la VM, se perdía la forma de
  construir los servicios.
- **Descartado**: dejarlos como archivos locales de cada servidor.

## 2026-10-07 — El MCP de `ia-service` es opcional

- **Decisión**: gatear el arranque del MCP con la variable `ENABLE_MCP` (por defecto
  encendido, apagado en local).
- **Por qué**: en local el MCP necesita el `build/` del server y un ERP real que no existen.
  Con el valor por defecto, producción no cambia de comportamiento.
- **Descartado**: desactivar el MCP solo en local con un parche aparte (divergiría el código).

## 2026-10-07 — La VM se sincroniza por pull, con respaldo previo

- **Decisión**: sincronizar la VM con `git pull --ff-only`, respaldando antes lo que no está
  versionado (`docker-compose.yml`, `.env`) y moviendo el compose a un lado durante el pull.
- **Por qué**: el commit entrante agrega un `docker-compose.yml` versionado y el de la VM
  estaba sin versionar: Git se niega a pisar archivos no rastreados. Con el respaldo previo
  se pudo verificar que el resultado era **idéntico** (mismo hash) y que producción no
  cambiaba.
- **Descartado**: forzar el checkout (habría pisado el compose de producción a ciegas).

## 2026-10-07 — Los cambios sueltos de `dashWhat2` van a una rama, no a `main`

- **Decisión**: los 4 archivos modificados a mano en la VM se guardan en la rama
  `respaldo-vm-dashwhat2`, publicada en GitHub. `main` se deja en el refactor que ya estaba
  en `origin` (d39b6bd).
- **Por qué**: son dos trabajos distintos. Lo de la VM son parches para que Baileys conecte
  desde ese servidor; lo de `main` es el refactor posterior del usuario. Meter lo de la VM en
  `main` habría pisado trabajo más nuevo.
- **Descartado**: commitear directo en `main` (perdía el refactor) o dejarlos sin commitear
  (se perdían en el próximo pull).

## 2026-10-07 — NO se rotan el token de Chatwoot ni la contraseña de MongoDB

- **Decisión**: no rotar esas credenciales; se elimina la tarea del backlog.
- **Por qué**: decisión explícita del usuario, que asume el riesgo. Los valores ya no están
  en texto plano en el `docker-compose.yml` (se movieron a `~/voraz/.env`).
- **Descartado**: rotarlas (requiere acceso a los paneles de Chatwoot y MongoDB Atlas).

## 2026-10-08 — Dos usuarios de integración en vez de `Administrator`

- **Decisión**: crear `vorazcde@gmail.com` ("integracion@", rol `Voraz Integracion`, con
  escritura) para `erp-service`, y `xjuanmax@hotmail.com` ("consulta@", rol `Voraz Lectura`,
  solo lectura) para el MCP. Los roles se definieron con `Custom DocPerm` sobre 22 doctypes.
- **Por qué**: `Administrator` es el usuario más privilegiado del ERP — una credencial filtrada
  daba control total (usuarios, configuración, todas las compañías). Con dos usuarios, la
  seguridad no depende solo de la whitelist de herramientas del MCP: **aunque la whitelist
  falle, el ERP rechaza la escritura por permisos**. Defensa en profundidad.
- **Descartado**: usar roles estándar (ninguno da solo-lectura de todo: `Auditor` cubre cuentas
  pero no ventas, y `Stock User` escribe en `Delivery Note`).
- **Nota**: se creó un `Custom DocPerm` por rol y doctype. Hay que recordar que **reemplaza** el
  set estándar — el primer intento rompió los permisos y hubo que revertir borrándolos.

## 2026-10-08 — Validación de teléfono al crear clientes

- **Hallazgo**: `erp-service` crea el `Customer` con `customer_name = <JID>`,
  `customer_type = Individual` y `mobile_no = <parte numérica del JID>`. ERPNext **valida que
  `mobile_no` sea un teléfono real** (`InvalidPhoneNumberError` → 417). Con un JID de prueba no
  numérico, la creación falla.
- **Implicancia**: los JID reales de WhatsApp son numéricos, así que funciona; pero cualquier
  JID no numérico (como los `@lid` de prueba) rompe la creación con un 417 confuso. Vale tenerlo
  presente al diagnosticar.

## 2026-10-08 — Verificación de los 4 flujos críticos

- **Decisión**: probar crear pedido → cobrar → entregar → cancelar contra producción con
  `integracion@`, usando un cliente de prueba y limpiando todo al final.
- **Resultado**: los 4 pasan. Cancelar un pedido **con factura y remito vinculados** da
  `LinkExistsError` (correcto): hay que cancelar los hijos primero (pago → factura → remito →
  pedido), y así funciona.
- **Por qué importa**: confirma que los permisos del rol nuevo alcanzan para toda la operación
  real, que era el riesgo de migrar desde `Administrator`.

## 2026-10-08 — El MCP del agente de WhatsApp, también de solo lectura

- **Hallazgo**: el MCP que levanta `ia-service` para el agente de WhatsApp devolvía **todas** las
  herramientas (`get_tools_schema()` no filtraba nada), incluidas las de escritura, y las corría
  con las credenciales heredadas de `erp-service/.env` (usuario de **escritura**). El LLM del
  agente tenía, por lo tanto, escritura latente sobre el ERP.
- **Decisión**: (a) que el MCP use las credenciales `MCP_ERPNEXT_API_*` (usuario de consulta), y
  (b) filtrar las herramientas a las 5 de lectura, con rechazo también en `call_tool()`.
- **Descartado**: apagar el MCP (`ENABLE_MCP=false`). El agente **sí** lo usa (en los logs hay
  consultas libres reales como *"ventas del mes octubre"*), y las nativas —`get_sales_summary`,
  `get_sales_by_product`, `get_pending_orders`, `calculate`— no cubren consultas arbitrarias.
- **Nota**: Hermes y `ia-service` usan **dos instancias distintas** del mismo
  `erpnext-mcp-server`, en máquinas distintas y para consumidores distintos (Hermes → el
  asistente; `ia-service` → el agente de WhatsApp). No comparten proceso ni credenciales.

## 2026-10-08 — Incidente: los roles nuevos dejaron sin permisos a los demás usuarios

- **Qué pasó**: al crear los roles `Voraz Lectura` / `Voraz Integracion` con `Custom DocPerm`, la
  cuenta de Juanma (`xjuanma.romerox@gmail.com`, Sales Manager y System Manager) perdió el acceso
  a **ventas, inventario y contabilidad**. Solo se notó cuando él lo reportó al entrar al ERP.
- **Causa**: en Frappe, si un DocType tiene **alguna** fila en `tabCustom DocPerm`, esa tabla pasa
  a ser la **única** fuente de permisos de ese DocType y `tabDocPerm` se ignora **para todos los
  roles**. Al escribir solo mis dos roles, quedaron sin permisos los demás. `Administrator` no se
  ve afectado (tiene bypass), por eso las pruebas —que corría como Administrator o como los dos
  usuarios nuevos— no lo detectaron.
- **Por qué se me pasó**: verifiqué la lectura de los usuarios nuevos y la escritura de
  `integracion@`, pero **nunca verifiqué que un usuario estándar siguiera teniendo acceso**. Ese
  es el chequeo que ahora hace `scripts/roles_erpnext.py` en su salida `VPZ_VERIF`.
- **Reparación**: `frappe.permissions.copy_perms(doctype)` por cada uno de los 22 doctypes —
  copia la matriz estándar a la custom (aditivo). Estado verificado después: Juanma recuperó todo,
  `consulta@` sigue solo-lectura, `integracion@` mantiene escritura.
- **Lección**: al personalizar permisos de un DocType hay que dejar la matriz **completa**
  (estándar + propio), que es lo que hace la UI de Frappe. Y al verificar permisos hay que
  incluir **siempre un usuario estándar**, no solo los que se están tocando.

## 2026-10-08 — La mensajería se prueba en local con simulador y mocks, sin Baileys ni ERPNext

- **Decisión**: en local **no** se corre `dashWhat2` (Baileys) y **no** se conecta ERPNext.
  En su lugar se agregaron tres piezas:
  - `backend/backend/tests/chat_simulator.html` — simulador de chat que arma el mismo payload
    que Baileys y lo postea a `POST /api/messages`. Tres modos: cliente (4 contactos), admin
    en su propio chat (comandos `/…`) y admin en el chat de un contacto (frases de agendado).
  - `tools/mock-erp/` — mock de `erp-service` con la misma superficie HTTP y estado en memoria.
  - `tools/mock-dashwhat/` — mock de `dashWhat2`: sirve el simulador y recibe los mensajes
    salientes que el backend manda al cliente/admin (`POST /send-message`), cerrando el loop.
- **Por qué**: probar el flujo completo (cliente → backend → IA → pedido → confirmación) sin
  una segunda sesión de WhatsApp —que invalidaría la de producción— y sin instalar ERPNext local.
- **Descartado**: (a) **empresa de prueba en el ERP de producción** — no aísla (misma base y
  mismo servidor), la integración **no envía `company`** (usaría la Company por defecto del
  usuario API), las cuentas contables están hardcodeadas a Voraz y `Custom DocPerm` es por
  DocType, no por empresa; (b) **ERPNext local** (frappe_docker) — pesado; queda reservado para
  cuando se necesite la semántica real del ERP.

## 2026-10-08 — Los artefactos de desarrollo local se versionan pero no afectan producción

- **Decisión**: el simulador y los mocks se versionan en `main` (repos `backend` y
  `voraz-control`), y no se crea una rama aparte.
- **Por qué**: producción usa **solo** `docker-compose.yml` y reconstruye los servicios que
  necesita; nunca referencia `tools/`, `backend/backend/tests/` ni `docker-compose.local.yml`.
  Los archivos llegan al disco de la VM pero son **inertes**. Es el mismo modelo con el que ya
  conviven `docker-compose.local.yml`, `dev.sh` y `.env.example`.
- **Refuerzo**: se agregó `.dockerignore` en `backend` para que `COPY . .` no cueza `tests/` ni
  `node_modules` en la imagen de producción.
- **Descartado**: rama `dev` separada — implicaría mover a una rama cosas que ya están en
  `main` (`docker-compose.local.yml`, `dev.sh`), dejando referencias colgando desde `main`;
  es una reestructura a analizar aparte, no un cambio lateral.
- **Alternativa futura**: `git sparse-checkout` en la VM para que esos paths ni siquiera
  existan en el disco de producción (hoy no hace falta: no afectan).

## 2026-10-16 — Eliminación de la rama `respaldo-vm-dashwhat2`

- **Decisión**: descartar y eliminar la rama `respaldo-vm-dashwhat2` del repositorio `dashWhat2`
  (local y remota origin).
- **Por qué**: se auditó el diff completo contra `main`. La rama contenía parches viejos hechos a
  mano en la VM (un `sed` en Dockerfile para Baileys y lógica inline) que quedaron completamente
  obsoletos tras el refactor modular de `main` (`messageParser.js`, tests, `.env`). Además contenía
  un `testo.txt` con credenciales de Cloudinary sin cifrar. La VM ya corre `main` de forma estable.
- **Descartado**: mergear cambios a `main` (habría reintroducido deuda técnica e invalidado el refactor).

## 2026-10-16 — Filtro dinámico de contactos operativos (proveedores, deliverys, familiares)

- **Decisión**: persistir los filtros de exclusión en la colección `filtered_contacts` de MongoDB y exponer gestión dinámica en `dashboard.vorazadmin.site` (pestaña «Filtros de Contactos») con sincronización reactiva hacia `dashWhat2` (Baileys) y validación de doble capa en `backend` (`POST /api/messages`).
- **Por qué**: antes los números a ignorar estaban hardcodeados en un `phones.json` dentro de `dashWhat2` que requería reiniciar el contenedor o editar archivos en la VM. Con este esquema, Juanma puede marcar un delivery, proveedor o familiar con 1 clic desde el dashboard web sin tocar código ni reiniciar contenedores, evitando ensuciar MongoDB (`chatsV2`), Chatwoot y el ERPNext con chats no comerciales.
- **Descartado**: filtrado únicamente en memoria o únicamente en Baileys (si Baileys reiniciaba o se desincronizaba, los mensajes llegaban al backend y se guardaban en Mongo).

## 2026-10-16 — Auditoría del payload de WhatsApp (P0 / Idea #20) e identidad `@lid` ↔ teléfono

- **Decisión**: La unificación de identidad entre WhatsApp, Chatwoot y ERPNext se basará en el par `@lid` ↔ teléfono provisto directamente por Baileys en `key.remoteJidAlt` con `addressingMode: 'lid'`. No se modifica el pipeline de recepción en `dashWhat2`/`messageParser.js`; la persistencia del par y metadatos se integrará en el backend y el nuevo modelo de MongoDB (`chatsV3`).
- **Por qué**: La auditoría empírica en producción (25/25 mensajes reales analizados mediante `[RAW-PAYLOAD]` y `[AUDIT-PAYLOAD]`) demostró que Baileys entrega consistentemente el par `@lid` (en `remoteJid`) y teléfono (en `remoteJidAlt`), y que dicho sobre llega 100% intacto a `POST /api/messages` del backend. La pérdida de identidad no ocurría en el transporte ni en el parseo, sino en la persistencia (`mongo.service.js:saveMessage()`), que descartaba el objeto `key`. No se pierde ningún mensaje de cliente.
- **Descartado**: (a) Reconstruir o alterar `dashWhat2` para inferir identidades; (b) Inferir el teléfono por scraping secundario o webhooks adicionales; (c) Descartar `@lid` (es el identificador nativo del protocolo de WhatsApp).

## 2026-12-03 — Se retira Google AI Studio como fallback de IA (incidente de facturación)

- **Decisión**: `ia-service` deja de usar Google AI Studio como fallback. La cadena queda
  **Groq (`openai/gpt-oss-120b`) → OpenRouter (`qwen/qwen3.8-flash`)** mediante
  `OPEN_ROUTER_API_KEY`. Se quita `google-genai` de `requirements.txt` y se elimina
  `GOOGLE_API_KEY` de los `.env` (local y VM).
- **Por qué**: el 1-dic-2026 el proyecto GCP **`dashwhat`** recibió **8.129 requests** a
  `generativelanguage.googleapis.com` (15:16–20:54 UTC), **1,41 M tokens de salida** en
  `gemini-4-neon` (847k), `gemini-4-carbon` (547k), `gemini-4-argon` (13k) y
  `gemini-4-hydrogen` (299), desde **7 regiones** distintas y con **1.665 respuestas 429**.
  Cloud Support lo reportó como *suspicious activity*. No fue nuestro tráfico: producción
  nunca llamó a Gemini (0 marcas en el log del contenedor desde el 21-oct), el modelo usado
  por `ia-service` era `gemini-flash-lite-latest`, y ninguna sesión de Hermes usó
  `provider=gemini` después del 19-oct. Se cierra la superficie: se **borraron las 2 API
  keys** de Gemini del proyecto, se **deshabilitó la API** `generativelanguage.googleapis.com`
  y finalmente se **eliminó el proyecto `dashwhat`** completo (no tenía instancias, discos,
  buckets, IPs, Cloud Run, Functions, SQL ni Scheduler: era un cascarón de una app anterior).
- **Presupuesto**: el presupuesto de alertas existente (`Alerta gasto`, USD 35) estaba
  **filtrado a un solo proyecto** (`projects/514943410003`), por eso el abuso en `dashwhat`
  no disparó ningún aviso. Se reemplazó por uno único de **USD 40 mensuales a nivel de toda
  la cuenta** (`Alerta gasto total (toda la cuenta)`) con umbrales 50%, 80% y 100% del gasto
  real más 100% del proyectado.
- **Descartado**: (a) rotar la key y seguir usando Gemini — el usuario no quiere depender de
  Google AI hasta cerrar el incidente; (b) dejarlo sin fallback — OpenRouter ya está pago y
  en uso en todo el stack, y cubre la disponibilidad cuando Groq falla.



