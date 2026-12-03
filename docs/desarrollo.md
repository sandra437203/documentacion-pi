<div style="padding: 24px 28px; background: linear-gradient(135deg, #2e1a47 0%, #1a1625 70%, #121018 100%); border: 1px solid rgba(179, 136, 255, 0.35); border-radius: 18px; box-shadow: 0 10px 28px rgba(0,0,0,0.4); margin-bottom: 24px;">
  <span style="display: inline-block; background: rgba(179, 136, 255, 0.18); color: #d1c4e9; border: 1px solid rgba(179, 136, 255, 0.4); padding: 4px 12px; border-radius: 999px; font-size: 0.72rem; font-weight: 700; letter-spacing: 0.6px; text-transform: uppercase; margin-bottom: 8px;">
    Apartado 08 · Memoria del Proyecto
  </span>
  <h1 style="margin: 0; font-size: 2.1rem; font-weight: 800; color: #ffffff;">
    8. Desarrollo e <span style="color: #b388ff;">implementación</span>
  </h1>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">8.1. Preparación del entorno de desarrollo</h2>
  <ul style="margin-bottom: 0;">
    <li><strong>Instalación y configuración de herramientas:</strong> Preparación de los entornos de trabajo para <strong>Flutter/Dart</strong> (móvil), <strong>C# / WPF</strong> (escritorio), <strong>Spring Boot</strong> (backend) y <strong>Git / GitHub</strong> con tableros en GitHub Projects.</li>
    <li><strong>Configuración de los proyectos:</strong> Creación de repositorios separados para escritorio (<code>ProyectoDamSOLE</code>), móvil (<code>ProyectoDamMovil</code>) y documentación (<code>documentacion-pi</code>), configurando la conexión HTTP/REST hacia el servidor.</li>
    <li><strong>Preparación de la base de datos:</strong> Creación de la base de datos relacional en <strong>MySQL (InnoDB)</strong> con las <strong>8 tablas</strong> (<code>profesor</code>, <code>moscosos_solicitudes</code>, <code>bloqueo_calendario</code>, <code>grupo_alumnado</code>, <code>sesion_horario</code>, <code>sesion_profesor</code>, <code>sesion_grupo</code> y <code>configuracion</code>) administradas desde phpMyAdmin.</li>
    <li><strong>Dependencias necesarias:</strong> Configuración de dependencias web/REST y acceso a datos en Spring Boot, paquetes de peticiones HTTP y navegación en Flutter, y componentes visuales de calendario/tablas en WPF.</li>
  </ul>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">8.2. Estructura del proyecto</h2>
  <p>El código se divide en módulos independientes por responsabilidad y plataforma:</p>

  <div style="background: rgba(0, 0, 0, 0.28); border: 1px solid rgba(179, 136, 255, 0.3); border-radius: 12px; padding: 14px 18px; margin: 10px 0 14px 0; font-size: 0.85rem; overflow-x: auto;">
<pre style="margin: 0; color: #e8def8;"><code>mosco-days/
├── backend-springboot/       # API REST, entidades, controladores y reglas de negocio
├── escritorio-wpf/           # Aplicación de escritorio (login, calendario, bloqueos, gestión)
├── movil-flutter/            # Aplicación móvil para profesorado (pantallas y servicios API)
└── documentacion-mkdocs/     # Memoria técnica en Markdown/HTML e imágenes en docs/img/</code></pre>
  </div>

  <ul style="margin-bottom: 14px;">
    <li><strong>Backend (Spring Boot):</strong> Organizado en entidades (tablas de MySQL), repositorios/servicios de acceso a datos y controladores REST que validan credenciales, bloqueos, cupos y peticiones.</li>
    <li><strong>Escritorio (C# / WPF):</strong> Separado en vistas (XAML) y lógica de interacción/consumo de API para la gestión administrativa y del equipo directivo.</li>
    <li><strong>Móvil (Flutter / Dart):</strong> Dividido en pantallas (<em>Splash</em>, login, menú, calendario, perfil) y capas de servicio/modelos para comunicarse con el backend.</li>
  </ul>

  <div style="text-align: center; background: rgba(0, 0, 0, 0.25); padding: 14px; border-radius: 14px; border: 1px solid rgba(179, 136, 255, 0.35); margin: 12px 0;">
    <img src="../img/soledam-estructura-1.jpeg" alt="Estructura de SoleDAMProyecto parte 1" style="max-width: 100%; width: 650px; border-radius: 8px;">
    <p style="font-size: 0.85rem; opacity: 0.85; margin: 8px 0 0 0;"><em>Explorador de soluciones de <code>SoleDAMProyecto</code>: carpetas Controles, Recursos, Servicios y primeras Ventanas.</em></p>
  </div>

  <div style="text-align: center; background: rgba(0, 0, 0, 0.25); padding: 14px; border-radius: 14px; border: 1px solid rgba(179, 136, 255, 0.35); margin: 12px 0;">
    <img src="../img/soledam-estructura-2.jpeg" alt="Estructura de SoleDAMProyecto parte 2" style="max-width: 100%; width: 650px; border-radius: 8px;">
    <p style="font-size: 0.85rem; opacity: 0.85; margin: 8px 0 0 0;"><em>Explorador de soluciones de <code>SoleDAMProyecto</code>: resto de ventanas, <code>App.xaml</code> y modelos (<code>DatosCalendario.cs</code>, <code>Tema.cs</code>).</em></p>
  </div>

  <div style="text-align: center; background: rgba(0, 0, 0, 0.25); padding: 14px; border-radius: 14px; border: 1px solid rgba(179, 136, 255, 0.35); margin: 12px 0 0 0;">
    <img src="../img/estructura_flutter.png" alt="Estructura de carpetas de ProyectoDamMovil en Flutter" style="max-width: 100%; width: 650px; border-radius: 8px;">
    <p style="font-size: 0.85rem; opacity: 0.85; margin: 8px 0 0 0;"><em>Estructura del proyecto móvil en Flutter (<code>projectdammobile</code>): carpetas <code>lib/pages</code>, <code>lib/services</code>, <code>lib/widgets</code> y <code>pubspec.yaml</code>.</em></p>
  </div>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">8.3. Implementación de las funcionalidades (Sprints 1 – 3)</h2>
  <p>Funcionalidades construidas en este primer incremento <em>(las cargas XML, el flujo completo de solicitud/PDF en móvil y los informes de dirección quedan previstos para los Sprints 4–7)</em>:</p>

  <h3 style="color: #d1c4e9; font-size: 1.05rem; margin-top: 14px;">Control de acceso y perfiles (Login)</h3>
  <ul>
    <li><strong>Qué hace y cómo se implementó:</strong> Verifica el código/identificador y la contraseña del usuario contra el backend y abre la vista correspondiente según su rol (<em>Profesor</em>, <em>Equipo Directivo</em> o <em>Administrador</em>).</li>
    <li><strong>Archivos implicados y código clave:</strong> Controlador de autenticación en Spring Boot, pantalla de login en WPF/Flutter y servicio de sesión que guarda el usuario autenticado y su rol para restringir opciones.</li>
  </ul>

  <div style="text-align: center; background: rgba(0, 0, 0, 0.25); padding: 14px; border-radius: 14px; border: 1px solid rgba(179, 136, 255, 0.35); margin: 12px 0;">
    <img src="../img/PaginaInicial_Escritorio.png" alt="Portal de dirección y administración en escritorio" style="max-width: 100%; width: 680px; border-radius: 8px;">
    <p style="font-size: 0.85rem; opacity: 0.85; margin: 8px 0 0 0;"><em>Panel principal de <strong>Portal Dirección (Admin)</strong> en la aplicación de escritorio WPF.</em></p>
  </div>

  <h3 style="color: #d1c4e9; font-size: 1.05rem; margin-top: 14px;">Calendario, bloqueos y reglas (Instrucción 1/2026)</h3>
  <ul>
    <li><strong>Qué hace y cómo se implementó:</strong> Permite marcar días o rangos bloqueados, configurar cupos por turno y comprobar condiciones como saldo disponible, antelación mínima y bloqueos del calendario antes de tramitar una solicitud.</li>
    <li><strong>Archivos implicados y código clave:</strong> Entidades y endpoints de <code>bloqueo_calendario</code>, <code>configuracion</code> y <code>moscosos_solicitudes</code>, junto con la vista de calendario y gestión de solicitudes en escritorio y el calendario visual en móvil.</li>
  </ul>

  <div style="text-align: center; background: rgba(0, 0, 0, 0.25); padding: 14px; border-radius: 14px; border: 1px solid rgba(179, 136, 255, 0.35); margin: 12px 0;">
    <img src="../img/Pagina_Cargar_dias.png" alt="Vista de carga de días festivos y bloqueados" style="max-width: 100%; width: 680px; border-radius: 8px;">
    <p style="font-size: 0.85rem; opacity: 0.85; margin: 8px 0 0 0;"><em>Vista <strong>Cargar días F/B</strong> para distinguir días libres, festivos, bloqueados y fines de semana en el calendario.</em></p>
  </div>

  <h3 style="color: #d1c4e9; font-size: 1.05rem; margin-top: 14px;">Gestión de grupos, sesiones horarias y vistas base</h3>
  <ul>
    <li><strong>Qué hace y cómo se implementó:</strong> Administra grupos de alumnado y sesiones horarias semanales para conocer el turno (mañana/tarde), y deja preparadas las pantallas base de la app móvil (<em>Splash Screen</em>, menú principal, calendario y ficha del profesor).</li>
    <li><strong>Archivos implicados y código clave:</strong> Tablas y servicios de <code>grupo_alumnado</code>, <code>sesion_horario</code>, <code>sesion_profesor</code> y <code>sesion_grupo</code>, junto con las vistas iniciales en Flutter y WPF.</li>
  </ul>

  <div style="text-align: center; background: rgba(0, 0, 0, 0.25); padding: 14px; border-radius: 14px; border: 1px solid rgba(179, 136, 255, 0.35); margin: 12px 0 0 0;">
    <img src="../img/Pagina_Solicitudes.png" alt="Vista de consulta de profesorado y solicitudes" style="max-width: 100%; width: 680px; border-radius: 8px;">
    <p style="font-size: 0.85rem; opacity: 0.85; margin: 8px 0 0 0;"><em>Vista de consulta de profesorado y datos asociados en la aplicación de escritorio.</em></p>
  </div>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">8.4. Código fuente</h2>
  <ul style="margin-bottom: 12px;">
    <li><strong>Funciones, clases y métodos principales:</strong> Controladores y servicios REST en Spring Boot para autenticación, calendario, bloqueos, cupos y sesiones; ventanas y lógica en C# / WPF; y pantallas/servicios de navegación y consulta en Flutter / Dart.</li>
    <li><strong>Conexión con la base de datos:</strong> Gestionada de forma centralizada desde Spring Boot hacia <strong>MySQL (InnoDB)</strong> mediante configuración de conexión y repositorios/entidades, sin conexión directa desde los clientes móviles o de escritorio.</li>
    <li><strong>Gestión de errores y excepciones:</strong> Validación de entradas obligatorias, comprobación de bloqueos/reglas y devolución de respuestas HTTP controladas con mensajes claros en la interfaz ante datos inválidos o errores de conexión.</li>
  </ul>

  <div style="background: rgba(0, 0, 0, 0.28); border: 1px solid rgba(179, 136, 255, 0.3); border-radius: 12px; padding: 14px 18px; font-size: 0.85rem; overflow-x: auto;">
<pre style="margin: 0; color: #e8def8;"><code>// Ejemplo representativo de validación de credenciales en el backend (Spring Boot)
@PostMapping("/auth/login")
public ResponseEntity&lt;?&gt; login(@RequestBody LoginRequest request) {
    if (request.getCodigo() == null || request.getCodigo().isBlank()
            || request.getPassword() == null || request.getPassword().isBlank()) {
        return ResponseEntity.badRequest().body("Debe indicar código y contraseña");
    }
    return authService.autenticar(request.getCodigo(), request.getPassword())
            .&lt;ResponseEntity&lt;?&gt;&gt;map(ResponseEntity::ok)
            .orElseGet(() -&gt; ResponseEntity.status(HttpStatus.UNAUTHORIZED)
                    .body("Credenciales incorrectas"));
}</code></pre>
  </div>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">8.5. Librerías y dependencias</h2>
  <p>Dependencias y marcos de trabajo configurados en cada módulo del proyecto (declarados en el <code>.csproj</code> de escritorio, <code>pom.xml</code>/<code>build.gradle</code> en el backend y <code>pubspec.yaml</code> en móvil):</p>

  <ul style="margin-bottom: 0;">
    <li><strong>Escritorio WPF — <code>SoleDamProyecto</code> (<code>.csproj</code>):</strong>
      <ul>
        <li><strong>Marcos de trabajo:</strong> <code>Microsoft.NETCore.App</code> y <code>Microsoft.WindowsDesktop.App.WPF</code> para ejecutar la aplicación en Windows y crear las ventanas y controles WPF (<code>LoginWindow.xaml</code>, <code>HomeWindow.xaml</code>, <code>Solicitudes.xaml</code>, gestión de días/bloqueos y <code>DatosCalendario.cs</code>).</li>
        <li><strong>Analizadores y generadores:</strong> <code>System.Text.Json.SourceGeneration</code> (manejo de JSON), <code>System.Text.RegularExpressions.Generator</code>, <code>Microsoft.CodeAnalysis.*Analyzers</code> y generadores <code>Microsoft.Interop.*</code>.</li>
      </ul>
    </li>
    <li><strong>Backend — Spring Boot (<code>pom.xml</code> o <code>build.gradle</code>):</strong> Dependencias web/REST, acceso a datos y conector de <strong>MySQL</strong> para exponer la API y persistir las 8 tablas en la base de datos.</li>
    <li><strong>Móvil — Flutter / Dart (<code>pubspec.yaml</code>):</strong> Paquetes para peticiones HTTP/REST y componentes de interfaz y navegación de la app móvil.</li>
  </ul>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">8.6. Repositorio del proyecto</h2>
  <ul style="margin-bottom: 0;">
    <li><strong>Enlaces a los repositorios en GitHub:</strong>
      <ul>
        <li><strong>Aplicación de escritorio (C# / WPF):</strong> <code>ProyectoDamSOLE</code> — <a href="https://github.com/markoperisic006-lang/ProyectoDamSOLE.git" target="_blank" rel="noopener noreferrer">https://github.com/markoperisic006-lang/ProyectoDamSOLE.git</a>.</li>
        <li><strong>Documentación técnica (MkDocs):</strong> <code>documentacion-pi</code> — <a href="https://github.com/sandra437203/documentacion-pi.git" target="_blank" rel="noopener noreferrer">https://github.com/sandra437203/documentacion-pi.git</a>.</li>
        <li><strong>Aplicación móvil (Flutter):</strong> <code>ProyectoDamMovil</code> — <a href="https://github.com/DiegoxPurge/ProyectoDamMovil" target="_blank" rel="noopener noreferrer">https://github.com/DiegoxPurge/ProyectoDamMovil</a> (carpeta <code>projectdammobile</code>).</li>
        <li><strong>Backend (Spring Boot):</strong> <a href="https://github.com/TU-USUARIO-O-ORG/TU-REPO-BACKEND" target="_blank" rel="noopener noreferrer">https://github.com/TU-USUARIO-O-ORG/TU-REPO-BACKEND</a> (si está en repositorio propio).</li>
      </ul>
    </li>
    <li><strong>Organización y ramas:</strong> Trabajo estructurado sobre la rama principal (<code>main</code>) y coordinación de tareas mediante el tablero Kanban de <strong>GitHub Projects</strong>.</li>
    <li><strong>Historial de commits:</strong> Commits incrementales registrados en los repositorios con los avances de los <strong>Sprints 1 a 3</strong> y el código actualizado y accesible para su revisión.</li>
  </ul>
</div>