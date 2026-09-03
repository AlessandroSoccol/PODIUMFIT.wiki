# Primer entregable
 # Justificación de la estructura de carpetas

El proyecto está organizado como un **monolito modular por dominio (apps de Django)**, y dentro de cada app se aplica una ''separación por capas'' inspirada en Clean Architecture / arquitectura hexagonal ligera. El objetivo es que cada componente tenga una única responsabilidad y que las reglas de negocio no queden atadas ni a Django ni a HTTP.
```
PODIUMFIT/
├── PodiumFit/          # Proyecto raíz: settings, urls, wsgi/asgi
├── Cuentas/             # App: autenticación y gestión de usuarios
├── Reservas/            # App: núcleo del negocio (espacios e indumentaria)
│   ├── domain/           # Reglas de negocio puras
│   │   ├── reglas.py
│   │   └── builders.py
│   ├── infra/             # Adaptadores a infraestructura externa
│   │   └── factories.py
│   ├── models.py
│   ├── views.py
│   ├── services.py
│   ├── serializers.py
│   └── factories.py
└── Notificaciones/       # App: envío y persistencia de notificaciones
```

**Por qué esta división:**

- **Apps por dominio (`Cuentas`, `Reservas`, `Notificaciones`)**: cada una representa un límite de negocio claro (bounded context). `Reservas` no sabe *cómo* se envía una notificación, solo que existe un notificador; `Cuentas` no sabe nada de reservas. Esto permite evolucionar o incluso extraer cada app como servicio independiente en el futuro sin reescribir las demás.

- **`domain/` (reglas.py y builders.py)**: contiene las reglas de negocio puras, sin importar Django HTTP ni templates. `reglas.py` centraliza políticas como los límites de duración (`DURACION_MAXIMA_ESPACIO_HORAS`) o de cantidad por tipo de indumentaria (`LIMITES_CANTIDAD_INDUMENTARIA`), evitando que queden dispersas o duplicadas. `builders.py` usa el **patrón Builder** para construir una `ReservaEspacio` o `ReservaIndumentaria` paso a paso, validando cada precondición antes de persistir.

- **`services.py`**: capa de **casos de uso**. Orquesta al Builder, al modelo y al notificador, pero no conoce el request HTTP ni el template. Esto hace que la lógica sea reutilizable (por ejemplo, desde una futura API o una tarea programada) sin pasar por una vista.

- **`views.py`**: intencionalmente delgadas. Como indica el propio docstring del código, *"SOLO orquestan HTTP ↔ Service"*: reciben el request, delegan a un serializer para validar, piden al Factory el Service ya ensamblado y renderizan el resultado. Ninguna regla de negocio vive aquí.

- **`serializers.py`**: usa clases de Django REST Framework para validar y dar forma a los datos de entrada/salida, desacoplando el "shape" de los datos tanto del modelo de base de datos como del HTML.

- **`factories.py` / `infra/factories.py`**: aplican el **patrón Factory** para ensamblar dependencias (por ejemplo, qué `Notificador` usar según la variable de entorno `NOTIFICADOR_MODE`). Las vistas y servicios nunca instancian directamente sus dependencias, lo que facilita cambiar de implementación (mock en desarrollo, envío real en producción) sin tocar el resto del código.

Esta estructura reduce el acoplamiento entre HTTP, negocio y persistencia, hace las reglas testeables de forma aislada (sin levantar un cliente HTTP) y dejará el proyecto preparado para crecer hacia una API o microservicios sin una reescritura mayor.

 2. Diagrama de secuencia: reserva de un espacio deportivo

Se eligió este flujo por ser el más complejo del sistema: además de validar duración y disponibilidad puntual del espacio, aplica una **regla de bloqueo global** (mientras exista *cualquier* espacio reservado y vigente, no se puede reservar otro distinto), dispara la liberación automática de reservas vencidas, y notifica por múltiples canales a la vez usando el patrón Composite.













Puntos clave del flujo:

1. **Validación en dos niveles**: el `Serializer` valida forma/tipo de datos (HTTP), y `domain/reglas.py` valida las reglas de negocio (bloqueo global, duración máxima). Cada capa solo revisa lo que le corresponde.
2. **Bloqueo global vía consulta al estado activo**: no es un simple chequeo de "este espacio está libre", sino una regla transversal que consulta si *cualquier otra* reserva de espacio sigue vigente.
3. **Notificación multicanal (patrón Composite/Strategy)**: `NotificadorCompuesto` reenvía el mensaje a todas sus estrategias (web + email/consola) sin que `ReservaEspacioService` sepa cuántos ni cuáles canales existen.
4. **Liberación automática por tiempo**: antes de renderizar el formulario (`_contexto()` en la vista), se ejecuta `ReservaEspacioService.liberar_vencidas()`, que recorre las reservas con `fin <= ahora` y las libera sin intervención del usuario.

 3. Preparación del sistema para un API Gateway

Aunque hoy PodiumFit se consume principalmente vía vistas basadas en templates (HTML renderizado en el servidor), la arquitectura interna ya está diseñada para exponerse detrás de un **API Gateway** con cambios mínimos y localizados:

- **Django REST Framework ya está integrado** (`rest_framework` en `INSTALLED_APPS`, y `serializers.py` en cada app usando `Serializer`/`ModelSerializer`). La capa de validación y "shape" de datos de entrada/salida ya es independiente del HTML: convertir una vista de `render()` a una `APIView` que devuelva `Response(serializer.data)` no requiere tocar reglas de negocio.

- **Las vistas son delgadas y no contienen lógica de negocio.** Como toda la lógica vive en `services.py` y `domain/`, el mismo `ReservaEspacioService.crear_reserva()` puede ser invocado tanto desde una vista HTML como desde un futuro endpoint REST (`/api/v1/reservas/espacio/`) sin duplicar código. El Gateway solo necesitaría enrutar hacia nuevas `APIView`/`ViewSet` delgadas que reutilicen los mismos Services.

- **Los Factories desacoplan las dependencias externas.** `NotificadorFactory` y `ReservaEspacioServiceFactory` permiten intercambiar implementaciones (mock, email, u otro canal como push notifications o webhooks hacia el Gateway) cambiando solo la fábrica, sin tocar los consumidores.

- **Cada app expone endpoints ya versionables por prefijo de URL** (`/cuentas/`, `/notificaciones/`, `/` para Reservas). Un API Gateway puede mapear cada prefijo a un servicio/ruta distinta si en el futuro estas apps se separan en microservicios, ya que la comunicación entre ellas ya ocurre a través de interfaces explícitas (por ejemplo, `Reservas` solo conoce a `Notificaciones` a través de `NotificadorFactory`, nunca importa sus modelos directamente en la vista).

- **Autenticación centralizada y reemplazable.** `Cuentas` usa el sistema de autenticación estándar de Django (`authenticate`/`login`/`logout` sobre el modelo `User`). Para exponerse detrás de un Gateway, este mecanismo de sesión puede convivir con o migrarse a autenticación por token/JWT (soportado nativamente por DRF) sin afectar `Reservas` ni `Notificaciones`, que solo dependen de `request.user`.

**Visión de escalabilidad:** en un escenario con más tráfico, el Gateway podría enrutar `/cuentas/*` a un servicio de identidad, `/reservas/*` a un servicio de disponibilidad (el más sensible a concurrencia, por la regla de bloqueo global) y `/notificaciones/*` a un servicio de mensajería, cada uno escalando de forma independiente. La separación actual en apps con límites de dominio claros y comunicación por interfaces (Factories/Services) es precisamente lo que hace viable esa partición sin una reescritura completa del sistema.


# Diagramas
## Diagrama 1
<img width="1600" height="807" alt="WhatsApp Image 2026-09-03 at 4 58 07 PM" src="https://github.com/user-attachments/assets/df3c14e8-9023-4e8f-9a16-6a82305846c8" />
