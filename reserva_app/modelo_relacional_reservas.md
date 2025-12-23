# Modelo Relacional: App de Reservas de Ranchos

## Tabla: Usuarios
- id (PK, int, autoincrement)
- nombre (varchar)
- email (varchar, único)
- contraseña (varchar)
- teléfono (varchar)
- rol (varchar: usuario/admin)

## Tabla: Ranchos
- id (PK, int, autoincrement)
- nombre (varchar)
- ubicación (varchar)
- descripción (text)
- precio (decimal)
- estado (varchar: activo/inactivo)
- imagen (varchar/url)

## Tabla: Reservas
- id (PK, int, autoincrement)
- usuario_id (FK, int, referencia a Usuarios)
- rancho_id (FK, int, referencia a Ranchos)
- fecha_inicio (date)
- fecha_fin (date)
- estado (varchar: pendiente/confirmada/cancelada)
- total (decimal)

## Tabla: Pagos
- id (PK, int, autoincrement)
- reserva_id (FK, int, referencia a Reservas)
- monto (decimal)
- fecha (date)
- método (varchar: tarjeta/efectivo)
- estado (varchar: pagado/pendiente)

## Tabla: Disponibilidad
- id (PK, int, autoincrement)
- rancho_id (FK, int, referencia a Ranchos)
- fecha (date)
- disponible (boolean)

## Tabla: Comentarios
- id (PK, int, autoincrement)
- usuario_id (FK, int, referencia a Usuarios)
- rancho_id (FK, int, referencia a Ranchos)
- comentario (text)
- calificación (int: 1-5)
- fecha (date)

## Tabla: Administradores
- id (PK, int, autoincrement)
- nombre (varchar)
- email (varchar, único)
- contraseña (varchar)
- teléfono (varchar)

---

Las claves primarias (PK) identifican cada registro. Las claves foráneas (FK) relacionan las tablas. Puedes usar este modelo como base para tu base de datos relacional.