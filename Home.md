# Twitter Clone

Esta solución implementa una versión simplificada de una plataforma de microblogging similar a Twitter. La aplicación permite a los usuarios publicar mensajes cortos (tweets), seguir a otros usuarios y consultar un timeline que muestra los tweets de los usuarios seguidos.

---

## 1. Introducción

Este proyecto es un punto de partida para desarrollar una plataforma de microblogging escalable, orientada a optimizar las operaciones de lectura y preparada para soportar millones de usuarios. La solución aprovecha técnicas modernas de desarrollo, separación de responsabilidades y una arquitectura limpia (Clean Architecture) basada en principios de Arquitectura Hexagonal.

---

## 2. Objetivo

- **Tweets:** Permitir que los usuarios publiquen mensajes cortos (máximo 280 caracteres).
- **Follow:** Permitir que los usuarios sigan a otros usuarios.
- **Timeline:** Permitir a los usuarios consultar una línea de tiempo que agrupe los tweets de aquellos usuarios que siguen.

---

## 3. Requerimientos Funcionales

### Tweets
- Publicar mensajes de hasta 280 caracteres.
- Al guardar un tweet, este se almacena en Cassandra y se difunde (fan‑out) a la línea de tiempo de cada seguidor.

### Follow
- Los usuarios pueden establecer relaciones de seguimiento para recibir los tweets de otros usuarios.

### Timeline
- Se debe poder consultar el timeline (línea de tiempo) de un usuario, el cual se compone de los tweets publicados por los usuarios a los que sigue.

---

## 4. Suposiciones y Consideraciones de Negocio

Las suposiciones y decisiones clave se encuentran descritas en el archivo `business.txt`. Algunas de las consideraciones importantes son:

- **Usuarios válidos:** No se implementa un módulo de autenticación ni se manejan sesiones. Se asume que todos los usuarios son válidos y se utiliza un identificador (por ejemplo, enviado en el request) para identificarlos.
- **Optimización para Lecturas:** La aplicación está optimizada para lecturas frecuentes, utilizando caché (Redis) y vistas denormalizadas (Cassandra) para el timeline.
- **Escalabilidad:** La arquitectura está diseñada para escalar a millones de usuarios. Se utilizan bases de datos distribuidas (Cassandra) para el almacenamiento de tweets, y Redis para cachear el timeline y mejorar la latencia.
- **Tecnologías en producción:** Si bien en un entorno de prueba se pueden usar soluciones in‑memory, en el diseño se especifica el uso de herramientas robustas y distribuidas (Cassandra, PostgreSQL, RabbitMQ, etc.) para ambientes de producción.

---

## 5. Diseño Arquitectónico

La solución se ha diseñado siguiendo los principios de **Clean Architecture** y **Arquitectura Hexagonal**. Se separa la aplicación en capas independientes:

### 5.1. Dominio y Casos de Uso
- **Tweets:**  
  - *Dominio:* Se define la entidad `Tweet` con sus atributos (ID, UserID, Content, CreatedAt) y la regla de negocio (por ejemplo, límite de 280 caracteres).  
  - *Casos de Uso:* Incluyen la creación de tweets, el almacenamiento en Cassandra y el proceso de difusión (fan‑out) a los timelines de los seguidores.
  
- **Usuarios:**  
  - *Dominio:* Se define la entidad `User` con información relevante (PersonID, Credentials, UserType, EmailValidated, etc.).  
  - *Casos de Uso:* Gestión de usuarios (creación, consulta, actualización y eliminación) y establecimiento de relaciones de seguimiento.

- **Personas:**  
  - *Dominio:* La entidad `Person` almacena información personal y se gestiona a través de PostgreSQL.  
  - *Casos de Uso:* Creación, consulta, actualización y eliminación de personas.

### 5.2. Repositorios e Infraestructura
- **Cassandra:**  
  - Almacena los tweets y la vista desnormalizada para el timeline (`timeline_by_user`). Esta tecnología se elige por su escalabilidad y rendimiento en lecturas distribuidas.
  
- **Redis:**  
  - Se utiliza para cachear el timeline, reduciendo la latencia en las consultas.
  
- **PostgreSQL:**  
  - Se utiliza para almacenar datos de la entidad `Person`. Se emplea pgxpool para la conexión y GORM para la entidad `User`.

- **RabbitMQ:**  
  - Se utiliza para la publicación asíncrona de eventos (por ejemplo, cuando se crea un tweet). Esto permite procesar tareas en segundo plano (como el fan‑out del tweet a los seguidores) de forma desacoplada.

### 5.3. Comunicación y Mensajería
- **Eventos asíncronos:**  
  - Al crear un tweet, se envía un evento a RabbitMQ para que otros componentes (como el mecanismo de fan‑out) puedan procesar la información de forma asíncrona.

### 5.4. Inyección de Dependencias
- **Google Wire:**  
  - Se utiliza para inyectar de forma centralizada todas las dependencias, lo que facilita la escalabilidad y el testing de la aplicación.

### 5.5. Contenerización y Despliegue
- **Docker y Docker Compose:**  
  - Todos los servicios (Cassandra, PostgreSQL, Redis, RabbitMQ) se ejecutan en contenedores, lo que permite replicar fácilmente el entorno de producción en desarrollo y pruebas.
- **Orquestación:**  
  - La solución está preparada para ser desplegada en entornos orquestados (por ejemplo, Kubernetes) si fuera necesario.

---

## 6. Tecnologías Utilizadas

- **Lenguaje:** Go (Golang)
- **Framework Web:** Gin
- **Bases de Datos:**  
  - **Cassandra:** Almacenamiento de tweets y timeline.  
  - **PostgreSQL:** Gestión de datos de personas y usuarios.
- **Cache:** Redis
- **Mensajería:** RabbitMQ
- **ORM / Clientes de BD:**  
  - **GORM:** Para la persistencia de usuarios en PostgreSQL.  
  - **pgxpool:** Para la persistencia de personas en PostgreSQL.  
  - **gocql:** Para la conexión a Cassandra.
- **Inyección de Dependencias:** Google Wire
- **Testing:** Testify y GoMock
- **Contenerización:** Docker y Docker Compose

---

## 7. Estrategia de Testing

Se implementaron distintos niveles de pruebas para asegurar la robustez de la solución:
- **Pruebas Unitarias:** Validan la lógica de cada componente de forma aislada.
- **Pruebas de Integración:** Simulan escenarios reales, como la creación de tweets, el establecimiento de relaciones de seguimiento y la consulta del timeline utilizando implementaciones reales de Cassandra, Redis, PostgreSQL y RabbitMQ.
- **Pruebas Funcionales:** Se validan los endpoints expuestos a través de Gin.

Para ejecutar los tests de integración, asegúrate de tener levantados los servicios y de cargar las variables de entorno necesarias, luego ejecuta:

```bash
go test -v ./projects/qh/internal/tweet/integration-tests
```

---

## 8. Ejecución del Proyecto

### 8.1. Requisitos Previos

- [Docker](https://www.docker.com/) y [Docker Compose](https://docs.docker.com/compose/)
- [Make](https://www.gnu.org/software/make/)
- [Go](https://golang.org/)

### 8.2. Entorno de Desarrollo

1. Clona el repositorio y accede al directorio del proyecto:
   ```bash
   git clone https://github.com/tu_usuario/tu_repositorio.git
   cd tu_repositorio/projects/qh
   ```

2. Levanta los servicios utilizando Docker Compose:
   ```bash
   docker-compose up -d
   ```

3. Construye la aplicación para el entorno de desarrollo:
   ```bash
   make qh-dev-build
   ```

4. Para depurar en Visual Studio Code:
   - Abre el proyecto en VS Code.
   - Usa la opción "Attach" (F5) para iniciar el debugger.

### 8.3. Entorno de Prueba / Staging

1. Asegúrate de que los servicios de Docker Compose estén en ejecución.
2. Construye la aplicación para el entorno de prueba:
   ```bash
   make qh-stg-build
   ```

---

## 9. Instrucciones para Ejecutar el Proyecto

### 9.1. Variables de Entorno

Configura las siguientes variables de entorno (pueden definirse en un archivo `.env`):

- **Cassandra:**  
  - `CASSANDRA_HOST`, `CASSANDRA_PORT`, `CASSANDRA_USERNAME`, `CASSANDRA_PASSWORD`
- **PostgreSQL:**  
  - `POSTGRES_CONN` (cadena de conexión, p. ej., `postgres://user:password@host:port/dbname?sslmode=disable`)
- **RabbitMQ:**  
  - `RABBITMQ_ROUTING_KEY`
- **Redis:**  
  - `REDIS_HOST`, `REDIS_PORT`, etc.

### 9.2. Migraciones de Base de Datos

Ejecuta las migraciones para PostgreSQL y Cassandra (consulte la documentación interna para los comandos necesarios).

---

## 10. Arquitectura Hexagonal y Separación de Capas

La aplicación se organiza en las siguientes capas:

- **Dominio:**  
  - Define las entidades y las reglas de negocio (por ejemplo, `Tweet`, `User`, `Person`).

- **Casos de Uso (Aplicación):**  
  - Implementa la lógica de negocio a través de servicios y casos de uso (por ejemplo, crear un tweet, seguir a un usuario, consultar el timeline).

- **Puertos y Adaptadores:**  
  - **Adaptadores de Entrada:** Controladores HTTP (utilizando Gin) que exponen los endpoints.
  - **Adaptadores de Salida:** Repositorios y servicios externos para Cassandra, Redis, PostgreSQL y RabbitMQ.
  - **Inyección de Dependencias:** Se utiliza Google Wire para inyectar y configurar los adaptadores y casos de uso, lo que permite la independencia y testabilidad de cada capa.

- **Infraestructura:**  
  - Contiene la configuración de bases de datos, colas, cache y otros servicios externos. Todo está contenerizado mediante Docker, lo que facilita la replicación del entorno y la escalabilidad.

---

## 11. Contenerización y Orquestación

La solución se distribuye en contenedores Docker. Se utiliza Docker Compose para levantar las dependencias necesarias (Cassandra, PostgreSQL, Redis, RabbitMQ, etc.) en entornos de desarrollo y prueba. Además, la arquitectura está preparada para escalar a entornos orquestados como Kubernetes si fuera necesario.

---

## 12. Conclusión

Esta solución está diseñada para ser escalable y optimizada para operaciones de lectura, utilizando tecnologías distribuidas (Cassandra, Redis, RabbitMQ) y una arquitectura limpia basada en principios hexagonales. La separación de capas y el uso de inyección de dependencias facilitan el mantenimiento, la extensión y el testing del sistema.