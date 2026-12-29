# LabSystem Operativo

Aplicación web de gestión de laboratorio con servidor Node.js, base SQLite persistente, interfaz en español y flujos conectados. El repositorio incluye código fuente, migración inicial, pruebas, contenedores y documentación.

## Inicio local

Requisitos

- Node.js 24 y npm.
- Una terminal y un directorio con permisos de escritura.

~~~bash
npm ci
npm run init -- --name "Mi laboratorio" --email "admin@miempresa.com" --admin-name "Administrador"
npm start
~~~

Introduce una contraseña de al menos 12 caracteres cuando se solicite. Abre http://127.0.0.1:3000 e inicia sesión con la cuenta creada. La base se guarda en `data/labsystem.sqlite`. No se incluyen credenciales predeterminadas.

Para personalizar la ruta o el puerto, copia `.env.example` a `.env` y edítalo. Cada inicialización crea una empresa independiente. El comando exige un correo que todavía no exista.

## Probar con datos ficticios

Usa una base separada. La carga demo está bloqueada cuando `NODE_ENV=production`.

~~~bash
LABSYSTEM_DB=./data/demo.sqlite npm run demo
LABSYSTEM_DB=./data/demo.sqlite npm start
~~~

En PowerShell define antes `$env:LABSYSTEM_DB="./data/demo.sqlite"` y ejecuta ambos comandos sin ese prefijo. El asistente pide una contraseña que se aplica a las cuentas de prueba. El administrador usa `admin@demo.invalid` y los demás perfiles usan `commercial@demo.invalid`, `lab@demo.invalid`, `quality@demo.invalid`, `inventory@demo.invalid` y `hr@demo.invalid`. El usuario demo contiene registros ficticios y una orden planificada.

## Primer recorrido

1. En Empresa, completa los datos de la organización. Registra personal en Asistencia y crea cuentas desde Usuarios y accesos.
2. En Ensayos, registra un método y valídalo. Registra la competencia del técnico para cada método y su vigencia.
3. En Inventario, registra equipos con su fecha de habilitación. En Ventas, crea servicios vinculados a métodos vigentes.
4. En Clientes, registra al cliente. Crea una cotización en Ventas, agrega servicios si corresponde y emítela. Registra la aceptación con su evidencia.
5. Abre la cotización aprobada y crea una solicitud. Registra y confirma la recepción. El sistema crea las muestras y la custodia inicial.
6. Identifica cada muestra antes de asignarla. Crea una orden desde la recepción, selecciona técnico y métodos y programa un equipo habilitado.
7. Inicia la orden. Registra un ensayo por muestra y método, envíalo a revisión y solicita la revisión de la orden.
8. Una cuenta de Calidad distinta de quien registró o editó el ensayo aprueba el resultado o lo devuelve para corrección. Después se pueden emitir informes y constancias PDF.
9. Finaliza la orden. Registra movimientos de custodia o disposición cuando todos los ensayos de la muestra estén aprobados y sus informes emitidos.
10. En Ventas, registra facturas internas y pagos hasta cubrir el saldo. Consulta la auditoría desde Empresa.

El asistente de flujo y los detalles de cada registro muestran sus relaciones y acciones disponibles. Las reglas también se aplican en el servidor.

## Funcionalidad incluida

| Área | Operaciones |
| --- | --- |
| Ventas y clientes | Clientes, agenda, comunicaciones, servicios, cotizaciones con varias líneas, aceptación, facturas internas y cobros parciales. |
| Laboratorio | Solicitudes, recepción con observaciones, identificación de muestras, órdenes, programación, resultados por método, revisión independiente, informes y constancias PDF. |
| Custodia | Registro de responsable, ubicación, historial y disposición al finalizar el trabajo aprobado. |
| Ensayos y geotecnia | Métodos versionados, competencias, controles, capacitación, aptitud, ambiente, reactivos y registros de caracterización y análisis. |
| Compras e inventario | Solicitudes aprobadas o rechazadas, órdenes, recepción parcial, gastos, lotes por ubicación, entradas, salidas, traslados y mantenimiento de equipos. |
| Calidad | Documentos controlados, no conformidades, quejas, riesgos, auditorías y revisión de dirección. |
| Personal | Personal, turnos, asistencia, horas extra, periodos y aprobación de importes de planilla ingresados manualmente. |
| Administración | Cuentas y perfiles, cambio de contraseña, plantillas de texto versionadas para PDF, correlativos, alertas, auditoría y archivos adjuntos. |

Los PDF emitidos conservan su contenido y una huella SHA-256. Los adjuntos admiten PDF, PNG y JPEG de hasta 5 MB. La exportación CSV respeta el filtro visible.

## Verificación

~~~bash
npm run check
npm test
~~~

La prueba de integración inicia un servidor y una base temporal. Verifica el recorrido comercial y técnico, revisión, documentos, inventario, compras, permisos, aislamiento entre empresas, reintentos, conflictos de versión y respaldo.

## Despliegue con Docker

Requiere un servidor Linux con Docker Compose, un dominio propio y acceso entrante a los puertos 80 y 443. El DNS debe apuntar al servidor. Caddy gestiona HTTPS si el dominio y la conectividad permiten emitir el certificado.

1. Copia `.env.example` a `.env` y define `LABSYSTEM_DOMAIN=lab.tudominio.com`.
2. Construye e inicializa la empresa.

~~~bash
docker compose build
docker compose run --rm app node bin/manage.mjs init --name "Mi laboratorio" --email "admin@miempresa.com" --admin-name "Administrador"
docker compose up -d
docker compose logs --tail=100 app proxy
~~~

3. Abre el dominio HTTPS. Configura las cuentas y valida un recorrido completo en un entorno de prueba antes de incorporar datos reales.

El volumen `labsystem-data` conserva la base. La aplicación no publica su puerto directamente. Consulta [Operación y respaldos](docs/OPERACION.md) antes de usar datos reales.

## Publicar el código en GitHub

Crea un repositorio vacío en tu cuenta y ejecuta desde esta carpeta

~~~bash
git init -b main
git add .
git commit -m "Implementación inicial de LabSystem Operativo"
git remote add origin https://github.com/TU_USUARIO/TU_REPOSITORIO.git
git push -u origin main
~~~

Revisa `git status` antes del commit. `.gitignore` excluye bases, respaldos y secretos. GitHub Actions ejecuta las comprobaciones y pruebas en cada cambio. GitHub Pages no ejecuta el servidor ni la base de datos. El despliegue necesita un servidor con almacenamiento persistente.

## Alcance y validación

Esta implementación proporciona flujos operativos reales y persistencia para una instalación de un solo servidor. Antes de producción, el responsable debe validar los procedimientos, permisos, retención, seguridad y cálculos con datos representativos.

Las facturas son registros internos. No existe integración con la autoridad tributaria, pagos bancarios, firma digital, SSO o MFA. Geotecnia y planillas registran y aprueban datos introducidos por el usuario. No incluyen cálculos normativos o laborales automáticos. El modo sin conexión no está implementado. Los PDF no sustituyen una firma digital ni acreditan cumplimiento normativo.

Consulta [Arquitectura y reglas](docs/ARQUITECTURA.md), [API](docs/API.md) y [Operación](docs/OPERACION.md). No se ha realizado una certificación de seguridad ni una prueba de carga de producción.
