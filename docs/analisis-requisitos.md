<div style="padding: 24px 28px; background: linear-gradient(135deg, #2e1a47 0%, #1a1625 70%, #121018 100%); border: 1px solid rgba(179, 136, 255, 0.35); border-radius: 18px; box-shadow: 0 10px 28px rgba(0,0,0,0.4); margin-bottom: 24px;">
  <span style="display: inline-block; background: rgba(179, 136, 255, 0.18); color: #d1c4e9; border: 1px solid rgba(179, 136, 255, 0.4); padding: 4px 12px; border-radius: 999px; font-size: 0.72rem; font-weight: 700; letter-spacing: 0.6px; text-transform: uppercase; margin-bottom: 8px;">
    Apartado 03 · Memoria del Proyecto
  </span>
  <h1 style="margin: 0; font-size: 2.1rem; font-weight: 800; color: #ffffff;">
    3. Análisis de <span style="color: #b388ff;">requisitos</span>
  </h1>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">3.1. Requisitos funcionales</h2>
  <p>Define qué debe hacer <strong>MoscoDays</strong>, qué acciones puede realizar cada perfil y qué procesos gestiona según la <strong>Instrucción 1/2026</strong>:</p>
  
  <h3 style="color: #d1c4e9; font-size: 1.05rem; margin-top: 16px;">Funcionalidades que debe ofrecer la aplicación</h3>
  <ul>
    <li><strong>Acceso con usuario y contraseña:</strong> Cada persona entra con su cuenta para ver únicamente las opciones de su perfil.</li>
    <li><strong>Consulta de días disponibles:</strong> El profesor puede ver al instante cuántos días libres le quedan, cuántos ha gastado y cuáles están pendientes.</li>
    <li><strong>Solicitud de días y aviso de normas:</strong> Al elegir una fecha, el programa avisa si el día está bloqueado, si se pide fuera de plazo, si son días seguidos o si se supera el límite diario.</li>
    <li><strong>Bloqueo de fechas en el calendario:</strong> Dirección puede marcar días no disponibles (evaluaciones, fiestas locales o inicio y fin de curso).</li>
    <li><strong>Control de cupo diario por turno:</strong> Cálculo automático del máximo de profesores que pueden faltar el mismo día en turno de mañana o de tarde.</li>
    <li><strong>Resolución motivada:</strong> Opción para que el equipo directivo apruebe o deniegue peticiones escribiendo el motivo.</li>
    <li><strong>Funciones previstas para próximos sprints:</strong> Importación automática de datos desde archivos XML, envío completo de solicitudes desde el móvil e informes para dirección.</li>
  </ul>

  <h3 style="color: #d1c4e9; font-size: 1.05rem; margin-top: 16px;">Acciones que podrá realizar cada tipo de usuario</h3>
  <ul>
    <li><strong>Profesor (App Móvil):</strong> Iniciar sesión, consultar su saldo de días, ver sus grupos y horarios, pedir un día libre y revisar el estado de sus peticiones.</li>
    <li><strong>Equipo Directivo (App Escritorio):</strong> Revisar las solicitudes recibidas, comprobar las alertas de las normas y el cupo diario, y aprobar o rechazar cada petición indicando el motivo.</li>
    <li><strong>Administrador (App Escritorio):</strong> Configurar el curso escolar, bloquear fechas en el calendario, ajustar los límites por turno y gestionar usuarios, grupos y horarios.</li>
  </ul>

  <h3 style="color: #d1c4e9; font-size: 1.05rem; margin-top: 16px;">Procesos que permitirá gestionar</h3>
  <ul style="margin-bottom: 0;">
    <li><strong>Gestión de acceso y organización (Sprint 3):</strong> Control de cuentas de usuario, roles, grupos de alumnos y sesiones horarias.</li>
    <li><strong>Calendario escolar y turnos (Sprint 2):</strong> Bloqueo de días no lectivos o restringidos y control del límite diario por turno.</li>
    <li><strong>Validación y resolución de permisos (Sprint 2 + próximos sprints):</strong> Comprobación de las reglas de la Instrucción 1/2026 y resolución expresa por parte de dirección.</li>
    <li><strong>Carga de datos e informes (Próximos sprints):</strong> Importación inicial desde ficheros XML y listados de seguimiento del curso.</li>
  </ul>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">3.2. Requisitos no funcionales</h2>
  <p>Condiciones técnicas y de calidad que debe cumplir el sistema para funcionar bien en el centro:</p>
  <ul style="margin-bottom: 0;">
    <li><strong>Seguridad:</strong> Acceso protegido con usuario y contraseña, guardando solo los datos personales necesarios y restringiendo cada pantalla según el rol.</li>
    <li><strong>Rendimiento:</strong> Carga rápida de pantallas y comprobación inmediata de saldos, fechas bloqueadas y cupos sin tiempos de espera.</li>
    <li><strong>Usabilidad:</strong> Interfaz sencilla e intuitiva, con avisos visuales claros para distinguir cuándo un día está bloqueado por norma y cuándo es solo informativo.</li>
    <li><strong>Compatibilidad:</strong> Funcionamiento multiplataforma con app de escritorio para Windows (C# / WPF) y app móvil (Flutter / Dart) adaptable a distintos teléfonos.</li>
    <li><strong>Disponibilidad:</strong> Acceso continuo a la base de datos durante toda la jornada escolar para consultar y tramitar permisos en cualquier momento.</li>
  </ul>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">3.3. Usuarios y roles</h2>
  <p>El sistema cuenta con tres perfiles según sus permisos en el centro:</p>
  <table style="display: table; width: 100%; table-layout: fixed; border-collapse: collapse; margin: 12px 0 0 0; font-size: 0.92rem;">
    <thead>
      <tr style="background: rgba(179, 136, 255, 0.16); color: #ffffff;">
        <th style="width: 22%; padding: 12px 14px; text-align: left; vertical-align: middle; border-bottom: 1px solid rgba(179, 136, 255, 0.35);">Tipos de usuarios</th>
        <th style="width: 34%; padding: 12px 14px; text-align: left; vertical-align: middle; border-bottom: 1px solid rgba(179, 136, 255, 0.35);">Permisos de cada usuario</th>
        <th style="width: 44%; padding: 12px 14px; text-align: left; vertical-align: middle; border-bottom: 1px solid rgba(179, 136, 255, 0.35);">Acciones permitidas para cada perfil</th>
      </tr>
    </thead>
    <tbody>
      <tr style="border-bottom: 1px solid rgba(255, 255, 255, 0.08);">
        <td style="padding: 12px 14px; font-weight: 700; color: #d1c4e9; text-align: left; vertical-align: top;">Profesor<br><span style="font-weight: 400; font-size: 0.82rem; opacity: 0.8;">(App Móvil)</span></td>
        <td style="padding: 12px 14px; text-align: left; vertical-align: top;">Solo accede a sus datos, saldo, horario y solicitudes propias.</td>
        <td style="padding: 12px 14px; text-align: left; vertical-align: top;">Iniciar sesión, ver sus días disponibles, consultar grupos/sesiones, pedir permisos y revisar su estado.</td>
      </tr>
      <tr style="border-bottom: 1px solid rgba(255, 255, 255, 0.08);">
        <td style="padding: 12px 14px; font-weight: 700; color: #d1c4e9; text-align: left; vertical-align: top;">Equipo Directivo<br><span style="font-weight: 400; font-size: 0.82rem; opacity: 0.8;">(App Escritorio)</span></td>
        <td style="padding: 12px 14px; text-align: left; vertical-align: top;">Ve todas las solicitudes del centro, cupos por turno y puede resolverlas.</td>
        <td style="padding: 12px 14px; text-align: left; vertical-align: top;">Revisar peticiones, comprobar avisos de la Instrucción 1/2026, ver ausencias por día y aprobar o denegar con motivo.</td>
      </tr>
      <tr>
        <td style="padding: 12px 14px; font-weight: 700; color: #d1c4e9; text-align: left; vertical-align: top;">Administrador<br><span style="font-weight: 400; font-size: 0.82rem; opacity: 0.8;">(App Escritorio)</span></td>
        <td style="padding: 12px 14px; text-align: left; vertical-align: top;">Control total de configuración del curso, calendario y cuentas.</td>
        <td style="padding: 12px 14px; text-align: left; vertical-align: top;">Gestionar usuarios y roles, bloquear días en el calendario, fijar cupos por turno, organizar grupos/horarios e importar XML (en próximos sprints).</td>
      </tr>
    </tbody>
  </table>
</div>