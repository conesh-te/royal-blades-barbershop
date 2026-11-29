# 💈 Royal Blades Barber Shop — Sistema de Gestión de Citas y Comisiones

Aplicación web empresarial desarrollada en Java (Jakarta EE) para automatizar el agendamiento de citas, la asignación equitativa de servicios entre barberos, el envío de notificaciones por correo electrónico y el cálculo transparente de comisiones e ingresos.

[![Build Status](https://img.shields.io/badge/Harness%20CI-Passing-brightgreen)](https://github.com/conesh-te/royal-blades-barbershop)
[![Java](https://img.shields.io/badge/Java-17%20%7C%20Jakarta%20EE%2010-orange)](https://jakarta.ee/)
[![Database](https://img.shields.io/badge/MySQL-8.0-blue)](https://www.mysql.com/)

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

📚 **Documentación Extendida:** Consulta los manuales detallados y diagramas técnicos en la **[Wiki oficial del repositorio](https://github.com/conesh-te/royal-blades-barbershop/wiki)**.

---

## 🎯 1. Resumen Ejecutivo

### Descripción
**Royal Blades Barber Shop** es un sistema web responsivo (optimizado para operarse desde una Tablet en recepción) con control de acceso basado en roles (**RBAC**: Administrador/Dueño, Recepcionista y Barbero). Permite administrar la agenda diaria, asignar turnos de forma imparcial, notificar automáticamente a clientes y barberos, y generar cortes financieros en tiempo real.

### Problema Identificado
Previamente, la barbería gestionaba sus citas mediante mensajes de WhatsApp y anotaciones en un cuaderno físico. La asignación de clientes a los barberos se hacía de manera improvisada, generando conflictos internos por percepción de favoritismo. Además, el control de servicios realizados dependía de "fichas o comprobantes de papel" que cada barbero debía resguardar toda la semana para cobrar su comisión del 50%, impidiendo a los dueños conocer las ganancias netas reales del negocio de forma rápida y confiable.

### Solución
Se desarrolló una plataforma centralizada que digitaliza el flujo operativo de principio a fin:
1. **Agendamiento en Tablet:** Sustituye el cuaderno mediante una interfaz web táctil.
2. **Asignación Equitativa Automatizada:** Un algoritmo evalúa la carga diaria de los barberos activos en turno y asigna cada nueva cita al barbero con menos servicios acumulados (o permite selección manual compensando la carga posterior).
3. **Notificaciones Automáticas:** Envía un correo de confirmación vía SMTP al cliente y al barbero al agendar.
4. **Cierre y Reportes Financieros:** Elimina las fichas de papel registrando cada servicio completado en MySQL para calcular automáticamente las comisiones (50%) y utilidades netas por rango de fechas.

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
   git clone https://github.com/conesh-te/royal-blades-barbershop.git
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
   `http://<dirección ip>:<puerto>/royal-blades/` (o usando la IP privada del servidor en el local, por ejemplo `http://192.168.1.X:8080/royal-blades/`).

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
| `DB_URL` | Cadena de conexión JDBC a MySQL | `jdbc:mysql://<dirección ip>:3306/royal_blades_db?useSSL=false&serverTimezone=UTC` |
| `DB_USER` | Usuario de la base de datos | `royal_app` |
| `DB_PASSWORD` | Contraseña del usuario de BD | `TuPasswordSeguro2026` |
| `SMTP_USER` | Correo remitente para confirmaciones | `citas@royalblades.com` |
| `SMTP_PASS` | Contraseña de aplicación SMTP | `xxxx xxxx xxxx xxxx` |

*(Nota: Para desarrollo local en Apache NetBeans o terminal, asegúrate de exportar estas variables antes de iniciar el servidor de aplicaciones).*

---

## 📖 5. Guía de Uso (Manuales)

Para consultar capturas de pantalla paso a paso, visita la **[Wiki del Proyecto](https://github.com/conesh-te/royal-blades-barbershop/wiki)**.

### 👤 Manual para Usuario Final (Recepcionista y Barbero)

#### Rol Recepcionista (Operación en Tablet)
1. **Inicio de Sesión:** Ingresa a la URL del sistema con tu correo y contraseña asignados.
2. **Agendar Nueva Cita:** En el panel principal, haz clic en **Gestión de Citas -> Abrir Agenda**.
3. **Captura de Datos:** Llena el nombre, teléfono y correo del cliente, selecciona el servicio (ej. *Corte de Cabello Clásico*, *Arreglo de Barba*) y elige fecha/hora.
   * *Asignación Automática:* Deja seleccionada la opción `-- Asignación Automática (Menos carga) --` para que el sistema elija al barbero disponible con menos turnos.
   * *Asignación Manual:* Si el cliente pide a un barbero específico, selecciónalo en la lista (el sistema ajustará su contador para mantener la equidad).
4. **Confirmación y Cobro:** Haz clic en **Agendar Cita** (se enviará el correo automático). Al concluir el servicio en el local, ubica la cita en la tabla derecha y presiona el botón verde **Cobrar** (cambia estado a `COMPLETADA` y suma la comisión) o la **X** roja para cancelar.

#### Rol Barbero
1. **Consulta de Agenda y Comisiones:** Al iniciar sesión con perfil `BARBERO`, el sistema restringe el acceso administrativo.
2. Ingresa a **Gestión de Citas** para visualizar tus turnos asignados del día, o entra a **Reportes y Comisiones** para consultar únicamente el desglose de tus servicios completados y el monto acumulado a cobrar.

### 🛠️ Manual para Usuario Administrador / Dueño
1. **Acceso Privilegiado:** Inicia sesión con una cuenta de rol `ADMIN` (ej. `admin@royalblades.com`).
2. **Administración de Personal y Turnos (`Barberos.jsp`):**
   * En el panel principal selecciona **Usuarios y Barberos -> Administrar Personal**.
   * **Alta de Usuarios:** Llena el formulario izquierdo (Nombre, Correo, Contraseña temporal y Rol: *Barbero*, *Recepción* o *Administrador*) y guarda. La contraseña se cifra automáticamente con BCrypt.
   * **Control de Turno:** En la tabla derecha puedes activar o pausar el turno de cada barbero (`En Turno` / `Pausar turno`) para que el algoritmo solo asigne citas al personal presente.
3. **Reportes Financieros Globales (`Reportes.jsp`):**
   * Selecciona **Reportes y Comisiones -> Ver Reportes**.
   * Filtra por **Fecha inicio** y **Fecha fin** para visualizar los **Ingresos Brutos**, el **Total de Comisiones a Barberos (50%)** y la **Utilidad Neta de la Barbería** desglosada por cada empleado.

---

## 🤝 6. Guía de Contribución

Este proyecto sigue un flujo de trabajo basado en **Gitflow** (`master` para producción estable y `develop` para integración) vinculado a los *Issues* y *Milestones* del repositorio. Para contribuir:

1. **Haz un Fork y clona el repositorio:**
   ```bash
   git clone https://github.com/conesh-te/royal-blades-barbershop.git
   cd royal-blades-barbershop
   ```
2. **Sincroniza la rama `develop` y crea un nuevo branch único** para tu tarea o issue (por ejemplo, `feature/nueva-funcionalidad` o `fix/correccion-agenda`):
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/nombre-de-tu-tarea
   ```
3. **Desarrolla y prueba tus cambios:** Asegúrate de que el código compile y pase todas las pruebas unitarias ejecutando `mvn test`.
4. **Haz commit de tus cambios** con un mensaje descriptivo referenciando el número de Issue:
   ```bash
   git add .
   git commit -m "feat: implementa filtro de citas por fecha (Ref #4)"
   ```
5. **Sube tu branch a GitHub:**
   ```bash
   git push origin feature/nombre-de-tu-tarea
   ```
6. **Envía un Pull Request (PR):**
   * En GitHub, dirígete a la pestaña **Pull Requests** y haz clic en **New Pull Request**.
   * Selecciona como rama base `develop` y como rama de comparación tu branch (`feature/nombre-de-tu-tarea`).
   * Describe los cambios realizados y vincula el Issue correspondiente.
7. **Espera la revisión y el Merge:**
   * El pipeline de **Harness CI** ejecutará automáticamente `mvn test`. Una vez que las pruebas estén en verde (`Success`) y el líder del proyecto apruebe el PR, se realizará el **merge** hacia `develop` (y posteriormente hacia `master` en el siguiente release).

---

## 🗺️ 7. Roadmap (Versiones Futuras)

De acuerdo con la planificación y alcance documentado en el repositorio (Issue #7 — Milestone `v2.0-futuro`), las siguientes funcionalidades están programadas para próximas iteraciones:

- [ ] **Catálogo Dinámico de Servicios y Precios (`RF-0007`):** Interfaz administrativa para crear, editar precios, modificar porcentajes de comisión y desactivar servicios sin depender de scripts SQL.
- [ ] **Reloj Checador de Asistencia (`RF-0008`):** Registro automatizado de entradas y salidas de barberos con historial de puntualidad vinculado al estatus `en_turno`.
- [ ] **Soporte Multi-Sucursal:** Escalabilidad de la base de datos y despliegue en dominio propio con hosting en la nube para gestionar las próximas dos sucursales planeadas por el cliente.
- [ ] **Portal de Auto-Agendamiento para Clientes:** Vista pública web para que los clientes reserven directamente desde su celular sin pasar por recepción.
- [ ] **Exportación de Reportes:** Descarga directa de cortes financieros y recibos de comisiones en formato PDF y Excel.
