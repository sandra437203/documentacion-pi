<div style="padding: 24px 28px; background: linear-gradient(135deg, #2e1a47 0%, #1a1625 70%, #121018 100%); border: 1px solid rgba(179, 136, 255, 0.35); border-radius: 18px; box-shadow: 0 10px 28px rgba(0,0,0,0.4); margin-bottom: 24px;">
  <span style="display: inline-block; background: rgba(179, 136, 255, 0.18); color: #d1c4e9; border: 1px solid rgba(179, 136, 255, 0.4); padding: 4px 12px; border-radius: 999px; font-size: 0.72rem; font-weight: 700; letter-spacing: 0.6px; text-transform: uppercase; margin-bottom: 8px;">
    Apartado 10 · Memoria del Proyecto
  </span>
  <h1 style="margin: 0; font-size: 2.1rem; font-weight: 800; color: #ffffff;">
    10. Seguridad y <span style="color: #b388ff;">protección de datos</span>
  </h1>
</div>

<div style="background: rgba(179, 136, 255, 0.06); border: 1px solid rgba(179, 136, 255, 0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 20px;">
  <h2 style="margin-top: 0; color: #d1c4e9; font-size: 1.25rem;">Seguridad del sistema y datos</h2>
  <ul style="margin-bottom: 0;">
    <li><strong>Autenticación y cuentas:</strong> Acceso con usuario/código y contraseña validados por el backend, gestionando cuentas en la tabla <code>profesor</code> sin contraseñas en texto plano.</li>
    <li><strong>Permisos y accesos:</strong> Roles diferenciados (<strong>Profesor</strong>, <strong>Equipo Directivo</strong> y <strong>Administrador</strong>) y base de datos <strong>MySQL</strong> aislada detrás de la API REST de Spring Boot.</li>
    <li><strong>Validación y datos sensibles:</strong> Comprobación de campos y reglas de la <strong>Instrucción 1/2026</strong> (bloqueos, cupos y saldo), guardando solo los datos necesarios del personal.</li>
    <li><strong>Copias y normativa (RGPD / LOPDGDD):</strong> Respaldos de base de datos, control de versiones en Git/GitHub y tratamiento de datos limitado a la gestión de permisos en el <strong>IES Marcos Zaragoza</strong>.</li>
  </ul>
</div>