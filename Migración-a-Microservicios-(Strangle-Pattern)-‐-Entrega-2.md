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






