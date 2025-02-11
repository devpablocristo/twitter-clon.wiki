# Twitter Clone  

Esta documentación describe la solución diseñada para crear una versión simplificada de una plataforma de microblogging (similar a Twitter) que permita a los usuarios publicar tweets, seguir a otros usuarios y consultar un timeline de mensajes.

---

## 1. Introducción

Este proyecto es un punto de partida para desarrollar una plataforma de microblogging escalable, pensada para soportar millones de usuarios. La solución está orientada a optimizar las operaciones de lectura, aprovechando estrategias de cache y almacenamiento distribuido.

---

## 2. Objetivo

- **Publicar tweets:** Permitir a los usuarios enviar mensajes cortos que no excedan un límite (por ejemplo, 280 caracteres).  
- **Follow:** Permitir a los usuarios seguir a otros usuarios.  
- **Timeline:** Permitir la consulta de una línea de tiempo que muestre los tweets publicados por los usuarios a los que se sigue.

---

## 3. Requerimientos Funcionales

### Tweets
- Los usuarios pueden publicar mensajes de hasta 280 caracteres.

### Follow
- Los usuarios pueden seguir a otros usuarios, estableciendo relaciones de seguimiento.

### Timeline
- Los usuarios pueden ver un timeline que agrupa los tweets de todos los usuarios que siguen, ordenados de forma descendente por fecha de publicación.

---

## 4. Suposiciones y Consideraciones de Negocio

- **Usuarios válidos:** No se implementa un módulo de autenticación o manejo de sesiones. Se asume que todos los usuarios son válidos y que el identificador del usuario se recibe en el request (header, query o body).
- **Optimización para lecturas:** La solución está optimizada para consultas (lecturas) frecuentes, ya que el timeline es una funcionalidad crítica.
- **Escalabilidad:** Se debe pensar una solución que permita escalar a millones de usuarios.
- **Tecnologías en memoria:** En un entorno de prueba se puede usar una base de datos in‑memory, aunque en el diseño se especifica el uso de bases de datos distribuidas y cachés.
- **Testing:** Se valoran los tests (unitarios, de integración y de aceptación) que cubren los casos de uso principales.

---

## 5. Diseño Arquitectónico

La solución se ha estructurado siguiendo principios de **Clean Architecture** y **Arquitectura Hexagonal**. Se han definido capas bien separadas que incluyen:

### 5.1. Dominio y Casos de Uso
- **Tweets:**  
  - Creación de tweets.
  - Guardado de tweets en Cassandra.
  - Fan‑out de tweets a la línea de tiempo de los seguidores.
- **Usuarios:**  
  - Gestión de usuarios (creación, eliminación, consulta).
  - Gestión de relaciones de seguimiento.
- **Personas:**  
  - Datos personales de cada usuario, gestionados mediante PostgreSQL.

### 5.2. Repositorios e Infraestructura
- **Cassandra:**  
  - Almacenamiento de tweets y vista desnormalizada (`timeline_by_user`).
- **Redis:**  
  - Cacheo del timeline para mejorar la latencia de las consultas.
- **PostgreSQL:**  
  - Almacenamiento de datos de usuarios y personas.
- **RabbitMQ:**  
  - Broker de mensajes para la publicación de eventos (por ejemplo, cuando se crea un tweet).

### 5.3. Comunicación y Mensajería
- **Eventos asíncronos:**  
  - Al crear un tweet, se envía un evento mediante RabbitMQ. Esto permite que otros componentes (por ejemplo, el fan‑out hacia el timeline) se procesen de forma asíncrona, facilitando la escalabilidad.

### 5.4. Inyección de Dependencias
- **Google Wire:**  
  - Se utiliza Wire para inyectar todas las dependencias de manera centralizada, asegurando la separación de concerns y facilitando el testing.

### 5.5. Contenerización y Despliegue
- **Docker:**  
  - Todos los servicios (Cassandra, Redis, PostgreSQL, RabbitMQ) se ejecutan en contenedores Docker para facilitar el desarrollo, testing y despliegue.
- **Orquestación:**  
  - La solución está preparada para ser desplegada en entornos orquestados (por ejemplo, Kubernetes) si fuera necesario.

---

## 6. Tecnologías Utilizadas

- **Lenguaje:** Go (Golang)
- **Framework HTTP:** Gin
- **Base de Datos NoSQL:** Cassandra (para tweets y timeline)
- **Base de Datos SQL:** PostgreSQL (para usuarios y personas)
- **Cache:** Redis
- **Mensajería:** RabbitMQ
- **ORM y Clientes DB:**  
  - GORM para PostgreSQL (usuarios).  
  - pgxpool para PostgreSQL (personas).  
  - gocql para Cassandra.
- **Testing:**  
  - Testify y GoMock.
- **Inyección de Dependencias:** Google Wire
- **Contenerización:** Docker

---

## 7. Estrategia de Testing

La solución incorpora diversas pruebas:
- **Pruebas Unitarias:** Validan la lógica de cada componente de forma aislada.
- **Pruebas de Integración:** Simulan escenarios reales (por ejemplo, creación de tweets, seguimiento de usuarios y consulta de timeline) utilizando implementaciones reales de Cassandra, Redis, PostgreSQL y RabbitMQ.
- **Tests Funcionales:** Se validan los endpoints expuestos mediante el framework Gin.

Los tests se pueden ejecutar utilizando:

```bash
go test -v ./projects/qh/internal/tweet/integration-tests
```

---

## 8. Instrucciones para Ejecutar el Proyecto

### 8.1. Requisitos Previos

- Tener Docker y Docker Compose instalados.
- Configurar las variables de entorno necesarias, por ejemplo:
  - `CASSANDRA_HOST`, `CASSANDRA_PORT`, `CASSANDRA_USERNAME`, `CASSANDRA_PASSWORD`
  - `POSTGRES_CONN` (cadena de conexión para PostgreSQL)
  - `RABBITMQ_ROUTING_KEY`
  - `REDIS_HOST`, `REDIS_PORT`, etc.

### 8.2. Migraciones de Base de Datos

Ejecuta las migraciones para PostgreSQL y Cassandra (según la documentación interna o comandos proporcionados en el proyecto).
