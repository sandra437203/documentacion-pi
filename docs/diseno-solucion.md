<div style="padding: 24px 28px; background: linear-gradient(135deg, #2e1a47 0%, #1a1625 70%, #121018 100%); border: 1px solid rgba(179, 136, 255, 0.35); border-radius: 18px; box-shadow: 0 10px 28px rgba(0,0,0,0.4); margin-bottom: 24px;">
  <span style="display: inline-block; background: rgba(179, 136, 255, 0.18); color: #d1c4e9; border: 1px solid rgba(179, 136, 255, 0.4); padding: 4px 12px; border-radius: 999px; font-size: 0.72rem; font-weight: 700; letter-spacing: 0.6px; text-transform: uppercase; margin-bottom: 8px;">
    Apartado 04 · Memoria del Proyecto
  </span>
  <h1 style="margin: 0; font-size: 2.1rem; font-weight: 800; color: #ffffff;">
    4. Diseño de la <span style="color: #b388ff;">solución</span>
  </h1>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">4.1. Diseño general de la aplicación</h2>
  
  <h3 style="color: #d1c4e9; font-size: 1.05rem; margin-top: 14px;">Descripción de las diferentes partes</h3>
  <p><strong>MoscoDays</strong> se divide en dos aplicaciones conectadas a la misma base de datos para adaptarse al uso de cada perfil:</p>
  <ul>
    <li><strong>Aplicación Móvil (Flutter / Dart):</strong> Pensada para el profesorado, permitiendo consultar el calendario, pedir días libres y revisar el estado de sus solicitudes desde el teléfono.</li>
    <li><strong>Aplicación de Escritorio (C# / WPF):</strong> Pensada para el equipo directivo y administración en los ordenadores del instituto, facilitando la gestión de fechas bloqueadas y la resolución de peticiones.</li>
  </ul>

  <h3 style="color: #d1c4e9; font-size: 1.05rem; margin-top: 14px;">Organización de las funcionalidades</h3>
  <ul style="margin-bottom: 0;">
    <li><strong>Acceso y Usuarios:</strong> Inicio de sesión con DNI y contraseña, llevando a cada usuario a su entorno correspondiente (Profesor o Admin/Directiva).</li>
    <li><strong>Calendario y Bloqueos:</strong> Visualización de disponibilidad por colores y configuración de días festivos o bloqueados.</li>
    <li><strong>Solicitudes y Formulario:</strong> Petición de días con formulario autorrellenado en PDF y seguimiento de estados (pendiente, aprobada o denegada).</li>
    <li><strong>Grupos, Sesiones y Turnos:</strong> Organización de los horarios del profesorado y control del cupo máximo de ausencias por turno.</li>
  </ul>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">4.2. Diseño de la interfaz</h2>

  <h3 style="color: #d1c4e9; font-size: 1.05rem; margin-top: 14px;">Bocetos o wireframes en papel</h3>
  <p>En una primera fase realizamos bocetos en papel para definir la estructura y las flechas de navegación entre vistas tanto para el <strong>Profesor (Móvil)</strong> como para <strong>Administrador / Directiva (Escritorio)</strong>:</p>

  <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 18px; margin: 18px 0;">
    <div style="text-align: center; background: rgba(0,0,0,0.2); padding: 12px; border-radius: 14px; border: 1px solid rgba(179, 136, 255, 0.25);">
      <img src="../img/Profesor_DiseñoPapel.jpeg" alt="Bocetos App Móvil Profesor" style="width: 100%; border-radius: 10px;">
      <p style="font-size: 0.85rem; opacity: 0.85; margin: 8px 0 0 0;"><strong>Boceto App Móvil (Profesor):</strong> Login, Inicio, Calendario por colores, Formulario PDF y Solicitudes.</p>
    </div>
    <div style="text-align: center; background: rgba(0,0,0,0.2); padding: 12px; border-radius: 14px; border: 1px solid rgba(179, 136, 255, 0.25);">
      <img src="../img/Admintrador_DiseñoPapel.jpeg" alt="Bocetos App Escritorio Admin" style="width: 100%; border-radius: 10px;">
      <p style="font-size: 0.85rem; opacity: 0.85; margin: 8px 0 0 0;"><strong>Boceto App Escritorio (Admin):</strong> Login, Inicio, Cargar Días (F/B) y Gestión de Solicitudes.</p>
    </div>
  </div>

  <h3 style="color: #d1c4e9; font-size: 1.05rem; margin-top: 18px;">Diseño de las pantallas (Prototipo digital)</h3>

  <div style="text-align: center; background: rgba(0,0,0,0.2); padding: 14px; border-radius: 14px; border: 1px solid rgba(179, 136, 255, 0.25); margin: 16px 0;">
    <img src="../img/AppMovil_Diseño.png" alt="Prototipo visual de pantallas móviles" style="width: 100%; border-radius: 10px;">
    <p style="font-size: 0.85rem; opacity: 0.85; margin: 8px 0 0 0;"><strong>Prototipo App Móvil:</strong> Splash Screen, Acceso Profesor (DNI y contraseña), Menú Principal, Calendario Escolar y Detalles de Usuario.</p>
  </div>

  <h3 style="color: #d1c4e9; font-size: 1.05rem; margin-top: 16px;">Navegación entre pantallas</h3>
  <ul style="margin-bottom: 0;">
    <li><strong>Flujo Profesor (Móvil):</strong> Splash Screen &rarr; Acceso Profesor (Login) &rarr; Pantalla Inicial &rarr; Seleccionar días (Calendario Escolar) / Solicitudes / Datos del centro / Detalles de Usuario.</li>
    <li><strong>Flujo Admin / Directiva (Escritorio):</strong> Login &rarr; Página Inicial &rarr; Cargar Días (F/B) para configurar el calendario o Gestionar Solicitudes para filtrar y aprobar/denegar peticiones con motivo.</li>
  </ul>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">4.3. Diagramas</h2>

  <h3 style="color: #d1c4e9; font-size: 1.05rem; margin-top: 14px;">Diagrama de casos de uso</h3>
  <p>Resume qué acciones realiza cada perfil dentro de <strong>MoscoDays</strong>:</p>
  <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 14px; margin: 12px 0 18px 0;">
    <div style="background: rgba(0,0,0,0.25); border: 1px solid rgba(179, 136, 255, 0.3); border-radius: 12px; padding: 14px;">
      <div style="font-weight: 700; color: #b388ff; margin-bottom: 8px;">Actor: Profesor</div>
      <ul style="margin: 0; padding-left: 18px; font-size: 0.88rem;">
        <li>Iniciar sesión (DNI)</li>
        <li>Consultar saldo y calendario</li>
        <li>Solicitar día libre</li>
        <li>Ver estado de solicitudes</li>
        <li>Consultar datos personales</li>
      </ul>
    </div>
    <div style="background: rgba(0,0,0,0.25); border: 1px solid rgba(179, 136, 255, 0.3); border-radius: 12px; padding: 14px;">
      <div style="font-weight: 700; color: #b388ff; margin-bottom: 8px;">Actor: Equipo Directivo</div>
      <ul style="margin: 0; padding-left: 18px; font-size: 0.88rem;">
        <li>Iniciar sesión</li>
        <li>Filtrar peticiones por día</li>
        <li>Revisar avisos de normativa</li>
        <li>Aprobar solicitud</li>
        <li>Denegar solicitud con motivo</li>
      </ul>
    </div>
    <div style="background: rgba(0,0,0,0.25); border: 1px solid rgba(179, 136, 255, 0.3); border-radius: 12px; padding: 14px;">
      <div style="font-weight: 700; color: #b388ff; margin-bottom: 8px;">Actor: Administrador</div>
      <ul style="margin: 0; padding-left: 18px; font-size: 0.88rem;">
        <li>Configurar curso escolar</li>
        <li>Cargar festivos y bloqueos</li>
        <li>Fijar cupo máximo por turno</li>
        <li>Gestionar usuarios y roles</li>
        <li>Gestionar grupos y horarios</li>
      </ul>
    </div>
  </div>

  <h3 style="color: #d1c4e9; font-size: 1.05rem; margin-top: 14px;">Diagrama de secuencia</h3>
  <p style="margin-bottom: 0;"><strong>App Móvil &rarr; Base de Datos &rarr; App Escritorio:</strong> El docente envía la solicitud desde su móvil &rarr; se guarda en estado <em>Pendiente</em> &rarr; dirección la visualiza en escritorio &rarr; actualiza el estado a <em>Aprobada</em> o <em>Denegada (con motivo)</em> &rarr; el profesor ve la respuesta actualizada en su móvil.</p>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">4.4. Flujos de trabajo</h2>

  <h3 style="color: #d1c4e9; font-size: 1.05rem; margin-top: 14px;">Descripción de los principales procesos</h3>
  <p>Los tres procesos clave de <strong>MoscoDays</strong> son la <strong>configuración del calendario escolar</strong>, la <strong>solicitud de un permiso por el profesorado</strong> y la <strong>revisión y resolución por parte de dirección</strong>.</p>

  <h3 style="color: #d1c4e9; font-size: 1.05rem; margin-top: 14px;">Pasos que sigue cada usuario para realizar las operaciones principales</h3>
  <ul style="margin-bottom: 0;">
    <li><strong>1. Administrador (Configurar días):</strong> Entra con su DNI, accede a <em>Cargar Días (F/B)</em> y marca en el calendario las fechas festivas o bloqueadas.</li>
    <li><strong>2. Profesor (Pedir un día):</strong> Inicia sesión en el móvil, elige un día libre (verde) en el calendario y confirma el formulario autorrellenado.</li>
    <li><strong>3. Equipo Directivo (Resolver solicitudes):</strong> Entra en <em>Gestionar Solicitudes</em>, filtra las peticiones pendientes y las aprueba (<code>✓</code>) o deniega (<code>✗</code>) indicando el motivo.</li>
  </ul>
</div>