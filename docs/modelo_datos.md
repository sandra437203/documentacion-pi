<div style="padding: 24px 28px; background: linear-gradient(135deg, #2e1a47 0%, #1a1625 70%, #121018 100%); border: 1px solid rgba(179, 136, 255, 0.35); border-radius: 18px; box-shadow: 0 10px 28px rgba(0,0,0,0.4); margin-bottom: 24px;">
  <span style="display: inline-block; background: rgba(179, 136, 255, 0.18); color: #d1c4e9; border: 1px solid rgba(179, 136, 255, 0.4); padding: 4px 12px; border-radius: 999px; font-size: 0.72rem; font-weight: 700; letter-spacing: 0.6px; text-transform: uppercase; margin-bottom: 8px;">
    Apartado 06 · Memoria del Proyecto
  </span>
  <h1 style="margin: 0; font-size: 2.1rem; font-weight: 800; color: #ffffff;">
    6. Modelo de <span style="color: #b388ff;">datos</span>
  </h1>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">6.1. Diagrama Entidad / Relación (E/R)</h2>
  <p>Para guardar de forma ordenada los profesores, sus horarios, los días bloqueados y las solicitudes de permiso, se ha diseñado una base de datos centralizada (<code>proyectodam</code>) a la que se conectan tanto la aplicación móvil como la de escritorio a través de la API REST en Spring Boot:</p>

  <div style="text-align: center; background: rgba(255, 255, 255, 0.95); padding: 16px; border-radius: 14px; border: 1px solid rgba(179, 136, 255, 0.35); margin: 16px 0;">
    <img src="../img/diagrama-er.png" alt="Diagrama Entidad Relación MoscoDays" style="max-width: 100%; width: 650px; border-radius: 8px;">
  </div>
  <p style="font-size: 0.85rem; opacity: 0.85; text-align: center; margin-bottom: 0;"><em>Esquema Entidad/Relación con las entidades principales de MoscoDays.</em></p>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">6.2. Descripción de las tablas principales</h2>
  <p>Información básica que guarda cada tabla de la base de datos en MySQL:</p>

  <table style="display: table; width: 100%; table-layout: fixed; border-collapse: collapse; margin: 12px 0 20px 0; font-size: 0.9rem;">
    <thead>
      <tr style="background: rgba(179, 136, 255, 0.16); color: #ffffff;">
        <th style="width: 26%; padding: 10px 12px; text-align: left; border-bottom: 1px solid rgba(179, 136, 255, 0.35);">Tabla / Entidad</th>
        <th style="width: 37%; padding: 10px 12px; text-align: left; border-bottom: 1px solid rgba(179, 136, 255, 0.35);">Campos principales</th>
        <th style="width: 37%; padding: 10px 12px; text-align: left; border-bottom: 1px solid rgba(179, 136, 255, 0.35);">Función</th>
      </tr>
    </thead>
    <tbody>
      <tr style="border-bottom: 1px solid rgba(255, 255, 255, 0.08);">
        <td style="padding: 10px 12px; font-weight: 700; color: #d1c4e9; vertical-align: top;">PROFESOR<br><code style="font-weight: 400; font-size: 0.8rem; opacity: 0.8;">profesor</code></td>
        <td style="padding: 10px 12px; vertical-align: top;"><code>id</code>, <code>dni</code>, nombre, apellidos, contacto, contraseña, cuerpo y departamento.</td>
        <td style="padding: 10px 12px; vertical-align: top;">Datos y credenciales de acceso de cada docente.</td>
      </tr>
      <tr style="border-bottom: 1px solid rgba(255, 255, 255, 0.08);">
        <td style="padding: 10px 12px; font-weight: 700; color: #d1c4e9; vertical-align: top;">MOSCOSOS SOLICITUDES<br><code style="font-weight: 400; font-size: 0.8rem; opacity: 0.8;">moscosos_solicitudes</code></td>
        <td style="padding: 10px 12px; vertical-align: top;"><code>id</code>, <code>id_profesor</code>, fecha, tipo (lectivo/no lectivo), estado y motivo.</td>
        <td style="padding: 10px 12px; vertical-align: top;">Peticiones de permiso y resolución de dirección.</td>
      </tr>
      <tr style="border-bottom: 1px solid rgba(255, 255, 255, 0.08);">
        <td style="padding: 10px 12px; font-weight: 700; color: #d1c4e9; vertical-align: top;">BLOQUEO CALENDARIO<br><code style="font-weight: 400; font-size: 0.8rem; opacity: 0.8;">bloqueo_calendario</code></td>
        <td style="padding: 10px 12px; vertical-align: top;"><code>id</code>, fecha inicio, fecha fin y tipo de bloqueo.</td>
        <td style="padding: 10px 12px; vertical-align: top;">Días bloqueados en los que no se pueden solicitar permisos.</td>
      </tr>
      <tr style="border-bottom: 1px solid rgba(255, 255, 255, 0.08);">
        <td style="padding: 10px 12px; font-weight: 700; color: #d1c4e9; vertical-align: top;">GRUPO ALUMNADO<br><code style="font-weight: 400; font-size: 0.8rem; opacity: 0.8;">grupo_alumnado</code></td>
        <td style="padding: 10px 12px; vertical-align: top;"><code>id</code>, <code>cod_grupo</code> y datos del curso.</td>
        <td style="padding: 10px 12px; vertical-align: top;">Cursos y grupos de alumnos del instituto.</td>
      </tr>
      <tr style="border-bottom: 1px solid rgba(255, 255, 255, 0.08);">
        <td style="padding: 10px 12px; font-weight: 700; color: #d1c4e9; vertical-align: top;">SESIÓN HORARIO<br><code style="font-weight: 400; font-size: 0.8rem; opacity: 0.8;">sesion_horario</code></td>
        <td style="padding: 10px 12px; vertical-align: top;"><code>id</code>, día de la semana, hora inicio y hora fin.</td>
        <td style="padding: 10px 12px; vertical-align: top;">Tramos horarios de clase para determinar el turno (mañana/tarde).</td>
      </tr>
      <tr style="border-bottom: 1px solid rgba(255, 255, 255, 0.08);">
        <td style="padding: 10px 12px; font-weight: 700; color: #d1c4e9; vertical-align: top;">TABLAS INTERMEDIAS<br><code style="font-weight: 400; font-size: 0.8rem; opacity: 0.8;">sesion_profesor / sesion_grupo</code></td>
        <td style="padding: 10px 12px; vertical-align: top;">Claves foráneas (<code>id_sesion</code>, <code>id_profesor</code>, <code>id_grupo</code>).</td>
        <td style="padding: 10px 12px; vertical-align: top;">Tablas asociativas generadas por JPA/Hibernate para vincular sesiones con docentes y grupos.</td>
      </tr>
      <tr>
        <td style="padding: 10px 12px; font-weight: 700; color: #d1c4e9; vertical-align: top;">CONFIGURACIÓN<br><code style="font-weight: 400; font-size: 0.8rem; opacity: 0.8;">configuracion</code></td>
        <td style="padding: 10px 12px; vertical-align: top;"><code>id</code>, curso escolar, días máximos y cupos por turno.</td>
        <td style="padding: 10px 12px; vertical-align: top;">Parámetros de la Instrucción 1/2026 editables cada curso.</td>
      </tr>
    </tbody>
  </table>

  <div style="text-align: center; background: rgba(255, 255, 255, 0.95); padding: 12px; border-radius: 14px; border: 1px solid rgba(179, 136, 255, 0.35); margin: 16px 0 8px 0;">
    <img src="../img/BD.png" alt="Estructura física de la base de datos proyectodam en phpMyAdmin" style="max-width: 100%; width: 720px; border-radius: 8px;">
  </div>
  <p style="font-size: 0.85rem; opacity: 0.85; text-align: center; margin-bottom: 0;"><em>Implementación física de las tablas en MySQL (phpMyAdmin) generadas mediante Spring Data JPA.</em></p>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">6.3. Relaciones entre entidades</h2>
  <ul style="margin-bottom: 0;">
    <li><strong>PROFESOR &rarr; MOSCOSOS SOLICITUDES (1:N):</strong> Un profesor puede realizar varias solicitudes de permiso a lo largo del curso, pero cada solicitud pertenece a un único docente.</li>
    <li><strong>PROFESOR &harr; SESIÓN HORARIO (N:M mediante <code>sesion_profesor</code>):</strong> Un profesor imparte múltiples sesiones semanales y una sesión (como desdobles, apoyos o guardias) puede estar asociada a varios docentes.</li>
    <li><strong>GRUPO ALUMNADO &harr; SESIÓN HORARIO (N:M mediante <code>sesion_grupo</code>):</strong> Un grupo de alumnos tiene múltiples sesiones a la semana y una misma sesión horaria puede agrupar a varios cursos o grupos simultáneamente.</li>
  </ul>
</div>