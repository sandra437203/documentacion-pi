<div style="padding: 24px 28px; background: linear-gradient(135deg, #2e1a47 0%, #1a1625 70%, #121018 100%); border: 1px solid rgba(179, 136, 255, 0.35); border-radius: 18px; box-shadow: 0 10px 28px rgba(0,0,0,0.4); margin-bottom: 24px;">
  <span style="display: inline-block; background: rgba(179, 136, 255, 0.18); color: #d1c4e9; border: 1px solid rgba(179, 136, 255, 0.4); padding: 4px 12px; border-radius: 999px; font-size: 0.72rem; font-weight: 700; letter-spacing: 0.6px; text-transform: uppercase; margin-bottom: 8px;">
    Apartado 07 · Memoria del Proyecto
  </span>
  <h1 style="margin: 0; font-size: 2.1rem; font-weight: 800; color: #ffffff;">
    7. Arquitectura y <span style="color: #b388ff;">tecnologías</span>
  </h1>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">7.1. Arquitectura de la aplicación</h2>
  <ul>
    <li><strong>Tipo de arquitectura:</strong> Arquitectura <strong>Cliente – Servidor</strong> en tres capas (presentación, lógica de negocio y persistencia), evitando que las aplicaciones cliente accedan directamente a la base de datos.</li>
    <li><strong>Componentes principales:</strong> Aplicación móvil para profesorado (<strong>Flutter</strong>), aplicación de escritorio para equipo directivo y administración (<strong>C# / WPF</strong>), servidor backend/API (<strong>Spring Boot</strong>) y base de datos relacional (<strong>MySQL / MariaDB</strong>).</li>
    <li><strong>Comunicación entre componentes:</strong> Ambos clientes envían peticiones <strong>HTTP / API REST en formato JSON</strong> al servidor Spring Boot, que valida las reglas, consulta o actualiza MySQL y devuelve la respuesta.</li>
    <li><strong>Esquema de funcionamiento:</strong></li>
  </ul>

  <div style="text-align: center; background: rgba(0, 0, 0, 0.25); padding: 14px; border-radius: 14px; border: 1px solid rgba(179, 136, 255, 0.35); margin: 12px 0 0 0;">
    <img src="../img/Flujo_documentacion.png" alt="Flujo de comunicación de MoscoDays" style="max-width: 100%; width: 720px; border-radius: 8px;">
    <p style="font-size: 0.85rem; opacity: 0.85; margin: 8px 0 0 0;"><em>Flujo de comunicación entre los clientes (Flutter y WPF) y el backend (Spring Boot).</em></p>
  </div>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">7.2. Lenguajes de programación</h2>
  <table style="display: table; width: 100%; table-layout: fixed; border-collapse: collapse; margin: 10px 0 0 0; font-size: 0.9rem;">
    <thead>
      <tr style="background: rgba(179, 136, 255, 0.16); color: #ffffff;">
        <th style="width: 24%; padding: 10px 12px; text-align: left; border-bottom: 1px solid rgba(179, 136, 255, 0.35);">Lenguaje</th>
        <th style="width: 76%; padding: 10px 12px; text-align: left; border-bottom: 1px solid rgba(179, 136, 255, 0.35);">Función</th>
      </tr>
    </thead>
    <tbody>
      <tr style="border-bottom: 1px solid rgba(255, 255, 255, 0.08);">
        <td style="padding: 10px 12px; font-weight: 700; color: #d1c4e9;">Dart</td>
        <td style="padding: 10px 12px;">Construcción de las pantallas, navegación y conexión con la API en la aplicación móvil.</td>
      </tr>
      <tr style="border-bottom: 1px solid rgba(255, 255, 255, 0.08);">
        <td style="padding: 10px 12px; font-weight: 700; color: #d1c4e9;">C#</td>
        <td style="padding: 10px 12px;">Lógica de interfaz y consumo de servicios REST en la aplicación de escritorio para Windows.</td>
      </tr>
      <tr style="border-bottom: 1px solid rgba(255, 255, 255, 0.08);">
        <td style="padding: 10px 12px; font-weight: 700; color: #d1c4e9;">Java</td>
        <td style="padding: 10px 12px;">Implementación de los controladores, entidades, reglas de negocio y endpoints del servidor.</td>
      </tr>
      <tr>
        <td style="padding: 10px 12px; font-weight: 700; color: #d1c4e9;">SQL</td>
        <td style="padding: 10px 12px;">Definición de tablas, claves, restricciones y consultas sobre la base de datos relacional.</td>
      </tr>
    </tbody>
  </table>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">7.3. Frameworks y librerías</h2>
  <table style="display: table; width: 100%; table-layout: fixed; border-collapse: collapse; margin: 10px 0 0 0; font-size: 0.88rem;">
    <thead>
      <tr style="background: rgba(179, 136, 255, 0.16); color: #ffffff;">
        <th style="width: 24%; padding: 9px 10px; text-align: left; border-bottom: 1px solid rgba(179, 136, 255, 0.35);">Nombre y versión</th>
        <th style="width: 20%; padding: 9px 10px; text-align: left; border-bottom: 1px solid rgba(179, 136, 255, 0.35);">Parte del sistema</th>
        <th style="width: 56%; padding: 9px 10px; text-align: left; border-bottom: 1px solid rgba(179, 136, 255, 0.35);">Para qué sirve y por qué se eligió</th>
      </tr>
    </thead>
    <tbody>
      <tr style="border-bottom: 1px solid rgba(255, 255, 255, 0.08);">
        <td style="padding: 9px 10px; font-weight: 700; color: #d1c4e9;">Flutter (SDK vigente)</td>
        <td style="padding: 9px 10px;">App móvil</td>
        <td style="padding: 9px 10px;">Crea interfaces móviles ágiles desde un solo código; elegido por su rapidez de desarrollo y diseño visual.</td>
      </tr>
      <tr style="border-bottom: 1px solid rgba(255, 255, 255, 0.08);">
        <td style="padding: 9px 10px; font-weight: 700; color: #d1c4e9;">WPF / .NET</td>
        <td style="padding: 9px 10px;">App escritorio</td>
        <td style="padding: 9px 10px;">Desarrolla aplicaciones de escritorio en Windows con calendarios y tablas cómodas para dirección.</td>
      </tr>
      <tr style="border-bottom: 1px solid rgba(255, 255, 255, 0.08);">
        <td style="padding: 9px 10px; font-weight: 700; color: #d1c4e9;">Spring Boot</td>
        <td style="padding: 9px 10px;">Backend / API</td>
        <td style="padding: 9px 10px;">Expone la API REST y centraliza la lógica de negocio y acceso a datos de forma ordenada.</td>
      </tr>
      <tr>
        <td style="padding: 9px 10px; font-weight: 700; color: #d1c4e9;">MkDocs Material</td>
        <td style="padding: 9px 10px;">Documentación</td>
        <td style="padding: 9px 10px;">Genera la web de documentación a partir de Markdown y HTML con navegación clara.</td>
      </tr>
    </tbody>
  </table>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">7.4. Herramientas de desarrollo</h2>
  <ul style="margin-bottom: 0;">
    <li><strong>IDEs o editores:</strong> Entornos de programación utilizados en 2.º DAM (Visual Studio / VS Code para C# y Flutter, e IDE Java para Spring Boot).</li>
    <li><strong>Control de versiones:</strong> <strong>Git y GitHub</strong>, apoyados en <strong>GitHub Projects</strong> para gestionar las tareas del equipo.</li>
    <li><strong>Herramientas de diseño:</strong> <strong>Figma</strong> para bocetos y prototipos visuales de pantallas.</li>
    <li><strong>Otras herramientas:</strong> <strong>MySQL / phpMyAdmin</strong> para administrar la base de datos y <strong>MkDocs</strong> para la memoria.</li>
  </ul>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">7.5. Justificación tecnológica</h2>
  <ul style="margin-bottom: 0;">
    <li><strong>Móvil + Escritorio en vez de una única app:</strong> El profesorado necesita movilidad para consultar su saldo y peticiones, mientras que dirección necesita una pantalla de escritorio cómoda para calendarios, cupos y resoluciones.</li>
    <li><strong>API centralizada en Spring Boot + MySQL frente a conexión directa:</strong> Evita duplicar las reglas de la Instrucción 1/2026 en cada cliente y protege el acceso a los datos del centro.</li>
    <li><strong>Alineación con 2.º DAM:</strong> Se ha optado por tecnologías conocidas por el equipo para asegurar estabilidad y buen ritmo de entrega por sprints.</li>
  </ul>
</div>