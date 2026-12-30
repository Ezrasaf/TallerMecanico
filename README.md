# 🛠️ Sistema de Gestión para Taller Mecánico  
### Proyecto Académico – Paradigma Orientado a Objetos (UADE)

Este proyecto implementa un **sistema integral para la gestión operativa de un taller mecánico**, incluyendo manejo de clientes, vehículos, órdenes de trabajo, servicios, repuestos e historial por empleado.

Diseñado en **Java**, con arquitectura en capas, **principios SOLID**, **patrones GRASP**, persistencia en **archivos CSV** y una interfaz gráfica en **Swing**.

Presentacion: https://gamma.app/docs/Sistema-de-Gestion-para-Taller-Mecanico-sk2prxrmf6xqv9k

---

## 📸 Vista General del Proyecto

![Dashboard](img/Dashboard.png)

---

# 📦 Objetivos del Sistema

- Digitalizar las operaciones del taller  
- Registrar clientes y sus vehículos  
- Crear y administrar órdenes de trabajo  
- Controlar servicios y repuestos utilizados  
- Asignar mecánicos y validar su disponibilidad  
- Registrar historial por empleado  
- Conservar los datos entre ejecuciones en **archivos CSV**  

---

# 🧩 Arquitectura del Sistema

El diseño cumple con POO, SOLID y GRASP, y está organizado en **3 capas principales**:

---

## **1️⃣ Capa de Dominio (Modelo)**

Contiene las entidades fundamentales del negocio:

- `Cliente`
- `Empleado` (subclases: `Mecanico`, `Recepcionista`)
- `Vehiculo`
- `OrdenDeTrabajo`
- `LineaServicio`
- `ItemRepuesto`
- `Historial`

📌 **UML (vista general del sistema):**

![UML](img/Tallersistemamejorado.png)

---

## **2️⃣ Capa de Datos (Persistencia – Repositorios + archivos CSV)**

Persistencia en archivos de texto con campos separados por `;`, dentro de la carpeta `/data`:

- `RepoClientesArchivo`
- `RepoVehiculosArchivo`
- `RepoRepuestosArchivo`
- `RepoServiciosArchivo`
- `RepoOrdenesArchivo`
- `RepoEmpleadosArchivo`

Características:

- Interfaces de repositorio para clientes, empleados, órdenes y vehículos  
- Capa de acceso a datos separada de la lógica de negocio  

---

## **3️⃣ Capa de Presentación (Swing UI)**

### 👤 **Gestión de Clientes**
![Clientes](img/Dashboard.png)

---

### 🚗 **Gestión de Vehículos**
![Vehículos](img/Vehiculos.png)

---

### 🛠️ **Gestión de Empleados**
![Empleados](img/Empleados.png)

---

### 📄 **Órdenes de Trabajo**
Incluye:
- Estado  
- Prioridad  
- Mecánico asignado  
- Fecha de ingreso  
- Diagnóstico  
- Horas trabajadas  
- Servicios y repuestos  

![Orden de Trabajo](img/OT.png)

---

# ⚙️ Funcionalidades Principales

### ✔ Gestión de Clientes y Vehículos  
- ABM completo  
- Relación 1:N cliente → vehículos  

### ✔ Gestión de Órdenes de Trabajo  
- Número autoincremental  
- Estado, prioridad, diagnóstico  
- Servicios y repuestos incluidos  
- Cálculo automático del costo total  

### ✔ Control de Disponibilidad del Mecánico  
Cada mecánico puede tener **máximo 2 órdenes activas**.

### ✔ Historial por Empleado  
Se puede consultar:  
- Fecha  
- Cliente  
- Vehículo  
- Tareas realizadas  
- Tiempo empleado  

### ✔ Persistencia en archivos  
Los datos se guardan en archivos CSV y se recuperan al volver a abrir el sistema.

---

# 🧠 Principios de Diseño Aplicados

## **🔹 SOLID**

| Principio | Aplicación |
|----------|------------|
| SRP | Repositorios separados por entidad, controladores independientes |
| OCP | Nuevas vistas o lógicas sin modificar código existente |
| LSP | `Mecanico` y `Recepcionista` sustituyen a `Empleado` sin romper nada |
| ISP | Interfaces pequeñas (`Facturable`) |
| DIP | Controladores dependen de interfaces / abstracciones, no de implementaciones concretas |

---

## **🔹 GRASP**

- **Controller:** controladores por entidad → menos acoplamiento  
- **Information Expert:** Orden calcula su total; Mecánico sabe si está disponible  
- **Creator:** OrdenController crea órdenes y asignaciones  
- **Low Coupling / High Cohesion:** vistas separadas de la lógica  
- **Indirection:** capa controladores gestiona la comunicación entre UI y repositorios  

---

# 🔥 Mejoras Implementadas (Segunda Entrega)

- ✔ Nombre agregado a empleados  
- ✔ Archivo normalizado para empleados  
- ✔ Combo de selección con nombres completos  
- ✔ Historial completo por mecánico  
- ✔ Validación de órdenes activas por empleado  
- ✔ Reestructuración de controladores  
- ✔ Nuevos métodos en los repositorios  
- ✔ UML actualizado con nuevas clases y componentes  

---

# 🗂️ Estructura del Proyecto

```text
/src
   App.java
   AppNoGUI.java
   /dominio
      /cliente
      /empleado
      /orden
      /vehiculo
      ...
   /Datos
      RepositorioClientes.java
      RepositorioOrdenes.java
      ...
      /archivo
         RepoClientesArchivo.java
         RepoOrdenesArchivo.java
         ...
   /controlador
      ClienteController.java
      OrdenController.java
      DashboardControlador.java
      ...
   /vista
      DashboardView.java
      OrdenView.java
      ...
/data
   clientes.csv
   ordenes.csv
   ...
```

---

# ▶️ Cómo Ejecutarlo

1. Clonar el repositorio
2. Abrir el proyecto en IntelliJ IDEA (las pantallas usan formularios `.form` de su diseñador)
3. Ejecutar la clase `App.java`
4. Navegar desde el Dashboard

No hace falta instalar una base de datos. Para probar la lógica sin interfaz gráfica, ejecutar `AppNoGUI.java`.

---

# 🧪 Validaciones

- Validación de disponibilidad de mecánicos  
- Validaciones de entradas en formularios Swing  

---

# 📘 Tecnologías Utilizadas

- **Java 17**  
- **Swing**  
- **Persistencia en archivos CSV**  
- **UML + Buenas Prácticas de Diseño**  
- **Git & GitHub**  

---

# 👤 Autor

**Ezra Safadie**  
Estudiante de Ingeniería en Informática (UADE)  
Intereses: Backend, Datos, Automatización, IA.

---

# ⭐ Valor para Portfolio

Este proyecto demuestra:

- Programación orientada a objetos sólida  
- Arquitectura por capas con repositorios
- Dominio de patrones SOLID y GRASP  
- Construcción de una aplicación real con reglas de negocio  
- Uso profesional de Swing  
- Persistencia en archivos con Java 
- UML aplicado a un caso real  


