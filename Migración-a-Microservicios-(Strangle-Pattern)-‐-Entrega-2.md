# Migración a Microservicios (Strangle Pattern) ‐ Entrega 2

## Matriz de Desición

|                  | Peso | Cuenta: Puntaje | Cuenta: Peso | Notificadores: Puntaje | Notificadores: Peso | Reserva: Puntaje | Reserva: Peso |
|------------------|-----:|----------------:|-------------:|-----------------------:|--------------------:|-----------------:|-------------:|
| Frecuencia de Cambio     | 4    | 2               | 8            | 4                      | 16                  | 8                | 32           |
| Consumo de Recursos        | 2    | 2               | 4            | 3                      | 6                   | 7                | 14           |
| Acoplamiento a la Base de Datos     | 3    | 4               | 12           | 7                      | 21                  | 9                | 27           |
| **TOTAL**        |      | **Flask**        | 24       | Django             | 43              | Django       | 73      |

Para elegir que proceso íbamos a trabajar en este proyecto decidimos otorgar un peso base a cada una de las categorías en las que calificaríamos cada modulo, así resaltando las que consideramos mas urgentes para el funcionamiento del programa, posterior a esto cada una de los módulos fue calificado con una puntuación del 1 al 10 en base a cada categoría y el resultado de la multiplicación con el peso que le habíamos dado a esa tarea quedaría guardada en la columna de "Peso" y al final se sumarían estos pesos para determinar su urgencia, aquel que sacara una menor puntuación seria la elegida a migrar a microservicio.
Asi de este modo determinamos que **Cuenta** seria la opción mas acertada para realizar la migración, debido a su peso e importancia actual dentro del sistema y su necesidad de cambios estructurales en su funcionamiento, por lo que aprovechariamos para realizar estos cambios y gestionar su alto flujo dentro del proyecto actual.



Diagramas:

Antes(monolito)
<img width="1002" height="217" alt="image" src="https://github.com/user-attachments/assets/f05e48fb-5702-4c21-91ff-178b5f4c72c6" />

Despues(Strangler Pattern)
<img width="1002" height="537" alt="image" src="https://github.com/user-attachments/assets/c768812c-d708-465c-832f-1b24a5100bca" />

Fluho de una peticion de login:
<img width="992" height="568" alt="image" src="https://github.com/user-attachments/assets/a4444f9c-35e0-4d4d-b3af-086b7f8dae6a" />

Separación técnica

### 4.1 Microservicio Flask (`cuentas_service/`)

El servicio replica las mismas capas que tenía la app Django original:

| Capa | Archivo | Responsabilidad |
|---|---|---|
| Rutas / HTTP | `app.py` | Orquesta: valida entrada, delega al servicio y serializa a JSON |
| Validación | `validators.py` | Reglas equivalentes a los serializers de Django (correo institucional, contraseña ≥ 8, coincidencia) |
| Negocio | `service.py` | `AutenticacionService`: registro, autenticación, emisión y verificación de JWT |
| Datos | `repository.py` | Acceso a la tabla `auth_user` |
| Seguridad | `security.py` | Hashing PBKDF2-SHA256 compatible con el de Django |
| Errores | `errors.py` | Jerarquía de errores de dominio → respuestas JSON |
| Configuración | `config.py` | Variables de entorno |

#### Endpoints

Todos los endpoints reciben y responden **JSON** y están publicados detrás de Nginx en `/api/v2/cuentas/`.

| Método | Ruta pública | Descripción | Códigos |
|---|---|---|---|
| `GET` | `/api/v2/cuentas/health` | Healthcheck | 200 |
| `POST` | `/api/v2/cuentas/registro` | Crea la cuenta y devuelve usuario + token | 201, 400, 409 |
| `POST` | `/api/v2/cuentas/login` | Autentica y devuelve usuario + token | 200, 400, 401 |
| `POST` | `/api/v2/cuentas/logout` | Stateless: el cliente descarta el token | 200 |
| `GET` | `/api/v2/cuentas/perfil` | Datos del usuario (header `Authorization: Bearer <token>`) | 200, 401 |

### 4.2 Contenedorización (Docker)

**`cuentas_service/Dockerfile`** (independiente del Dockerfile de Django):

- Imagen base `python:3.12-slim`.
- Instala solo `Flask`, `PyJWT` y `gunicorn` (`requirements.txt` propio).
- Se ejecuta con un **usuario no root** (`appuser`).
- Arranque: `gunicorn --bind 0.0.0.0:5000 --workers 2 --timeout 60 app:app`.

**`docker-compose.yml`** levanta tres servicios:

| Servicio | Build | Puerto | Notas |
|---|---|---|---|
| `django` | `Dockerfile` (raíz) | `8000` (solo interno, `expose`) | Monolito. Variables `DJANGO_DB_PATH`, `NOTIFICADOR_MODE` |
| `cuentas` | `./cuentas_service` | `5000` (solo interno, `expose`) | Microservicio Flask. Variables `CUENTAS_DB_PATH`, `CUENTAS_SECRET_KEY`, `CUENTAS_DOMINIO`, `CUENTAS_PBKDF2_ITERATIONS` |
| `nginx` | `nginx:1.27-alpine` | `8080:80` (único puerto expuesto al host) | Monta `nginx.conf` en modo solo lectura |

Ni Django ni Flask se exponen directamente al exterior: **todo el tráfico entra por Nginx**. Ambos servicios montan el mismo volumen (`./:/data`) para compartir `db.sqlite3`.

### 4.3 Orquestación del tráfico (Nginx)

```nginx
upstream django_backend {
    server django:8000;
}

upstream cuentas_backend {
    server cuentas:5000;
}

server {
    listen 80;
    server_name _;

    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    # Funcionalidad estrangulada -> Flask
    location /api/v2/cuentas/ {
        proxy_pass http://cuentas_backend/;
    }

    # Rutas antiguas -> Django
    location /api/v1/ {
        proxy_pass http://django_backend;
    }

    # Monolito legacy (web, admin, reservas, notificaciones)
    location / {
        proxy_pass http://django_backend;
    }
}
```

> **Detalle clave:** el `/` final en `proxy_pass http://cuentas_backend/;` hace que Nginx **elimine el prefijo** `/api/v2/cuentas/` antes de reenviar. Por eso Flask define rutas simples (`/login`, `/registro`, `/perfil`) y no necesita conocer su prefijo público.

### 4.4 Compatibilidad con el monolito

Para que la migración sea transparente, Flask y Django **comparten la tabla `auth_user`** y el mismo algoritmo de hash:

- Flask genera hashes en formato `pbkdf2_sha256$<iteraciones>$<salt>$<hash>` idéntico al de Django, con 1.500.000 iteraciones (valor por defecto de Django 6.1).
- Una cuenta creada desde Flask puede iniciar sesión en Django (y viceversa).
- `Notificaciones` conserva su FK a `AUTH_USER_MODEL` sin cambios.

---

## 5. Impacto esperado

| Aspecto | Impacto |
|---|---|
| **Rendimiento** | El hashing PBKDF2 (CPU intensivo) deja de competir con las reservas por los workers de Django. |
| **Resiliencia** | Una caída o saturación de `cuentas` no tumba el monolito; los errores se devuelven como JSON estructurado (400/401/409/500). |
| **Escalabilidad** | El servicio de cuentas puede escalarse de forma independiente (más workers o réplicas) sin escalar todo el monolito. |
| **Mantenibilidad** | Código, dependencias (`Flask`, `PyJWT`) y Dockerfile propios; se puede desplegar sin reconstruir Django. |
| **Evolución** | Abre la puerta a migrar progresivamente otros módulos con el mismo patrón (agregando un `location` en Nginx). |

### Riesgos y trade-offs (cuestiones que reconocemos)

- **Base de datos compartida.** Ambos servicios escriben en el mismo `db.sqlite3`. Es la forma más simple de convivir durante la transición, pero acopla los datos (un cambio en `auth_user` afecta a los dos) y SQLite tiene bloqueos de escritura con alta concurrencia. El siguiente paso natural sería una base de datos propia para `cuentas` (o PostgreSQL).
- **Dos mecanismos de sesión.** Las vistas HTML de Django (`/cuentas/login/`) siguen usando sesiones; el microservicio emite **JWT** (HS256, 60 min por defecto). Mientras ambos convivan, el frontend debe decidir cuál usar. `Cuentas` en Django sigue activo hasta completar la transición (es lo que caracteriza al Strangler Pattern).
- **Logout stateless.** Con JWT, `logout` solo indica al cliente que descarte el token; no hay revocación en el servidor.
- **Secretos.** `CUENTAS_SECRET_KEY` tiene un valor placeholder por defecto; debe sobrescribirse mediante variable de entorno en producción.
- **Más infraestructura.** Un contenedor más que monitorear y un salto de red adicional (Nginx → Flask).







