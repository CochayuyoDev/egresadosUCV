# Egresoft: seguimiento de egresados

Aplicación de escritorio en Java para gestionar las capacitaciones dirigidas a egresados y registrar su participación. Proyecto universitario en equipo, Universidad César Vallejo (2023-2024).

![Inicio de sesión](docs/egresoft_1.png)
![Menú principal](docs/egresoft_2.png)

## Funciones

- **Egresados:** registro, edición, búsqueda por código y datos laborales (área de trabajo, especialización y perfil).
- **Capacitaciones:** alta, edición, búsqueda e historial de participación.
- **Invitaciones** por correo electrónico.
- **Asistencias:** importación de compromisos y asistencias desde Excel.
- **Reportes** y exportación a Excel.
- **Usuarios:** registro, verificación por correo y recuperación de contraseña.

## Tecnologías

Java 20 (Swing, NetBeans/Ant), MySQL con JDBC, Apache POI y JavaMail.

## Cómo ejecutarlo

1. Abre la carpeta como proyecto en NetBeans con JDK 20 o superior.
2. Define las variables de entorno:

| Variable | Uso | Por defecto |
|---|---|---|
| `DB_URL` | Conexión JDBC | `jdbc:mysql://localhost:3306/prueba1` |
| `DB_USER` | Usuario de MySQL | `root` |
| `DB_PASSWORD` | Contraseña de MySQL | vacía |
| `MAIL_USER` | Cuenta de Gmail que envía los correos | vacía |
| `MAIL_PASSWORD` | Contraseña de aplicación de Gmail | vacía |

3. Ejecuta la clase principal `Egresados.Egresados`.

> El script de la base de datos no está incluido en el repositorio.

## Estructura

| Carpeta | Contenido |
|---|---|
| `src/Egresados` | Ventanas de la aplicación |
| `src/Capacitaciones` | Lógica de capacitaciones |
| `src/Excel` | Importación y exportación |
| `src/Reportes` | Reportes |
| `src/metodos` | Acceso a datos y correo |
