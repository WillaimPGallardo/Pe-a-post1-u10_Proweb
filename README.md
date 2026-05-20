# Post-Contenido 1 — Suite de Pruebas con JUnit 5, Mockito y JaCoCo



## ¿Qué hace este proyecto?

Aplicación Spring Boot de gestión de tareas con una suite completa de pruebas automatizadas:

- **Pruebas unitarias** con JUnit 5 + Mockito (`TareaServiceTest`)
- **Pruebas de controlador** con `@WebMvcTest` y MockMvc (`TareaControllerTest`)
- **Pruebas de repositorio** con `@DataJpaTest` y H2 en memoria (`TareaRepositoryTest`)
- **Cobertura de código** medida con JaCoCo (≥ 70 % de líneas)

---

## Estructura del Proyecto

```
src/
├── main/java/com/sanjuan/tareas/
│   ├── TareasApplication.java
│   ├── entity/        Tarea.java
│   ├── repository/    TareaRepository.java
│   ├── service/       TareaService.java
│   └── controller/    TareaController.java
│                      GlobalExceptionHandler.java
└── test/java/com/sanjuan/tareas/
    ├── service/       TareaServiceTest.java
    ├── controller/    TareaControllerTest.java
    └── repository/    TareaRepositoryTest.java
```

---

## Requisitos

- Java 17+
- Maven 3.9.x

---

## Cómo ejecutar las pruebas

```bash
# Ejecutar todos los tests
mvn test

# Ejecutar solo una clase de prueba
mvn test -Dtest=TareaServiceTest

# Generar reporte de cobertura JaCoCo
mvn clean test

# Verificar cobertura mínima del 70%
mvn clean test jacoco:check
```

El reporte de cobertura se genera en:  
`target/site/jacoco/index.html`

---

## Descripción de las Clases de Prueba

| Clase | Tipo | Descripción |
|---|---|---|
| `TareaServiceTest` | Unitaria | Prueba la lógica de negocio con `@Mock` y `@InjectMocks` |
| `TareaControllerTest` | Integración web | Prueba los endpoints HTTP con `@WebMvcTest` y `MockMvc` |
| `TareaRepositoryTest` | Integración BD | Prueba las consultas JPA con `@DataJpaTest` y H2 en memoria |

---
