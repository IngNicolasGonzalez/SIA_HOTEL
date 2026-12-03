# SIA-Hotel — Sistema de Gestión Hotelera

Aplicación web para administrar la operación de un hotel boutique real de 14 habitaciones en Chía, Cundinamarca (Colombia): reservas, check-in/check-out, pagos, limpieza, habitaciones y huéspedes, con módulos separados por rol de usuario.

Proyecto académico de Ingeniería de Software — Universitaria de Colombia, 2026.

---

## Funcionalidades

| Módulo | Rol | Qué permite hacer |
|---|---|---|
| **Administración** | Administrador | Dashboard, habitaciones, reservas, usuarios, calendario tipo Gantt, códigos promocionales, historial |
| **Recepción** | Recepcionista | Reservas, check-in/check-out, pagos, calendario de disponibilidad |
| **Limpieza** | Personal de aseo | Estado de habitaciones, reporte de problemas, marcar habitaciones como listas |
| **Cliente** | Huésped | Ver habitaciones, crear reservas, historial, editar perfil |
| **Sitio web** | Público | Vitrina del hotel y reserva de habitaciones |

**Características técnicas**

- Autenticación con roles (administrador, recepcionista, limpieza, cliente)
- Contraseñas cifradas con bcrypt
- API REST en PHP con autenticación por API Key
- Consultas con *prepared statements* contra inyección SQL
- Calendario de reservas con colores por estado
- Subida de fotos de habitaciones
- Códigos de descuento y promociones
- Historial de acciones por reserva y estado *No Show*
- Cálculo automático de IVA (19 %)
- **92 pruebas automatizadas con Jest** (61 unitarias y 31 de API)

---

## Tecnologías

| Capa | Tecnología |
|---|---|
| Frontend | HTML5, CSS3, JavaScript (vanilla) |
| Backend | PHP 8.2 |
| Base de datos | MySQL / MariaDB |
| Servidor local | XAMPP |
| Pruebas | Jest (Node.js) |

---

## Proceso de desarrollo

El sistema se construyó a partir de las necesidades reales del hotel:

1. **Levantamiento de requerimientos:** entrevistas a la propietaria y encuestas a recepcionistas, personal de limpieza y huéspedes.
2. **Análisis:** revisión de la plataforma que usaba el hotel, que presentaba sobreventa de habitaciones y reportes de ventas incompletos.
3. **Diseño:** casos de uso, diagramas de secuencia, diagrama de clases UML, modelo entidad-relación y prototipo de interfaz.
4. **Gestión del proyecto:** trabajo por sprints con Scrum y matriz de 100 riesgos con estrategias de mitigación.
5. **Desarrollo y pruebas:** implementación por módulos y pruebas automatizadas.

---

## Instalación local

**Requisitos:** [XAMPP](https://www.apachefriends.org/) y [Node.js](https://nodejs.org/) (solo para las pruebas).

1. Clonar el repositorio dentro de la carpeta de XAMPP:
   ```bash
   cd C:\xampp\htdocs
   git clone https://github.com/Batties16/SIA_HOTEL.git casona
   ```
2. Configurar la misma clave de API en `js/config.js` (`window.API_KEY`) y en `api.php` (`$API_SECRET`).
3. Iniciar **Apache** y **MySQL** desde XAMPP.
4. En phpMyAdmin, crear la base de datos `casona_santa_rosa` e importar `database/casona_santa_rosa.sql`.
5. Abrir `http://localhost/casona/index.html` (si Apache usa otro puerto, agregarlo, por ejemplo `localhost:8080`).

---

## Pruebas

```bash
npm install
npm test              # las 92 pruebas
npm run test:unit     # 61 pruebas unitarias
npm run test:api      # 31 pruebas de API (requiere XAMPP en ejecución)
```

Incluyen pruebas de humo, caja negra, caja blanca, integración, datos, seguridad, rendimiento, estrés, regresión y aceptación.

---

## Estructura

```
├── index.html          Login y registro
├── admin.html          Panel de administración
├── recepcion.html      Módulo de recepción
├── limpieza.html       Módulo de limpieza
├── cliente.html        Portal del huésped
├── web.html            Sitio público del hotel
├── api.php             API REST
├── upload.php          Subida de fotos
├── funciones.js        Lógica de negocio (funciones probadas)
├── js/                 Configuración, autenticación, acceso a la API y UI compartida
├── css/                Estilos
├── database/           Script SQL con esquema y datos de ejemplo
└── tests/              Pruebas unitarias, de API y de frontend
```

---

## Equipo

Proyecto desarrollado en equipo por:

- **Fabio Nicolás González Plazas** — [GitHub](https://github.com/Batties16)
- **Eric David Reyes Benítez**
- **Brayan Cárdenas Rodríguez**
