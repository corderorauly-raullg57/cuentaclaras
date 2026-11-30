# Arquitectura y Guía de Despliegue — CuentaClara 3.0

## Estructura del Paquete
- `Cuentaclara.html`: Aplicación principal autocontenida (HTML + CSS + JS) para subir directamente a MEGA manteniendo este nombre exacto.
- `landing-cuentaclara.html`: Página de ventas limpia y editable con el enlace oficial de MEGA (`https://mega.nz/file/Ps4lxZ5Q#sMRzYDNVSRIWO6sP4S9Rs6dPDU5ro5BtOMgPUhvrSyY`), precios de lanzamiento y finales, contacto por WhatsApp (`+53 5 5081288`) y correo (`corderorauly@gmail.com`).
- `img/imagen1.jpg`, `img/imagen2.jpg`, `img/imagen3.jpg`: Recursos visuales enlazados por `landing-cuentaclara.html`.
- `generador-licencias-cuentaclara.html`: Herramienta privada de HiSpaNet con clave fija `1757` para emitir códigos `CC1.` y desbloqueos de PIN `CCU1.`. **No compartir ni subir a sitios públicos.**
- `Manual-de-usuario-CuentaClara.md`: Manual completo para entregar al cliente.

## Flujo de Licenciamiento (ECDSA P-256 + SHA-256)
1. Al abrir `Cuentaclara.html` por primera vez en la PC del comprador (Chrome o Edge), `licInit()` registra `t0 = hoy()` en `localStorage` (`cc_sys`) e `IndexedDB` (`cuentaclara_sys`) e inicia la cuenta de **15 días** limpios.
2. El cliente obtiene su identificador único de equipo (`CC-XXXX-XXXX-XXXX`) en **Ajustes › Licencia** o en la barra superior.
3. En `generador-licencias-cuentaclara.html` (abierto en Chrome o Edge con la clave `1757`), introduces el ID del equipo, el nombre del negocio y el plan (`mensual`, `trimestral`, `anual`, `permanente` o `prueba`), y se firma con la clave privada ECDSA P-256.
4. La app verifica la firma con `PUBJWK` sin necesitar internet.
