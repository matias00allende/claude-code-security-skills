---
name: ing-reversa
description: >
  Ejecuta ingeniería reversa completa de un sistema interno de la propia
  organización, con autorización: a partir del DNS o nombre de una plataforma
  resuelve el servidor real y extrae, en solo lectura, una copia documentada de
  código fuente y compilado, configuraciones, estructura SQL (esquema,
  procedimientos, triggers, vistas) con muestras anonimizadas y el mapa de
  componentes anidados (gateways, APIs, integraciones). Usar cuando el usuario
  diga "ingeniería reversa de", "haz ingeniería reversa a", "extrae el código
  fuente de", "documenta cómo funciona internamente", "quiero el código y la BD
  de", "analiza a fondo la plataforma", "reconstruye la lógica de negocio de".
  No usar para buscar vulnerabilidades (usar /auditar), para migrar o
  reescribir un sistema, ni sobre sistemas de terceros o sin autorización
  escrita de su dueño.
model: sonnet
disable-model-invocation: false
allowed-tools: Read Glob Grep Write Bash
---

# Ing-reversa - ingeniería reversa de sistemas internos

Objetivo: **$ARGUMENTS**

Sirve para documentar sistemas heredados cuyo código, base de datos o lógica de negocio no están documentados (proveedor que ya no existe, repositorio perdido, equipo que rotó). Todo el trabajo es de solo lectura.

Proyecto de trabajo: una carpeta dedicada, por ejemplo `ingenieria-reversa/`, con `sistemas/<NOMBRE>/` por cada sistema y un `REGISTRO-GLOBAL.md`. Si la carpeta tiene `CLAUDE.md`, leerlo antes de la Fase 1: sus reglas de gobernanza mandan sobre esta skill.

## Paso 0: objetivo y autorización

1. **Objetivo:** DNS o nombre del sistema. Si no está explícito, pedirlo.
2. **Alcance:** código, configuraciones, BD, integraciones o todo (por defecto, todo).
3. **Autorización:** confirmar que el sistema pertenece a la organización del usuario y que este tiene autorización vigente para acceder a él (dominios y rangos internos propios, según el inventario de servidores). Sin autorización vigente no se ejecuta ninguna fase contra servidores.
4. **Fuera del universo:** si el DNS resuelve a un dominio externo, un proveedor o una IP pública de terceros, detenerse y pedir autorización explícita del dueño.

## Fase 1: DNS a servidor

1. Resolver el DNS a IP (`nslookup` o `Resolve-DnsName`) y el PTR si aplica.
2. Cruzar la IP con el inventario de servidores de la organización y con la ficha de conocimiento de cada servidor, si existen.
3. Con coincidencia, pasar a la Fase 2. Sin coincidencia, registrar primero el servidor (fila en el inventario y ficha mínima). Nunca acceder a un servidor sin registrarlo.

Delegable a un subagente de un modelo económico, con verificación determinista: la IP resuelta debe existir en el inventario tras el cruce.

## Fase 2: reconocimiento

Leer completa la ficha del servidor: stack, rutas de despliegue, rol, forma de acceso ya documentada y hallazgos previos. Si el sistema ya tiene un análisis anterior, leerlo para no repetir el reconocimiento. Un dato histórico se verifica antes de darlo por vigente.

## Fase 3: acceso remoto de solo lectura

Usar el canal de menor privilegio que la organización ya tenga habilitado, en este orden de preferencia: ejecución remota administrada con un rol de solo lectura (por ejemplo AWS Systems Manager Run Command con rol asumido), luego SSH, luego WinRM. Si la cuenta usada tiene política de bloqueo por intentos fallidos, fijar antes un tope de intentos (por ejemplo, 2 por hora) y detenerse y reportar al alcanzarlo: bloquear una cuenta de servicio o de administración es un incidente.

## Fase 4: código fuente y compilado

Copiar el árbol completo (fuente y compilado: WAR, JAR, EXE, DLL, OCX) a `sistemas/<NOMBRE>/codigo-fuente/` y `sistemas/<NOMBRE>/codigo-compilado/` por el canal de la Fase 3.

Delegable con verificación determinista: comparar el conteo de archivos copiados con el listado remoto (`find` o `Get-ChildItem -Recurse`). Si no coincide, reintentar solo los faltantes.

## Fase 5: decompilación

- **Java, dos pasadas.**
  1. `javap -c -p` sobre los `.class` hacia `decompilado/`: confirma la existencia exacta de métodos y firmas. Si se ejecuta en el servidor, escribir la salida en ASCII (`Out-File -Encoding ascii`) antes de bajarla.
  2. **CFR** hacia `decompilado-cfr/`: código `.java` de alto nivel con anotaciones (`@RequestMapping`, `@Value`, `@Autowired`). Guardar el jar de CFR en `tools/` del proyecto y pasar su ruta de forma explícita a cualquier subagente; si no la recibe, degrada a `javap`.
     - Reempaquetar solo `BOOT-INF/classes` (sin `BOOT-INF/lib`) con `jar cf <servicio>-classes-only.jar .`, para evitar el ruido del cargador de Spring Boot.
     - En Windows con Git Bash, copiar ese jar a `/tmp/` antes de invocar CFR: con rutas largas de Windows o con un directorio como entrada falla.
     - `java -jar <cfr.jar> /tmp/<servicio>-classes-only.jar --outputdir sistemas/<NOMBRE>/decompilado-cfr/<servicio> --silent true`
  - `javap` sin `-v` no revela rutas HTTP: no declarar rutas "inferidas por nombre" si CFR puede confirmarlas.
- **.NET:** ILSpy o Ghidra. **Nativo:** Ghidra. **VB6:** VB Decompiler (P-Code a BAS) y Ghidra para Native Code.

Que el servidor no tenga un repositorio Git bloquea el historial y los comentarios, no la lógica de negocio: CFR la reconstruye desde los `.class` ya extraídos. No declarar "código fuente bloqueado por entorno" sin haberlo probado. Un bloqueo real de herramienta se documenta; nunca se omite en silencio.

## Fase 6: configuraciones

Copiar los archivos relevantes (`web.config`, `.env`, `application.properties`, `server.xml`, etc.) a `sistemas/<NOMBRE>/configuraciones/` **con los valores secretos enmascarados al extraer** (contraseñas, tokens, claves, cadenas de conexión con contraseña, llaves privadas: reemplazar el valor por `***ENMASCARADO***` antes de escribir a disco, nunca después). Si la carpeta de trabajo se sincroniza con un servicio en la nube, un secreto en claro quedaría replicado fuera del equipo. Por cada credencial enmascarada anotar en `docs/credenciales-detectadas.md` archivo, línea, tipo y sistema que la usa, sin el valor. Toda credencial encontrada se **marca para rotación**: se entrega la recomendación al usuario. No se reutiliza, no se copia a la memoria del agente ni al chat, y no se rota de forma autónoma. Si el análisis exige el valor real, pedir autorización al usuario y guardarlo fuera de cualquier carpeta sincronizada.

## Fase 7: base de datos

Por cada motor detectado:

1. DDL completo de tablas, vistas, constraints e índices a `bd/esquema/`.
2. Cuerpo de procedimientos almacenados a `bd/procedimientos/` y de triggers a `bd/triggers/`.
3. Pocas filas de muestra por tabla clave a `bd/muestras-anonimizadas/`, **anonimizando al extraer** (números de identificación, nombres, direcciones, salud, montos identificables, credenciales). Ninguna fila se escribe a disco sin anonimizar, ni de forma temporal.
4. Consultas detectadas en el código a `bd/queries-detectadas.md`.
5. **Grafo de dependencias, solo si la BD es compleja** (más de 15 objetos entre tablas, procedimientos, triggers y vistas, o más de un motor o esquema): una herramienta de grafo de código que trabaje en local sobre los `.sql` extraídos, sin backend LLM y sin enviar nada a servicios externos. Nunca apuntarla a `bd/muestras-anonimizadas/` ni darle una cadena de conexión, que abriría una conexión directa fuera del canal de solo lectura. Guardar el grafo dentro de `bd/`.

## Fase 8: componentes anidados

Detectar en código y configuraciones las referencias a gateways, APIs, colas, descubrimiento de servicios, SSO, CORS y puertos internos, aquí para mapear, no para buscar vulnerabilidades. Por cada componente que sea otro sistema interno, repetir las fases 1 a 7 y documentar el árbol en `docs/integraciones.md`.

## Fase 9: síntesis

En `sistemas/<NOMBRE>/docs/`:

- `arquitectura.md`: diagrama (ASCII sirve) y capas.
- `logica-negocio.md`: casos de uso y reglas por módulo, pantalla o procedimiento (resumen ejecutivo, arquitectura, tablas una por una, catálogos, reglas de negocio con su cobertura).
- `integraciones.md`: mapa de componentes anidados.
- `mapa-cobertura.md`: Verificado, Inferido o Pendiente por dimensión (código, configuración, BD, integraciones).
- Con grafo: los hallazgos citando `archivo:línea`, como Verificado solo si se confirmaron contra el SQL real.

Al sintetizar código decompilado, no leer todo: primero Grep estructural de firmas y anotaciones, y Read completo solo de las clases de servicio y controladores. Leer todo agota el contexto con getters y setters.

Escalar a un modelo de mayor capacidad solo el análisis de lógica de negocio compleja o el mapeo de integraciones no trivial.

## Fase 10: cierre

1. Actualizar `REGISTRO-GLOBAL.md` del proyecto (estado, cobertura, ruta).
2. Actualizar la ficha del servidor con rutas, stack y accesos descubiertos.
3. Los hallazgos de seguridad van al registro de hallazgos de seguridad de la organización, separados de esta documentación.
4. Dejar anotado el estado y los pendientes, sin datos personales ni credenciales.

## Reglas críticas

- **Cero escritura en el sistema objetivo** (`Set-*`, `New-*`, `Remove-*`, `INSERT`, `UPDATE`, `DELETE`, `DROP`, copiar archivos hacia el servidor). Solo se escribe en `sistemas/` del proyecto de trabajo.
- **Ningún dato real sin anonimizar**, ni de forma temporal.
- **Nunca "100 % documentado"** con fases bloqueadas o pendientes: distinguir Ejecutado, Bloqueado por herramienta y Bloqueado por entorno.
- **Hallazgos de seguridad separados** de la documentación de funcionamiento.
- **Lo extraído no sale del proyecto:** no se sube a servicios externos.

## Troubleshooting

**El DNS no resuelve a una IP conocida:** consultar el DNS interno o pedir al usuario la IP o el nombre del servidor. No asumir que el sistema no existe.

**La ejecución remota responde `AccessDenied`:** casi siempre el comando se envió con la identidad equivocada en vez del rol previsto, o con un cliente desactualizado. Corregir eso antes de reintentar y confirmar que el fallo no consumió un intento de una cuenta con bloqueo.

**CFR falla con `Acceso denegado` o `ConfusedCFRException`:** se le pasó un directorio o una ruta larga de Windows. Reempaquetar las clases en un jar y copiarlo a `/tmp/`.

**Stack sin decompilador disponible:** registrarlo en `docs/mapa-cobertura.md` como "Bloqueado por herramienta".

**Aparece una fila con posible dato personal al extraer muestras:** anonimizar o excluir antes de escribir. Nunca escribir primero y anonimizar después.
