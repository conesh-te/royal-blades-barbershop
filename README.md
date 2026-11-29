# 💈 Royal Blades Barber Shop — Sistema de Gestión de Citas y Comisiones

Aplicación web empresarial desarrollada en Java (Jakarta EE) para automatizar el agendamiento de citas, la asignación equitativa de servicios entre barberos, el envío de notificaciones por correo electrónico y el cálculo transparente de comisiones e ingresos.

[![Build Status](https://shields.io)](https://github.com/conesh-te/royal-blades-barbershop)
[![Java](https://shields.io)](https://jakarta.ee)
[![Database](https://shields.io)](https://mysql.com)

---

## 📋 Tabla de Contenidos (ToC)
* [1. Resumen Ejecutivo](#-1-resumen-ejecutivo)
  * [Descripción](#descripción)
  * [Problema Identificado](#problema-identificado)
  * [Solución](#solución)
  * [Arquitectura](#arquitectura)
* [2. Requerimientos del Sistema](#-2-requerimientos-del-sistema)
* [3. Instalación y Despliegue](#-3-instalación-y-despliegue)
* [4. Configuración](#-4-configuración)
* [5. Guía de Uso (Manuales)](#-5-guía-de-uso-manuales)
* [6. Guía de Contribución](#-6-guía-de-contribución)
* [7. Roadmap (Versiones Futuras)](#-7-roadmap-versiones-futuras)

📚 **Documentación Extendida:** Consulta los manuales detallados y diagramas técnicos en la **[Wiki oficial del repositorio](https://github.com)**.

---

## 🎯 1. Resumen Ejecutivo

### Descripción
**Royal Blades Barber Shop** es un sistema web responsivo (optimizado para operarse desde una Tablet en recepción que se conecta a una aplicación web) con control de acceso basado en roles (**RBAC**: Administrador/Dueño, Recepcionista y Barbero). Permite administrar la agenda diaria, asignar turnos de forma imparcial, notificar automáticamente a clientes y barberos, y generar cortes financieros en tiempo real.

### Problema Identificado
Previamente, la barbería gestionaba sus citas mediante mensajes de WhatsApp y anotaciones en un cuaderno físico. La asignación de clientes a los barberos se hacía de manera improvisada, generando conflictos internos por percepción de favoritismo. Además, el control de servicios realizados dependía de "fichas o comprobantes de papel" que cada barbero debía resguardar toda la semana para cobrar su comisión, impidiendo a los dueños conocer las ganancias netas reales del negocio de forma rápida y confiable.

### Solución
Se desarrolló una plataforma web centralizada que digitaliza el flujo operativo de principio a fin:
1. **Agendamiento en Tablet:** Sustituye el cuaderno mediante una interfaz web táctil.
2. **Asignación Equitativa Automatizada:** Un algoritmo evalúa la carga diaria de los barberos activos en turno y asigna cada nueva cita al barbero con menos servicios acumulados (o permite selección manual compensando la carga posterior).
3. **Notificaciones Automáticas:** Envía un correo de confirmación vía SMTP al cliente y al barbero al agendar.
4. **Cierre y Reportes Financieros:** Elimina las fichas de papel registrando cada servicio completado en MySQL para calcular automáticamente las comisiones (50% en este caso, pero pueden ser modificadas) y utilidades netas por rango de fechas.

### Arquitectura
El sistema implementa una **Arquitectura Web de 3 Capas con patrón Modelo-Vista-Controlador (MVC)** y flujo **DevOps / Integración Continua**:
* **Capa Cliente (Frontend):** Navegador web / Tablet utilizando HTML5, CSS3, Bootstrap 5 y JSP con escape XSS (`<c:out>`).
* **Capa de Lógica de Negocio (Backend):** Servidor de aplicaciones **Apache Tomcat / GlassFish (Jakarta EE 10)** con Servlets controladores, `WebFilter` para validación de sesiones y roles, seguridad con cifrado **jBCrypt** y consultas parametrizadas (`PreparedStatement`) contra inyección SQL.
* **Capa de Datos y Servicios Externos:** Base de datos relacional **MySQL 8.0** (`royal_blades_db`) conectada vía JDBC y servicio externo **SMTP (Jakarta Mail / Gmail)** con cifrado TLS.
* **Flujo DevOps:** Control de versiones en GitHub (ramas `master`, `develop` y `feature/*`), gestión ágil sincronizada con **Zube Kanban** y pipeline de Integración Continua en **Harness CI Cloud** (sustituto oficial de Drone Cloud) ejecutando pruebas unitarias con **JUnit 5 y Maven Surefire**.

---

## ⚙️ 2. Requerimientos del Sistema

Para compilar, probar y ejecutar la aplicación en producción se requiere:

* **Lenguaje y Plataforma:** Java JDK 17 (o superior) con soporte para **Jakarta EE 10** (`jakarta.jakartaee-api` 10.0.0).
* **Gestor de Proyectos y Construcción:** Apache Maven 3.8+.
* **Servidor de Aplicaciones / Web:** Apache Tomcat 10.1+ o GlassFish 7+ (compatible con empaquetado `.war`).
* **Base de Datos:** MySQL Server 8.0+.
* **Paquetes y Dependencias Adicionales (gestionadas en `pom.xml`):**
  * `mysql-connector-j` (v8.3.0) — Driver oficial JDBC para MySQL.
  * `jbcrypt` (v0.4) — Cifrado unidireccional de contraseñas.
  * `jakarta.mail` — Envío de correos electrónicos de confirmación vía SMTP.
  * `junit-jupiter-api` y `junit-jupiter-engine` (v5.10.2) — Framework de pruebas unitarias automatizadas.
  * Bootstrap 5 (vía CDN jsDelivr) — Diseño responsivo para Tablet.

---

## 🚀 3. Instalación y Despliegue

### A. Instalación del Ambiente de Desarrollo
1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com
   cd royal-blades-barbershop
   ```
2. **Preparar la base de datos:**
   Inicia tu servidor MySQL 8.0 y ejecuta el script de creación de esquema y datos iniciales ubicado en la carpeta `database/` (o raíz del proyecto) para crear la base de datos `royal_blades_db` con las tablas `usuarios`, `barberos`, `clientes`, `servicios` y `citas`.
3. **Compilar el proyecto y descargar dependencias:**
   ```bash
   mvn clean compile
   ```

### B. Ejecución Manual de Pruebas Unitarias (JUnit 5)
Para validar el algoritmo de asignación equitativa (`AsignacionServiceTest`) y el cifrado de contraseñas (`PasswordUtilTest`), ejecuta desde la raíz del proyecto:
```bash
mvn test
```
El resultado esperado debe mostrar `BUILD SUCCESS` con `Failures: 0, Errors: 0`.

### C. Implementación en Producción (Ambiente Local o Nube)

#### Opción 1: Despliegue en Servidor Local (Tomcat / GlassFish — Recomendado para el local)
1. Genera el empaquetado `.war` listo para producción:
   ```bash
   mvn clean package
   ```
2. Localiza el archivo generado en `target/royal-blades-barbershop-1.0-SNAPSHOT.war` (renómbralo a `royal-blades.war` si deseas una URL corta).
3. Copia el archivo `.war` dentro de la carpeta `webapps/` de tu instalación de **Apache Tomcat 10** (o despliégalo desde la consola administrativa de GlassFish).
4. Inicia el servidor Tomcat (`bin/startup.sh` o `bin/startup.bat`).
5. Accede desde el navegador o Tablet en la red local mediante:
   `http://<direccion ip>:<puerto>/royal-blades/` (por ejemplo `http://192.168.1.X:8080/royal-blades/`).

#### Opción 2: Despliegue en la Nube (Render / Railway / Heroku con Docker)
1. Configura una instancia gestionada de **MySQL 8.0** en la nube (ej. Railway o Aiven) y carga el esquema SQL.
2. En tu plataforma PaaS (Heroku / Render), conecta este repositorio de GitHub y define las variables de entorno de producción (`DB_URL`, `DB_USER`, `DB_PASSWORD`, `SMTP_USER`, `SMTP_PASS`).
3. Configura el comando de despliegue para servir el archivo `target/royal-blades-barbershop-1.0-SNAPSHOT.war` sobre un contenedor con Tomcat 10 / JDK 17 y realiza el deploy desde la rama `master`.

---

## 🔧 4. Configuración

### 1. Configuración de Requerimientos (Base de Datos y Correo)
* **Base de Datos MySQL:** Crea un usuario dedicado con privilegios mínimos (`royal_app`) sobre la base de datos `royal_blades_db`.
* **Servicio SMTP (Gmail):** Habilita la verificación en dos pasos en la cuenta de correo de la barbería y genera una **Contraseña de Aplicación** de 16 caracteres para permitir el envío automático mediante Jakarta Mail sin exponer la clave principal.

### 2. Configuración del Producto (Variables y Archivos)
Por seguridad, las credenciales sensibles no están escritas en el código fuente (`hardcoded`), sino que se leen mediante variables de entorno del sistema (`System.getenv()`):

| Variable de Entorno | Descripción | Ejemplo de Valor |
| :--- | :--- | :--- |
| `DB_URL` | Cadena de conexión JDBC a MySQL | `jdbc:mysql://<direccion ip>:<puerto>/royal_blades_db?useSSL=false&serverTimezone=UTC` |
| `DB_USER` | Usuario de la base de datos | `royal_app` |
| `DB_PASSWORD` | Contraseña del usuario de BD | `TuPasswordSeguro2026` |
| `SMTP_USER` | Correo remitente para confirmaciones | `citas@royalblades.com` |
| `SMTP_PASS` | Contraseña de aplicación SMTP | `xxxx xxxx xxxx xxxx` |


---

## 📖 5. Guía de Uso (Manuales)

Para consultar capturas de pantalla paso a paso, visita la **[Wiki del Proyecto](https://github.com)**.

### 👤 Manual para Usuario Final (Recepcionista y Barbero)

#### Rol Recepcionista (Operación en Tablet)
1. **Inicio de Sesión:** Ingresa a la URL del sistema con tu correo y contraseña asignados.
2. **Agendar Nueva Cita:** En el panel principal, haz clic en **Gestión de Citas -> Abrir Agenda**.
3. **Captura de Datos:** Llena el nombre, teléfono y correo del cliente, selecciona el servicio (ej. *Corte de Cabello Clásico*, *Arreglo de Barba*) y elige fecha/hora.
   * *Asignación Automática:* Deja seleccionada la opción `-- Asignación Automática (Menos carga) --` para que el sistema elija al barbero disponible con menos turnos.
