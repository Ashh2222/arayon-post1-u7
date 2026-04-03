# Sistema de Gestión de Tareas

## Descripción

Este proyecto implementa una API REST para la gestión de tareas utilizando Spring Boot, aplicando una arquitectura en capas.

El sistema permite la creación tareas, el consultar tareas, el actualizar su estado y la eliminación de tareas.

---

## Arquitectura Implementada

Se implementa una arquitectura en capas con separación clara de responsabilidades:

```
com.example.tareas
│
├── controller      → Capa de Presentación (REST API)
├── service         → Capa de Aplicación (lógica de negocio)
├── repository      → Capa de Infraestructura (acceso a datos)
├── domain
│   ├── model       → Entidades del dominio
│   └── exceptions  → Excepciones de negocio
```

---

## Diagrama de Capas

```
 [ Cliente / Postman ]
          ↓
   Controller (HTTP)
          ↓
    Service (Lógica)
          ↓
    Repository (JPA)
          ↓
   Base de Datos (H2)
```

---

## Tecnologías Utilizadas

* Java 17+
* Spring Boot 3.x
* Spring Web
* Spring Data JPA
* H2 Database
* Maven

---

## Instrucciones de Ejecución

1. Clonar el repositorio:

```
git clone https://github.com/tu-usuario/tu-repositorio.git
```

2. Abrir el proyecto en IntelliJ IDEA

3. Ejecutar la clase principal:

```
TareasApplication.java
```

4. Acceder a la API en:

```
http://localhost:8080/api/tareas
```

5. (Opcional) Consola H2:

```
http://localhost:8080/h2-console
```

---

## Evidencia

La evidencia visual del correcto funcionamiento del sistema se encuentra en la carpeta:

```
/EvidenciaVisual
```

Incluye capturas de:

 * **Ejecución:** Ejecución del proyecto en IntelliJ. 
 * **GET:** /api/tareas retorna lista vacía (200 OK) al inicio.
 * **POST:** /api/tareas con JSON válido retorna 201 Created con la tarea creada.
 * **POST:** /api/tareas sin título retorna 400 Bad Request con mensaje de validación.
 * **GET:** /api/tareas/{id} con ID inexistente retorna 404 Not Found.
 * **PATCH:** /api/tareas/{id}/estado actualiza el estado correctamente.
 * **DELETE:** /api/tareas/{id} retorna 204 No Content.

---

## Buenas Prácticas Aplicadas

* Separación de responsabilidades por capas
* Uso de DTO implícito mediante entidad validada
* Manejo global de excepciones (`@RestControllerAdvice`)
* Validaciones con `@Valid`
* Uso de JPA para persistencia

---
