# Products API - Spring Boot Tutorial

Este proyecto es una API RESTful para la gestión de productos, desarrollada como parte de un tutorial de arquitectura de software en la Universidad EAFIT. Utiliza **Spring Boot** para la implementación de servicios y **Swagger/OpenAPI** para la documentación interactiva.

## Características principales

- CRUD completo de productos (crear, leer, actualizar, eliminar)
- Paginación, ordenamiento y filtrado avanzado
- Validaciones robustas con DTOs y anotaciones
- Manejo centralizado de errores y respuestas
- Soft delete (eliminación lógica)
- Documentación automática con Swagger UI
- Base de datos en memoria H2 para desarrollo
- Personalización visual de Swagger UI

## Estructura del proyecto

```
├── src/main/java/com/eafit/tutorial/
│   ├── ProductsApiApplication.java         # Clase principal Spring Boot
│   ├── controller/ProductController.java   # Endpoints REST para productos
│   ├── model/Product.java                  # Entidad JPA de producto
│   ├── service/ProductService.java         # Lógica de negocio
│   ├── repository/ProductRepository.java   # Acceso a datos
│   ├── dto/                               # DTOs para requests/responses
│   ├── exception/                         # Manejo de errores personalizados
│   ├── config/OpenApiConfig.java           # Configuración Swagger/OpenAPI
│   └── util/                              # Utilidades (mappers, validadores)
├── src/main/resources/
│   ├── application.yml                    # Configuración de la app y H2
│   ├── static/swagger-ui-custom.css        # Estilos personalizados Swagger
│   └── templates/                         # (Opcional) vistas Thymeleaf
├── pom.xml                                # Dependencias Maven
```

## Documentación y pruebas

- **Swagger UI**: Accede a la documentación interactiva en [http://localhost:8081/swagger-ui.html](http://localhost:8081/swagger-ui.html)
- **OpenAPI**: Esquemas, ejemplos y respuestas personalizadas
- **H2 Console**: Administra la base de datos en [http://localhost:8081/h2-console](http://localhost:8081/h2-console)

## Endpoints principales

- `GET /api/v1/products` - Listar productos (paginado/opciones avanzadas)
- `GET /api/v1/products/{id}` - Obtener producto por ID
- `POST /api/v1/products` - Crear producto
- `PUT /api/v1/products/{id}` - Actualizar producto
- `DELETE /api/v1/products/{id}` - Eliminar producto (soft delete)
- `GET /api/v1/products/category/{category}` - Buscar por categoría
- `GET /api/v1/products/price-range?minPrice=&maxPrice=` - Buscar por rango de precio
- `GET /api/v1/products/search?name=` - Buscar por nombre
- `GET /api/v1/products/low-stock?minStock=` - Productos con stock bajo
- `PATCH /api/v1/products/{id}/stock?stock=` - Actualizar solo el stock

## Instalación y ejecución

1. Clona el repositorio:
   ```bash
   git clone https://github.com/JJRodriguezz/Tutorial-Servicios.git
   cd products-api
   ```
2. Compila y ejecuta la aplicación:
   ```bash
   ./mvnw spring-boot:run
   ```
   O en Windows:
   ```bash
   mvnw.cmd spring-boot:run
   ```
3. Accede a la API y Swagger UI en tu navegador.

## Dependencias principales

- Spring Boot 3.5+
- Spring Data JPA
- Spring Validation
- H2 Database
- Springdoc OpenAPI (Swagger)

## Personalización Swagger UI

El archivo `static/swagger-ui-custom.css` permite adaptar la interfaz de Swagger a los colores y estilos del proyecto.

## Autor y contacto

- **Juan Rodriguez**
- Email: jjrodrigur@eafit.edu.co
- Universidad EAFIT

## Licencia

Este proyecto está bajo la licencia MIT.

---

> Proyecto desarrollado como parte del curso de Arquitectura de Software - Universidad EAFIT.
