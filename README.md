# 🗺️ Sistema de Gestión y Analítica de Datos - Plataforma Turística

Este repositorio contiene la solución estructurada para la auditoría y análisis de datos de la plataforma de gestión hotelera y reservas turísticas. El proyecto incluye la definición del esquema relacional y un conjunto de 20 consultas analíticas avanzadas diseñadas para la extracción de indicadores clave de rendimiento (KPIs).

---

## 🛠️ Tecnologías y Motor Utilizado

* **Motor de Base de Datos:** PostgreSQL (Versión 17)
* **Herramientas de Administración:** pgAdmin 4 / psql
* **Lenguaje:** SQL Estructurado (DML / DQL)

---

## 📐 Esquema de la Base de Datos

El sistema opera bajo un entorno relacional estructurado dentro del esquema dedicado **`tourism`**. A continuación, se detallan las entidades principales que conforman el modelo de datos y sus interconexiones:

### 1. 🏨 Alojamientos (`tourism.accommodations`)
Almacena la infraestructura y catálogo de propiedades disponibles en la plataforma.
* `accommodation_id` (PK - bigint): Identificador único de la propiedad.
* `name` (character varying): Nombre comercial del alojamiento.
* `base_price_per_night` (numeric): Tarifa base de pernoctación.
* `description` (text): Reseña descriptiva del inmueble.

### 2. 📅 Reservas (`tourism.bookings`)
Registra las transacciones operativas y la ocupación de los alojamientos por parte de los usuarios.
* `booking_id` (PK - bigint): Código único de la reserva.
* `accommodation_id` (FK - bigint): Enlace relacional con la propiedad contratada.
* `guest_id` (FK - bigint): Identificador del huésped.

### 3. 💳 Pagos (`tourism.payments`)
Controla el flujo financiero, montos transaccionados y estados de cuenta.
* `payment_id` (PK - bigint): Código identificador de la transacción monetaria.
* `booking_id` (FK - bigint): Relación directa con la reserva abonada.
* `amount` (numeric): Monto económico percibido.
* `payment_status` (character varying): Estado del cobro (`Completed`, `Failed`, `Refunded`).

### 4. ✍️ Reseñas y Calificaciones (`tourism.reviews`)
Centraliza el feedback cualitativo y cuantitativo provisto por los clientes.
* `review_id` (PK - bigint): Identificador único del comentario.
* `accommodation_id` (FK - bigint): Enlace con la propiedad evaluada.
* `rating` (integer): Puntuación otorgada en una escala entera de 1 a 5.
* `review_text` (text): Comentario descriptivo de la experiencia.
* `review_title` (character varying), `review_date` (timestamp), `created_at` (timestamp).

---

## 📁 Estructura del Repositorio

* **`tarea_consultas.sql`** (o el nombre que tenga tu archivo): Script SQL consolidado que contiene las 20 consultas analíticas requeridas en la guía, debidamente ordenadas, numeradas y estructuradas con comentarios formales para su correcta ejecución directa en pgAdmin sin errores de sintaxis.
* **`README.md`**: Documentación técnica del entorno y arquitectura del esquema relacional (este archivo).

---

## 🚀 Instrucciones de Ejecución

1. Asegúrese de tener el motor **PostgreSQL** activo en su entorno local o servidor.
2. Clone o descargue este repositorio público.
3. Importe y ejecute la estructura base provista por la institución.
4. Abra el archivo `.sql` en su cliente de base de datos preferido (**pgAdmin 4**), seleccione el bloque analítico de interés y ejecute presionando **F5**.