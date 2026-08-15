README.md

# Taller de Bases de Datos Relacionales (MySQL)

**Estudiante:** Leismy Lizzeth Reyes Polo  
**Materia:** Bases de Datos  
**Herramientas:** MySQL, XAMPP / phpMyAdmin, Visual Studio Code  

---

##  Descripción del Proyecto

Este repositorio contiene el diseño y la implementación de tres modelos relacionales desarrollados en MySQL como parte del taller práctico de bases de datos.

---

##  Estrategia y Bases de Datos Creadas

### 1. Base de Datos: Biblioteca
* **Objetivo:** Practicar relaciones `1:N`.
* **Tablas:** `autores`, `libros`, `usuarios`, `prestamos`.
* **Relaciones principales:**
  * Un autor puede tener muchos libros (`autores` 1 ─── N `libros`).
  * Un usuario realiza muchos préstamos (`usuarios` 1 ─── N `prestamos`).

### 2. Base de Datos: Tienda 
* **Objetivo:** Practicar relaciones `1:N` y `N:M` mediante tabla intermedia.
* **Tablas:** `categorias`, `productos`, `clientes`, `pedidos`, `detalle_pedido`.
* **Relaciones principales:**
  * Una categoría contiene varios productos (`categorias` 1 ─── N `productos`).
  * Relación de muchos a muchos entre pedidos y productos registrada mediante `detalle_pedido`.

### 3. Base de Datos: Universidad
* **Objetivo:** Gestión académica de profesores, cursos, estudiantes y matrículas.
* **Tablas:** `profesores`, `cursos`, `estudiantes`, `matriculas`.
* **Relaciones principales:**
  * Un profesor dicta varios cursos (`profesores` 1 ─── N `cursos`).
  * Relación de muchos a muchos entre estudiantes y cursos registrada en `matriculas` junto con la nota final.

---

