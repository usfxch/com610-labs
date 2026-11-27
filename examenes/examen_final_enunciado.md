# Examen final — Trabajando en la Nube (COM610)

**Universidad San Francisco Xavier de Chuquisaca**  
**Docente:** Ing. Marcelo Quispe Ortega  
**Semestre:** 2/2026  
**Duración:** 6 horas  
**Puntaje:** 100 puntos

## Indicaciones generales

- El examen es individual. Elige y resuelve **solo uno** de los dos ejercicios, según tu acceso a AWS y el crédito disponible en tu cuenta:
  - **Ejercicio 1 — Sin AWS:** para quien no tiene acceso a AWS o ya no cuenta con crédito suficiente.
  - **Ejercicio 2 — Con AWS:** para quien tiene acceso y crédito suficiente para crear los recursos indicados.
- Ambos ejercicios tienen la misma ponderación y exigen una solución funcional, documentación técnica y evidencias. La dificultad corresponde a un examen final e integra contenidos de los temas 1 al 5.
- Crea un **repositorio privado** en GitHub. Al inicio de la evaluación, invita como colaborador a `marceloquispeortega@gmail.com` con permiso de lectura. Comprueba que el docente tenga acceso al repositorio; si la invitación queda pendiente, avísale antes de entregar. No publiques el repositorio.
- Entrega la URL del repositorio privado mediante el medio indicado por el docente. El repositorio debe permanecer accesible al docente durante la revisión.
- Incluye en la raíz un `README.md` con instrucciones para ejecutar, probar y revisar la solución, un `.env.example` con valores ficticios y una carpeta `evidencias/` con capturas legibles. No subas contraseñas reales, archivos `.env`, claves privadas, tokens ni datos personales sensibles.
- Usa Git durante el examen: realiza commits con mensajes descriptivos y conserva el historial. La solución debe poder iniciarse desde cero siguiendo el `README.md`.
- Si no puedes completar una parte por una limitación técnica, documenta el error, la causa y la solución que propondrías. La explicación no sustituye los componentes funcionales solicitados.

## Caso común: Mesa de ayuda universitaria

La universidad necesita una API para registrar solicitudes de soporte técnico. Implementa una entidad `tickets` con, como mínimo, estos campos:

| Campo | Tipo o regla |
|---|---|
| `id` | Identificador generado automáticamente |
| `titulo` | Texto obligatorio |
| `descripcion` | Texto obligatorio |
| `solicitante` | Texto obligatorio |
| `prioridad` | `baja`, `media` o `alta` |
| `estado` | `abierto`, `en_progreso` o `cerrado`; valor inicial `abierto` |
| `created_at` | Fecha y hora de creación |
| `evidencia_key` | Clave del objeto de imagen; opcional |
| `evidencia_tipo` | Tipo de contenido de la imagen; opcional |

La API debe ofrecer `GET /health`, `GET /tickets`, `GET /tickets/:id`, `POST /tickets`, `PUT /tickets/:id` y `DELETE /tickets/:id`. Valida que `titulo`, `descripcion` y `solicitante` no estén vacíos, y que `prioridad` y `estado` pertenezcan a los valores permitidos. Al crear un ticket, el estado inicial será `abierto`. Utiliza códigos HTTP apropiados y responde `404` cuando el ticket no exista. Puedes usar Node.js/Express u otra tecnología vista en el curso, siempre que respetes todos los requisitos de la ruta elegida.

Cada ticket puede tener como máximo una imagen opcional como evidencia del error. Añade `POST /tickets/:id/evidencias`, que recibe mediante `multipart/form-data` (campo `archivo`) una imagen JPEG, PNG o WebP de hasta 5 MB, y `GET /tickets/:id/evidencias`, que la recupera. Si el ticket ya tiene una imagen, responde `409`; si el ticket no existe o no tiene imagen, `GET` responde `404`. Valida el tipo real y el tamaño del archivo; responde `404` si el ticket no existe y `400` si el archivo no es válido. Guarda en la base de datos la clave del objeto y su tipo de contenido, no el contenido binario. Al eliminar un ticket, elimina también su imagen asociada del almacenamiento de objetos.

## Ejercicio 1 — Plataforma local sin AWS (100 puntos)

Construye y despliega la mesa de ayuda en un servidor Linux Ubuntu local o una máquina virtual. Esta ruta debe poder completarse sin una cuenta, crédito ni recursos de AWS.

En esta ruta, almacena las imágenes de evidencia en MinIO y accede a ellas únicamente a través de la API.

### Requisitos técnicos

1. **Linux y administración (15 puntos).** Usa una VM con Ubuntu Server o un servidor Linux disponible. Crea un usuario de despliegue sin usar la cuenta `root`, habilita acceso SSH con llave si el entorno lo permite y configura permisos adecuados para los archivos del proyecto. Instala o verifica Docker y Docker Compose. Documenta comandos de diagnóstico usados y cómo se inicia el servidor después de reiniciarlo.
2. **API, imágenes y contenedores (20 puntos).** Implementa la API del caso común y crea un `Dockerfile` y `.dockerignore`. Construye una imagen propia y ejecútala como contenedor. Incluye un endpoint `/health` que devuelva la versión y el nombre del contenedor que atendió la solicitud, para poder observar el balanceo. Admite como máximo una imagen opcional por ticket, según las rutas definidas en el caso común.
3. **Entorno multi-servicio, balanceo y persistencia (20 puntos).** Define `docker-compose.yml` con dos servicios de API (`api1` y `api2`) que ejecuten la misma imagen construida desde el proyecto, una base de datos PostgreSQL o MariaDB, Nginx como proxy inverso y MinIO ejecutado desde una imagen de contenedor. Configura redes para la comunicación entre servicios, un volumen con nombre para la base de datos y otro para MinIO, y un archivo de inicialización SQL. La base de datos y la API no deben publicar sus puertos al host. MinIO tampoco debe publicar su puerto de almacenamiento; si habilitas la consola administrativa, limítala a `localhost`. Configura Nginx para distribuir solicitudes entre `api1` y `api2`; solo Nginx debe publicar el puerto web. Demuestra que los tickets persisten al recrear los contenedores.
4. **CI y entrega de imagen (20 puntos).** Añade pruebas automatizadas para `/health`, creación válida, rechazo de datos inválidos y consulta de un registro inexistente. Las pruebas deben ejecutarse sin depender de una base de datos o un servicio MinIO de producción; puedes usar servicios efímeros para pruebas o dobles de prueba. Crea un workflow de GitHub Actions que ante `push` y `pull_request` instale dependencias, ejecute las pruebas y construya la imagen. Publica la imagen en GHCR o Docker Hub solo ante `push` a la rama principal, usando un secreto o token de GitHub Actions y una etiqueta asociada al commit. No incluyas credenciales en el repositorio.
5. **Despliegue y recuperación (10 puntos).** Despliega en el servidor local la imagen publicada usando Docker Compose. Si la imagen es privada, documenta cómo el servidor obtiene acceso al registro sin guardar el token en el repositorio. Documenta cómo actualizar a una nueva versión y volver a una versión anterior. Incluye una verificación de salud posterior al despliegue y configura el inicio automático de los contenedores.
6. **Almacenamiento de objetos, respaldo y recuperación (10 puntos).** Inicializa un bucket privado en el servicio MinIO del Compose y configura credenciales con permisos limitados a ese bucket. Guarda las capturas de error bajo un prefijo `tickets/` y los respaldos de la base de datos bajo `backups/`. Crea un comando o script que genere el respaldo y lo cargue al bucket. Restaura ese respaldo en una base de datos nueva y demuestra que los tickets y sus capturas siguen disponibles. Explica en `INFORME.md` cómo ejecutar el respaldo y la recuperación, y qué harías si el contenedor o el volumen original de la base de datos deja de funcionar.
7. **Entrega, README y evidencias (5 puntos).** Sigue las indicaciones generales y añade capturas de la VM/SSH, los contenedores, la persistencia, pruebas y workflow exitoso. Oculta IPs o datos sensibles cuando corresponda.

### Evidencias mínimas

- `docker compose ps` mostrando los servicios activos y una respuesta de `GET /health`; incluye evidencia de que Nginx distribuye solicitudes entre ambas instancias de API.
- Operaciones de creación, consulta, actualización y eliminación de tickets; prueba de validación y persistencia tras recrear contenedores.
- Carga y recuperación de una captura de error asociada a un ticket; el archivo debe permanecer privado y servirse mediante la API.
- Resultado de las pruebas y ejecución exitosa del workflow en GitHub Actions.
- Configuración o evidencia del usuario Linux, permisos y acceso SSH disponibles en el entorno.
- Bucket privado en MinIO, respaldo cargado y evidencia de que los datos se recuperaron en una base de datos o volumen nuevo.

## Ejercicio 2 — Plataforma desplegada en AWS (100 puntos)

Construye y despliega la mesa de ayuda utilizando AWS. Usa una sola región y etiqueta los recursos con `COM610`, tu nombre o iniciales y `examen-final`. Mantén el costo controlado: elige los tamaños más pequeños disponibles, evita recursos redundantes y elimina los recursos facturables al terminar la evaluación, salvo que el docente indique otra cosa.

### Requisitos técnicos

1. **Linux, EC2 y red segura (15 puntos).** Selecciona una región y zona de disponibilidad en la consola de AWS, crea una instancia EC2 Linux y administra el servidor por SSH. Usa un grupo de seguridad que permita SSH solo desde tu IP pública y HTTP/HTTPS según tu publicación. Instala Docker/Compose y ejecuta la aplicación con un usuario no root. No expongas directamente a Internet el puerto de la API ni el de la base de datos.
2. **API, RDS y persistencia (25 puntos).** Despliega la API del caso común en EC2 y utiliza una base de datos MySQL o MariaDB en Amazon RDS. Coloca EC2 y RDS en la misma VPC. Deshabilita el acceso público de RDS y permite el puerto 3306 únicamente desde el grupo de seguridad de EC2. Incluye `db.sql` para crear el esquema en RDS, usa consultas parametrizadas o el mecanismo seguro equivalente, guarda la configuración de conexión en el servidor fuera del repositorio y verifica la persistencia de operaciones CRUD. Implementa las rutas de evidencia del caso común y guarda en RDS la clave y el tipo de contenido de cada imagen.
3. **Proxy, imagen y contenedores (15 puntos).** Empaqueta la aplicación en una imagen Docker y define `docker-compose.yml` para ejecutar la API y Nginx en EC2. Nginx debe ser el único servicio que publique el puerto web; la configuración de RDS se inyecta en la API desde el entorno del servidor. La API puede ejecutarse en una instancia; documenta cómo el ALB y el ASG asumirían el balanceo y escalado en la arquitectura propuesta. La respuesta de salud debe mostrar la versión desplegada.
4. **S3, IAM y distribución (10 puntos).** Crea un bucket S3 privado para las imágenes de evidencia bajo el prefijo `tickets/` y los respaldos de la base de datos bajo `backups/`. La API debe guardar y recuperar las imágenes a través de S3 sin hacer público el bucket. Mantén bloqueado el acceso público y concede al rol IAM de EC2 únicamente los permisos necesarios sobre ese bucket. Sube un respaldo y verifica que se puede recuperar. En `INFORME.md`, explica cómo CloudFront podría distribuir contenido estático sin hacer público el bucket; no es necesario crear una distribución de CloudFront durante el examen.
5. **CI/CD (20 puntos).** Añade pruebas automatizadas para `/health`, creación válida, rechazo de datos inválidos y consulta de un registro inexistente. Las pruebas deben ejecutarse sin conectarse a la base de datos de producción; usa servicios efímeros o dobles de prueba. Configura GitHub Actions para ejecutar pruebas y construir la imagen tanto ante `push` como ante `pull_request`. Publica la imagen en GHCR o Docker Hub solo ante `push` a la rama principal, etiquetada con el SHA del commit. El despliegue automatizado a EC2 debe depender de las pruebas y ejecutarse solo después de una publicación exitosa por `push` a la rama principal; un `pull_request` nunca debe publicar ni desplegar. Guarda credenciales del registro y de SSH en GitHub Secrets, y la configuración de RDS en el servidor, fuera de la imagen y del repositorio. Verifica `/health` después del despliegue y documenta el procedimiento de rollback.
6. **Elasticidad y balanceo (10 puntos).** En `INFORME.md`, presenta un diagrama de la extensión con ALB/ELB, grupo objetivo y Auto Scaling Group. Explica los grupos de seguridad entre balanceador, EC2 y RDS, los puertos y una política de escalado. No es obligatorio dejar un ALB/ASG activos al finalizar; si ya dispones de recursos adecuados y el crédito lo permite, puedes implementarlos y adjuntar evidencia en lugar del diseño.
7. **Entrega, README y evidencias (5 puntos).** Sigue las indicaciones generales e incluye capturas de EC2 y sus reglas, RDS no público y su regla de entrada, S3 privado, operaciones CRUD, carga y recuperación de una imagen por la API, pruebas y despliegue exitoso. Oculta identificadores de cuenta, IPs sensibles y cualquier secreto.

### Consideraciones de seguridad y costos

- No abras SSH (`22`) a `0.0.0.0/0`, ni publiques los puertos `3000` o `3306` a Internet.
- No uses claves de acceso de AWS con permisos generales si puedes usar un rol IAM. Para subir respaldos, limita el permiso al bucket creado para el examen.
- No subas al repositorio llaves `.pem`, certificados privados, archivos `.env`, tokens ni contraseñas. Usa `.env.example` con valores ficticios.
- Antes de terminar, guarda las evidencias y revisa EC2, RDS, volúmenes, IP elásticas, balanceadores, grupos de Auto Scaling, buckets y distribuciones que pudieran generar cargos. Elimina los recursos facturables que ya no necesites; si eliminas el despliegue, registra en el README su URL y aclara que dejó de estar activo. Conserva el código y las evidencias en GitHub.

## Distribución sugerida del tiempo

| Actividad | Tiempo |
|---|---:|
| Elegir ruta, crear repositorio privado e invitar al docente | 15 min |
| Diseñar arquitectura, estructura y plan de trabajo | 25 min |
| Implementar API, datos y validaciones | 90 min |
| Contenerizar y desplegar (local o AWS, según la ruta) | 90 min |
| Pruebas y workflow de CI/CD | 70 min |
| Evidencias, informe, revisión de seguridad y entrega | 70 min |
| **Total** | **6 horas** |

La distribución es orientativa y suma 6 horas. En las actividades de pruebas y despliegue, usa el tiempo correspondiente a la ruta elegida. Prioriza primero los requisitos obligatorios y luego las mejoras.

## Criterios generales de evaluación

Se aplicará la rúbrica de 100 puntos de la ruta seleccionada. En todos los criterios se valorará que la solución funcione, que pueda reproducirse siguiendo el README y que las evidencias permitan verificarla. Se descontarán puntos por secretos expuestos, puertos de bases de datos abiertos a Internet, ausencia de persistencia, workflows que no ejecuten las comprobaciones solicitadas o instrucciones que no correspondan con el contenido entregado.

## Entrega

Entrega la URL del **repositorio privado** de GitHub por el medio indicado en la evaluación. Antes de finalizar, confirma que `marceloquispeortega@gmail.com` aparece como colaborador invitado y que el repositorio contiene, según corresponda:

- Código fuente, `Dockerfile`, `.dockerignore`, `docker-compose.yml` y SQL de inicialización.
- Pruebas automatizadas, `package.json` y `package-lock.json` (si usas Node.js).
- Workflows dentro de `.github/workflows/` y `.env.example`.
- `README.md`, `INFORME.md` y la carpeta `evidencias/`.
- URL del servicio desplegado cuando aplique, resultados de verificación y explicación de rollback.

> **Importante:** la invitación al repositorio debe enviarse durante el examen para que el docente pueda revisar la entrega. No incluyas el correo del docente en archivos de configuración ni en los workflows.
