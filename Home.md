# 📖 Wiki - PocketBook: Gestor de Gastos Personales

## Índice
1. [Inicio](#inicio)
2. [Arquitectura del Proyecto](#arquitectura-del-proyecto)
3. [Instalación y Configuración](#instalación-y-configuración)
4. [Guía de Desarrollo](#guía-de-desarrollo)
5. [API y Controladores](#api-y-controladores)
6. [Frontend y Componentes](#frontend-y-componentes)
7. [Base de Datos](#base-de-datos)
8. [Validaciones y Seguridad](#validaciones-y-seguridad)
9. [Guía de Uso](#guía-de-uso)
10. [Troubleshooting](#troubleshooting)

---

## Inicio

### ¿Qué es PocketBook?

PocketBook es una aplicación web completa para la gestión de gastos personales desarrollada con **Spring Boot** y diseñada con un enfoque en la experiencia de usuario. Permite registrar, visualizar, filtrar y analizar gastos personales con formato de moneda en **pesos chilenos (CLP)**.

### Características Principales

- ✅ **Autenticación completa** con validaciones robustas
- 💰 **Gestión de gastos** con categorías y métodos de pago
- 📊 **Visualización dinámica** en tablas responsivas
- 🔍 **Filtros en tiempo real** por descripción, categoría y fecha
- 📈 **Estadísticas automáticas** con análisis de gastos
- 💵 **Formato CLP** con separadores de miles
- 🎨 **UI moderna** con Bootstrap 5 y animaciones CSS
- 📱 **Responsive design** optimizado para móviles

### Stack Tecnológico

| Categoría | Tecnología | Versión |
|-----------|------------|---------|
| **Backend** | Spring Boot | 3.x |
| **Plantillas** | Thymeleaf | 3.1 |
| **Persistencia** | Spring Data JPA | - |
| **Base de Datos** | H2 (desarrollo) | - |
| **Build Tool** | Maven | 3.6+ |
| **Frontend** | Bootstrap | 5.3.2 |
| **Icons** | Bootstrap Icons | 1.11.1 |
| **JavaScript** | Vanilla JS | ES6+ |
| **Java** | OpenJDK | 17+ |

---

## Arquitectura del Proyecto

### Patrón de Diseño: MVC (Modelo-Vista-Controlador)

```
┌─────────────────────────────────────────────────┐
│                   CLIENTE                        │
│              (Navegador Web)                     │
└──────────────────┬──────────────────────────────┘
                   │ HTTP Request
                   ▼
┌─────────────────────────────────────────────────┐
│              CONTROLADORES                       │
│  ┌────────────────────────────────────────┐    │
│  │  LoginController                        │    │
│  │  DashboardController                    │    │
│  │  GastosController                       │    │
│  │  PerfilController                       │    │
│  │  ConfiguracionController                │    │
│  │  GestorUsuariosController               │    │
│  └────────────────────────────────────────┘    │
└──────────────────┬──────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────┐
│              MODELO (Entidades)                  │
│  ┌────────────────────────────────────────┐    │
│  │  Usuario                                │    │
│  │  Gasto (próximamente)                   │    │
│  │  Categoria (próximamente)               │    │
│  └────────────────────────────────────────┘    │
└──────────────────┬──────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────┐
│           VISTA (Templates Thymeleaf)            │
│  ┌────────────────────────────────────────┐    │
│  │  login.html                             │    │
│  │  dashboard.html                         │    │
│  │  gastos/gastos.html                     │    │
│  │  perfil/perfil.html                     │    │
│  │  configuracion/configuracion.html       │    │
│  │  fragments/ingresoGastos.html          │    │
│  └────────────────────────────────────────┘    │
└─────────────────────────────────────────────────┘
```

### Estructura de Carpetas Detallada

```
proyectspring/
├── src/
│   ├── main/
│   │   ├── java/com/example/proyectspring/
│   │   │   ├── ProyectspringApplication.java    # Clase principal
│   │   │   ├── controllers/                     # Controladores MVC
│   │   │   │   ├── LoginController.java
│   │   │   │   ├── CrearcuentaController.java
│   │   │   │   ├── DashboardController.java
│   │   │   │   ├── GastosController.java
│   │   │   │   ├── PerfilController.java
│   │   │   │   ├── ConfiguracionController.java
│   │   │   │   ├── GestorUsuarios.java
│   │   │   │   └── UsuarioController.java
│   │   │   ├── entity/                          # Entidades JPA
│   │   │   │   ├── Usuario.java
│   │   │   │   └── Private.java
│   │   │   ├── repository/                      # Repositorios (futuro)
│   │   │   ├── service/                         # Servicios (futuro)
│   │   │   └── config/                          # Configuraciones (futuro)
│   │   └── resources/
│   │       ├── static/                          # Recursos estáticos
│   │       │   ├── css/
│   │       │   │   ├── dashboard/
│   │       │   │   │   └── dashboard.css
│   │       │   │   ├── login/
│   │       │   │   │   ├── form.css
│   │       │   │   │   └── imagencentral.css
│   │       │   │   ├── register/
│   │       │   │   │   ├── form.css
│   │       │   │   │   └── imagencentral.css
│   │       │   │   ├── gastos/
│   │       │   │   │   └── gastos.css
│   │       │   │   └── perfil/
│   │       │   │       └── perfil.css
│   │       │   ├── js/
│   │       │   │   ├── gastos/
│   │       │   │   │   └── nuevoGasto.js
│   │       │   │   ├── login/
│   │       │   │   │   └── login.js
│   │       │   │   └── register/
│   │       │   │       └── register.js
│   │       │   └── image/
│   │       │       └── factura.png
│   │       ├── templates/                       # Plantillas Thymeleaf
│   │       │   ├── login.html
│   │       │   ├── crearcuenta.html
│   │       │   ├── dashboard.html
│   │       │   ├── perfil/
│   │       │   │   └── perfil.html
│   │       │   ├── configuracion/
│   │       │   │   └── configuracion.html
│   │       │   ├── gastos/
│   │       │   │   └── gastos.html
│   │       │   ├── gestorUsuarios/
│   │       │   │   └── gestorUsuarios.html
│   │       │   └── fragments/
│   │       │       └── ingresoGastos.html
│   │       ├── data/
│   │       │   └── schema.sql                   # Scripts SQL
│   │       └── application.properties           # Configuración
│   └── test/
│       └── java/com/example/proyectspring/
│           └── ProyectspringApplicationTests.java
├── pom.xml                                      # Dependencias Maven
├── mvnw                                         # Maven Wrapper (Unix)
├── mvnw.cmd                                     # Maven Wrapper (Windows)
└── README.md                                    # Documentación
```

---

## Instalación y Configuración

### Prerrequisitos

| Herramienta | Versión Mínima | Verificación |
|-------------|----------------|--------------|
| Java JDK | 17+ | `java -version` |
| Maven | 3.6+ | `mvn -version` |
| Git | 2.x | `git --version` |

### Instalación Paso a Paso

#### 1. Clonar el Repositorio

```bash
# HTTPS
git clone https://github.com/Frederickiribarren/proyectoGestorDeGastos.git

# SSH
git clone git@github.com:Frederickiribarren/proyectoGestorDeGastos.git

# Navegar al directorio
cd proyectoGestorDeGastos/proyectspring
```

#### 2. Compilar el Proyecto

```bash
# Limpiar y compilar
./mvnw clean install

# Solo compilar (sin tests)
./mvnw clean install -DskipTests
```

#### 3. Ejecutar la Aplicación

**Opción A: Con Maven Wrapper (Recomendado)**
```bash
./mvnw spring-boot:run
```

**Opción B: Con JAR Empaquetado**
```bash
# Empaquetar
./mvnw package

# Ejecutar JAR
java -jar target/proyectspring-0.0.1-SNAPSHOT.jar
```

**Opción C: Desde IDE (IntelliJ IDEA / Eclipse)**
1. Importar proyecto Maven
2. Esperar descarga de dependencias
3. Ejecutar `ProyectspringApplication.java`

#### 4. Acceder a la Aplicación

```
URL: http://localhost:8080
Puerto por defecto: 8080
```

### Configuración de application.properties

```properties
# Puerto del servidor
server.port=8080

# Configuración H2 Database
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

# Consola H2 (desarrollo)
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console

# JPA/Hibernate
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# Thymeleaf
spring.thymeleaf.cache=false
spring.thymeleaf.enabled=true
spring.thymeleaf.prefix=classpath:/templates/
spring.thymeleaf.suffix=.html

# Logging
logging.level.org.springframework.web=INFO
logging.level.com.example.proyectspring=DEBUG
```

---

## Guía de Desarrollo

### Convenciones de Código

#### Java
- **Nombres de clases:** PascalCase (`LoginController`)
- **Nombres de métodos:** camelCase (`getMostrarLogin()`)
- **Constantes:** UPPER_SNAKE_CASE (`MAX_LOGIN_ATTEMPTS`)
- **Packages:** lowercase (`com.example.proyectspring`)

#### JavaScript
- **Variables:** camelCase (`nuevoGasto`, `totalMes`)
- **Funciones:** camelCase (`validarFormulario()`)
- **Constantes:** camelCase con const (`const categorias = {}`)
- **ES6+:** Usar arrow functions, template literals, destructuring

#### CSS
- **Clases:** kebab-case (`badge-categoria`, `user-dropdown`)
- **IDs:** camelCase (`totalGastos`, `btnGuardarGasto`)
- **BEM:** Para componentes complejos (`card__header--active`)

#### HTML/Thymeleaf
- **Atributos Thymeleaf:** `th:href`, `th:text`, `th:if`
- **URLs:** Usar `@{}` (`th:href="@{/perfil}"`)
- **Textos:** Usar `#{}` para i18n (`th:text="#{message.welcome}"`)

### Flujo de Trabajo Git

```bash
# Crear nueva rama feature
git checkout -b feature/nombre-feature

# Hacer cambios y commits
git add .
git commit -m "feat: descripción del cambio"

# Push a remoto
git push origin feature/nombre-feature

# Crear Pull Request en GitHub
# Merge a Develop → v1/v2 → Main
```

### Tipos de Commits (Conventional Commits)

```
feat:     Nueva característica
fix:      Corrección de bug
docs:     Cambios en documentación
style:    Formato, punto y coma, etc (no afecta código)
refactor: Refactorización de código
test:     Agregar tests
chore:    Tareas de mantenimiento
perf:     Mejoras de rendimiento
```

**Ejemplos:**
```bash
git commit -m "feat: add expense filtering by category"
git commit -m "fix: correct date validation in expense form"
git commit -m "docs: update README with new installation steps"
git commit -m "style: format gastos.css with proper indentation"
git commit -m "refactor: extract validation logic to separate function"
```

---

## API y Controladores

### Endpoints Disponibles

#### Autenticación

| Método | Endpoint | Descripción | Vista |
|--------|----------|-------------|-------|
| GET | `/login` | Mostrar formulario de login | `login.html` |
| POST | `/login` | Procesar login | Redirect a `/dashboard` |
| GET | `/crear-cuenta` | Mostrar formulario de registro | `crearcuenta.html` |
| POST | `/register` | Procesar registro | Redirect a `/dashboard` |

#### Dashboard y Navegación

| Método | Endpoint | Descripción | Vista |
|--------|----------|-------------|-------|
| GET | `/dashboard` | Panel principal | `dashboard.html` |
| GET | `/perfil` | Perfil de usuario | `perfil/perfil.html` |
| GET | `/configuracion` | Configuración | `configuracion/configuracion.html` |
| GET | `/gestor-usuarios` | Gestión de usuarios | `gestorUsuarios/gestorUsuarios.html` |

#### Gastos

| Método | Endpoint | Descripción | Vista |
|--------|----------|-------------|-------|
| GET | `/gastos` | Listar gastos | `gastos/gastos.html` |
| POST | `/gastos` | Crear gasto (futuro) | JSON Response |
| PUT | `/gastos/{id}` | Actualizar gasto (futuro) | JSON Response |
| DELETE | `/gastos/{id}` | Eliminar gasto (futuro) | JSON Response |

### Estructura de un Controlador

```java
@Controller
public class GastosController {
    
    @GetMapping("/gastos")
    public String getGastos() {
        return "gastos/gastos";  // Retorna la vista
    }
    
    // Futuro: Endpoint REST
    @PostMapping("/api/gastos")
    @ResponseBody
    public ResponseEntity<Gasto> crearGasto(@RequestBody Gasto gasto) {
        // Lógica de negocio
        return ResponseEntity.ok(gasto);
    }
}
```

---

## Frontend y Componentes

### Componentes Principales

#### 1. Navbar (Barra de Navegación)

**Ubicación:** Todos los archivos template
**Características:**
- Logo y marca "PocketBook"
- Dropdown de usuario con:
  - Información del usuario
  - Enlace a perfil
  - Enlace a configuración
  - Cerrar sesión
- Responsive con hamburger menu

**Código ejemplo:**
```html
<nav class="navbar navbar-expand-lg navbar-dark bg-primary">
  <div class="container-fluid">
    <a class="navbar-brand" th:href="@{/dashboard}">
      <img th:src="@{/image/factura.png}" width="30">
      <span>PocketBook</span>
    </a>
    <ul class="navbar-nav ms-auto">
      <li class="nav-item dropdown">
        <a class="nav-link dropdown-toggle" data-bs-toggle="dropdown">
          <i class="bi bi-person-circle"></i> Usuario
        </a>
        <ul class="dropdown-menu">
          <li><a class="dropdown-item" th:href="@{/perfil}">Mi Perfil</a></li>
          <li><a class="dropdown-item" th:href="@{/configuracion}">Configuración</a></li>
          <li><hr class="dropdown-divider"></li>
          <li><a class="dropdown-item" th:href="@{/login}">Cerrar Sesión</a></li>
        </ul>
      </li>
    </ul>
  </div>
</nav>
```

#### 2. Sidebar (Menú Lateral)

**Ubicación:** `dashboard.html`, `gastos.html`
**Características:**
- Información del usuario
- Enlaces de navegación
- Iconos de Bootstrap
- Estado activo visual

#### 3. Modal de Nuevo Gasto

**Ubicación:** `fragments/ingresoGastos.html`
**Características:**
- Formulario completo con validaciones
- 7 campos (descripción, monto, fecha, categoría, método de pago, notas)
- Botones de cancelar y guardar
- Cierre automático tras guardar

**Incluir en template:**
```html
<div th:replace="fragments/ingresoGastos :: modalNuevoGasto"></div>
```

#### 4. Tabla de Gastos

**Ubicación:** `gastos/gastos.html`
**Características:**
- 7 columnas responsive
- Badges de colores por categoría
- Botones de acción (ver/eliminar)
- Footer con total
- Estado vacío

### Sistema de Validaciones JavaScript

#### Validación de Login

```javascript
// Validar email
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
if (!emailRegex.test(email.value)) {
    showFieldError(email, emailError, 'Ingrese un email válido');
    return false;
}

// Validar contraseña
if (password.value.length < 6) {
    showFieldError(password, passError, 'La contraseña debe tener al menos 6 caracteres');
    return false;
}
```

#### Validación de Registro

```javascript
// Validar nombre (solo letras)
const nameRegex = /^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]{3,50}$/;

// Validar contraseña compleja
const hasUpperCase = /[A-Z]/.test(password);
const hasNumber = /[0-9]/.test(password);
const hasSpecialChar = /[!@#$%^&*()_+\-=\[\]{};':"\\|,.<>\/?]/.test(password);

// Validar confirmación
if (password.value !== confirmPassword.value) {
    showFieldError(confirmPassword, confirmError, 'Las contraseñas no coinciden');
}
```

#### Validación de Gastos

```javascript
// Monto debe ser entero
if (!Number.isInteger(parseFloat(monto.value))) {
    mostrarError(monto, 'Ingrese un monto sin decimales (pesos chilenos)');
}

// Fecha no puede ser futura
if (new Date(fecha.value) > new Date()) {
    mostrarError(fecha, 'No puede seleccionar una fecha futura');
}
```

### Formato de Moneda Chilena

```javascript
function formatearPesosChilenos(monto) {
    return Math.round(monto).toLocaleString('es-CL');
}

// Ejemplos:
// 1500 → "1.500"
// 25000 → "25.000"
// 1234567 → "1.234.567"
```

---

## Base de Datos

### Modelo de Datos Actual

#### Entidad Usuario

```java
@Entity
@Table(name = "usuarios")
public class Usuario {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false, length = 100)
    private String nombre;
    
    @Column(nullable = false, unique = true, length = 150)
    private String email;
    
    @Column(nullable = false)
    private String password;
    
    @Temporal(TemporalType.TIMESTAMP)
    @Column(name = "fecha_creacion")
    private Date fechaCreacion;
    
    // Getters y Setters
}
```

### Modelo de Datos Futuro

#### Entidad Gasto

```java
@Entity
@Table(name = "gastos")
public class Gasto {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String descripcion;
    
    @Column(nullable = false)
    private Integer monto;  // Sin decimales para CLP
    
    @Temporal(TemporalType.DATE)
    @Column(nullable = false)
    private Date fecha;
    
    @Column(nullable = false)
    private String categoria;
    
    @Column(name = "metodo_pago", nullable = false)
    private String metodoPago;
    
    @Column(columnDefinition = "TEXT")
    private String notas;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "usuario_id", nullable = false)
    private Usuario usuario;
    
    @Temporal(TemporalType.TIMESTAMP)
    @Column(name = "fecha_registro")
    private Date fechaRegistro;
    
    // Getters y Setters
}
```

#### Relación Usuario-Gasto

```
Usuario 1 ────────── * Gasto
```

### Scripts SQL

```sql
-- Crear tabla usuarios
CREATE TABLE usuarios (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    fecha_creacion TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Crear tabla gastos
CREATE TABLE gastos (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    descripcion VARCHAR(255) NOT NULL,
    monto INTEGER NOT NULL,
    fecha DATE NOT NULL,
    categoria VARCHAR(50) NOT NULL,
    metodo_pago VARCHAR(50) NOT NULL,
    notas TEXT,
    usuario_id BIGINT NOT NULL,
    fecha_registro TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (usuario_id) REFERENCES usuarios(id) ON DELETE CASCADE
);

-- Índices para optimizar consultas
CREATE INDEX idx_usuario_email ON usuarios(email);
CREATE INDEX idx_gasto_usuario ON gastos(usuario_id);
CREATE INDEX idx_gasto_fecha ON gastos(fecha);
CREATE INDEX idx_gasto_categoria ON gastos(categoria);
```

---

## Validaciones y Seguridad

### Validaciones Frontend

| Campo | Reglas | Regex |
|-------|--------|-------|
| Email | Formato válido | `/^[^\s@]+@[^\s@]+\.[^\s@]+$/` |
| Nombre | Solo letras, 3-50 caracteres | `/^[a-zA-ZáéíóúÁÉÍÓÚñÑ\s]{3,50}$/` |
| Contraseña | 6-20 chars, mayúscula, número, especial | - |
| Monto | Entero positivo, sin decimales | - |
| Fecha | No futuras | - |

### Validaciones Backend (Futuro)

```java
@Valid
public class GastoDTO {
    
    @NotBlank(message = "La descripción es obligatoria")
    @Size(min = 3, max = 100)
    private String descripcion;
    
    @NotNull(message = "El monto es obligatorio")
    @Min(value = 1, message = "El monto debe ser mayor a 0")
    private Integer monto;
    
    @NotNull(message = "La fecha es obligatoria")
    @PastOrPresent(message = "La fecha no puede ser futura")
    private LocalDate fecha;
    
    @NotBlank(message = "Seleccione una categoría")
    private String categoria;
    
    @NotBlank(message = "Seleccione un método de pago")
    private String metodoPago;
    
    @Size(max = 500)
    private String notas;
}
```

### Seguridad (Recomendaciones Futuras)

1. **Encriptación de contraseñas:** BCrypt
2. **Protección CSRF:** Spring Security
3. **Validación de sesiones:** JWT o Sessions
4. **HTTPS:** En producción
5. **SQL Injection:** Usar JPA/Hibernate (ya implementado)
6. **XSS Prevention:** Thymeleaf escapa automáticamente

---

## Guía de Uso

### 1. Crear Cuenta

1. Acceder a http://localhost:8080/crear-cuenta
2. Completar formulario:
   - **Nombre completo** (solo letras)
   - **Email** (formato válido, único)
   - **Contraseña** (6-20 caracteres, mayúscula, número, especial)
   - **Confirmar contraseña**
   - Aceptar términos y condiciones
3. Clic en "Crear Cuenta"
4. Redirección automática al dashboard

### 2. Iniciar Sesión

1. Acceder a http://localhost:8080/login
2. Ingresar credenciales:
   - **Email:** usuario@email.com
   - **Contraseña:** 123456
3. Clic en "Iniciar Sesión"

### 3. Registrar un Gasto

1. Navegar a "Mis Gastos" desde el sidebar
2. Clic en botón "Nuevo Gasto"
3. Completar modal:
   - **Descripción:** "Almuerzo en restaurante"
   - **Monto:** 15000 (sin decimales)
   - **Fecha:** Seleccionar del calendario
   - **Categoría:** Alimentación
   - **Método de Pago:** Débito
   - **Notas:** Opcional
4. Clic en "Guardar Gasto"
5. Ver gasto en tabla automáticamente

### 4. Filtrar Gastos

**Por descripción:**
- Escribir en barra de búsqueda
- Filtra en tiempo real

**Por categoría:**
- Seleccionar del dropdown "Categoría"
- Muestra solo gastos de esa categoría

**Por mes:**
- Seleccionar del dropdown "Mes"
- Muestra gastos del período seleccionado

### 5. Ver Estadísticas

**Panel de estadísticas (actualización automática):**
- **Total General:** Suma de todos los gastos
- **Gastos del Mes:** Solo mes actual
- **Promedio Diario:** Total mes / días del mes
- **Categoría Principal:** La más usada

### 6. Gestionar Perfil

1. Clic en dropdown de usuario
2. Seleccionar "Mi Perfil"
3. Editar información personal
4. Cambiar contraseña
5. Configurar 2FA
6. Eliminar cuenta (requiere confirmación)

---

## Troubleshooting

### Problemas Comunes

#### 1. Error: "Port 8080 already in use"

**Causa:** Otro proceso está usando el puerto 8080

**Solución:**
```bash
# Linux/Mac: Encontrar proceso
lsof -i :8080

# Matar proceso
kill -9 [PID]

# O cambiar puerto en application.properties
server.port=8081
```

#### 2. Error: "Cannot resolve @{/ruta}"

**Causa:** Thymeleaf no está correctamente configurado

**Solución:**
```xml
<!-- Verificar dependencia en pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```

#### 3. Estilos CSS no se cargan

**Causa:** Ruta incorrecta o caché del navegador

**Solución:**
```html
<!-- Verificar ruta -->
<link th:href="@{/css/dashboard/dashboard.css}" 
      href="/css/dashboard/dashboard.css" rel="stylesheet">

<!-- Limpiar caché: Ctrl + Shift + R -->
```

#### 4. JavaScript no funciona

**Causa:** Script no cargado o error de sintaxis

**Solución:**
```html
<!-- Bootstrap debe cargarse antes de scripts custom -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
<script th:src="@{/js/gastos/nuevoGasto.js}"></script>

<!-- Abrir consola del navegador (F12) para ver errores -->
```

#### 5. Modal no se abre

**Causa:** Falta Bootstrap JS o ID incorrecto

**Solución:**
```html
<!-- Verificar Bootstrap JS -->
<script src="bootstrap.bundle.min.js"></script>

<!-- Verificar atributos -->
<button data-bs-toggle="modal" data-bs-target="#modalNuevoGasto">

<!-- Verificar ID del modal -->
<div class="modal" id="modalNuevoGasto">
```

### Logs y Debugging

**Ver logs de Spring Boot:**
```bash
# En consola al ejecutar
./mvnw spring-boot:run

# Nivel de log en application.properties
logging.level.com.example.proyectspring=DEBUG
```

**Debugging en IDE:**
1. Colocar breakpoints en controladores
2. Ejecutar en modo debug
3. Revisar variables y stack trace

---

## Contacto y Soporte

- **GitHub:** [Frederickiribarren](https://github.com/Frederickiribarren)
- **Repositorio:** [proyectoGestorDeGastos](https://github.com/Frederickiribarren/proyectoGestorDeGastos)
- **Issues:** [Reportar bug](https://github.com/Frederickiribarren/proyectoGestorDeGastos/issues)

---

*Última actualización: Noviembre 2024*
*Versión: 2.0*
