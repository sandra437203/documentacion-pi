<div style="padding: 24px 28px; background: linear-gradient(135deg, #2e1a47 0%, #1a1625 70%, #121018 100%); border: 1px solid rgba(179, 136, 255, 0.35); border-radius: 18px; box-shadow: 0 10px 28px rgba(0,0,0,0.4); margin-bottom: 24px;">
  <span style="display: inline-block; background: rgba(179, 136, 255, 0.18); color: #d1c4e9; border: 1px solid rgba(179, 136, 255, 0.4); padding: 4px 12px; border-radius: 999px; font-size: 0.72rem; font-weight: 700; letter-spacing: 0.6px; text-transform: uppercase; margin-bottom: 8px;">
    Apartado 11 · Memoria del Proyecto
  </span>
  <h1 style="margin: 0; font-size: 2.1rem; font-weight: 800; color: #ffffff;">
    11. Despliegue y puesta en <span style="color: #b388ff;">marcha</span>
  </h1>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">11.1. Requisitos previos</h2>
  <p>Para trabajar con el proyecto y probar lo que llevamos hecho hasta ahora necesitamos este equipo y herramientas en local:</p>
  <ul style="margin-bottom: 0;">
    <li><strong>Hardware necesario:</strong> Un ordenador con Windows para dirección y administración (aplicación de escritorio) y un teléfono móvil Android para el profesorado (aplicación móvil).</li>
    <li><strong>Software necesario:</strong> .NET y WPF para escritorio, Flutter para móvil, Java con Spring Boot para el backend, MySQL con phpMyAdmin para la base de datos y Python con MkDocs para la documentación.</li>
    <li><strong>Versiones requeridas:</strong> <code>.NET 10.0</code> (<code>net10.0-windows</code>) en escritorio, junto con las versiones fijadas en <code>pubspec.yaml</code> y en el entorno del backend.</li>
  </ul>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">11.2. Instalación</h2>
  <p>Pasos básicos para montar el entorno de desarrollo y pruebas en local:</p>
  <ul style="margin-bottom: 0;">
    <li><strong>Descargar los proyectos:</strong> Clonar o descargar desde GitHub los repositorios correspondientes (<code>ProyectoDamSOLE</code>, <code>ProyectoDamMovil</code> y <code>documentacion-pi</code>).</li>
    <li><strong>Configuración inicial e instalación de dependencias:</strong> Abrir la solución de escritorio en Visual Studio y restaurar dependencias; en el proyecto móvil de Flutter ejecutar <code>flutter pub get</code>; y preparar el backend en Spring Boot.</li>
    <li><strong>Base de datos:</strong> Crear la base de datos en MySQL con sus 8 tablas y comprobar la conexión desde el backend y phpMyAdmin.</li>
  </ul>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">11.3. Ejecución</h2>
  <p>Cómo arrancamos y probamos la solución en esta etapa del proyecto:</p>
  <ul style="margin-bottom: 0;">
    <li><strong>Iniciar las partes:</strong> Arrancar el backend de Spring Boot con la base de datos activa, lanzar la aplicación de escritorio WPF en Windows y ejecutar la aplicación móvil en emulador o dispositivo Android.</li>
    <li><strong>Acceso de usuarios:</strong> Cada usuario entra con su código y contraseña para acceder a las vistas disponibles según su perfil.</li>
    <li><strong>Configuración necesaria:</strong> Tener configurada la dirección del backend en los clientes y el entorno local listo para pruebas.</li>
  </ul>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">11.4. Despliegue</h2>
  <p style="margin-bottom: 0;">La instalación definitiva en el servidor local del centro, la configuración de producción y el acceso final se completarán en los próximos sprints (previstos en el Sprint 7).</p>
</div>