<div style="padding: 24px 28px; background: linear-gradient(135deg, #2e1a47 0%, #1a1625 70%, #121018 100%); border: 1px solid rgba(179, 136, 255, 0.35); border-radius: 18px; box-shadow: 0 10px 28px rgba(0,0,0,0.4); margin-bottom: 24px;">
  <span style="display: inline-block; background: rgba(179, 136, 255, 0.18); color: #d1c4e9; border: 1px solid rgba(179, 136, 255, 0.4); padding: 4px 12px; border-radius: 999px; font-size: 0.72rem; font-weight: 700; letter-spacing: 0.6px; text-transform: uppercase; margin-bottom: 8px;">
    Apartado 01 · Memoria del Proyecto
  </span>
  <h1 style="margin: 0; font-size: 2.1rem; font-weight: 800; color: #ffffff;">
    1. Presentación del <span style="color: #b388ff;">proyecto</span>
  </h1>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">Nombre de la aplicación</h2>
  <p style="margin-bottom: 0;"><strong>MoscoDays</strong> — Sistema de gestión digital de permisos por asuntos particulares (<em>moscosos</em>).</p>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">Descripción general</h2>
  <p><strong>MoscoDays</strong> es una solución multiplataforma compuesta por una <strong>aplicación de escritorio (WPF / C#)</strong> y una <strong>aplicación móvil (Flutter / Dart)</strong> desarrollada para digitalizar, centralizar y agilizar la tramitación de los permisos por asuntos particulares del personal docente del <strong>IES Marcos Zaragoza (Villajoyosa)</strong>.</p>
  <p style="margin-bottom: 0;">El sistema adapta su lógica de negocio a las directrices de la <strong>Instrucción 1/2026 de la Dirección General de Personal Docente</strong>, verificando de forma asistida los plazos de antelación, los cupos por curso escolar, los días bloqueados en el calendario del centro y la capacidad máxima diaria por turno.</p>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">Objetivo principal</h2>
  <p style="margin-bottom: 0;">Facilitar al profesorado la consulta inmediata de su saldo de días disponibles y la tramitación de sus solicitudes desde el móvil, al tiempo que se dota al equipo directivo de una herramienta de gestión que automatiza las comprobaciones reglamentarias y centraliza las resoluciones motivadas bajo supervisión humana.</p>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">A quién va dirigida</h2>
  <p>La plataforma está diseñada para cubrir las necesidades de tres perfiles operativos dentro del centro educativo:</p>
  <ul style="margin-bottom: 0;">
    <li><strong>Profesorado del centro (App Móvil):</strong> Docentes que necesitan consultar su saldo actualizado de días, presentar nuevas solicitudes de permiso y hacer seguimiento del estado e histórico de sus peticiones.</li>
    <li><strong>Equipo directivo y perfil gestor (App Escritorio):</strong> Dirección y jefatura de estudios encargadas de revisar las solicitudes recibidas, comprobar la disponibilidad diaria por turno y resolver (autorizar o denegar motivadamente) cada petición.</li>
    <li><strong>Administración del sistema (App Escritorio):</strong> Personal responsable de parametrizar el curso escolar, configurar el calendario lectivo y los días bloqueados, gestionar los turnos y mantener el alta o baja de usuarios.</li>
  </ul>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">Qué problema pretende resolver</h2>
  <p>Actualmente, la gestión de los permisos por asuntos particulares en el centro se apoya en formularios en papel o documentos escaneados entregados manualmente en dirección. Este circuito tradicional presenta diversas carencias que <strong>MoscoDays</strong> resuelve:</p>
  <ul style="margin-bottom: 0;">
    <li><strong>Comprobaciones manuales lentas y propensas a error:</strong> Cálculo manual de días proporcionales según fecha de nombramiento, verificación de días consecutivos, revisión de fechas bloqueadas por evaluaciones o claustros y control del cupo diario por turno.</li>
    <li><strong>Falta de visibilidad para el docente:</strong> El profesorado no dispone de una consulta rápida y en tiempo real sobre cuántos días le quedan disponibles ni sobre el estado en que se encuentra su solicitud.</li>
    <li><strong>Dispersión documental y falta de trazabilidad:</strong> Dificultad para centralizar el histórico de peticiones, justificantes y motivos de denegación por curso escolar.</li>
  </ul>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">Motivación para desarrollar esta aplicación</h2>
  <p style="margin-bottom: 0;">La motivación principal surge de detectar una necesidad real de modernización administrativa dentro de nuestro propio centro educativo, el <strong>IES Marcos Zaragoza</strong>. Como equipo de <strong>2.º de Desarrollo de Aplicaciones Multiplataforma (2.º DAM)</strong>, este reto nos permite aplicar de forma integrada los conocimientos adquiridos en desarrollo móvil, aplicaciones de escritorio, bases de datos y metodologías ágiles para construir un producto útil, realista y alineado con la normativa vigente.</p>
</div>