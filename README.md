# U3 - Reservas por WhatsApp (V1 y V2)

Proyecto de la Unidad 3, Tema 3.4 (Intel AI for Future Workforce, Agentic AI, INFOTEC).
Caso anonimizado: Reserva Aurora. Todos los datos son sintéticos.

## Archivos
- `U3_Reservas_WhatsApp_V1.json`: flujo original (orquestador con subagentes, sin aprobación humana).
- `U3_Reservas_WhatsApp_V2.json`: flujo mejorado (validación, aprobación humana por correo, modelo de respaldo, memoria, flujo de errores).
- `U3_Manejo_de_errores.json`: flujo de errores (Error Trigger, registro en hoja y aviso al responsable).

## Seguridad
Exportados desde n8n sin credenciales. Se reemplazaron por marcadores los identificadores de credenciales, hojas, archivos, número de teléfono, instancia y correo del responsable. Se buscaron las cadenas key, token, secret, bearer y password: las coincidencias son nombres de parámetros o tipos de autenticación, no valores.

## Cómo importarlo
En n8n: Workflows, menú, Import from file. Después asigna tus propias credenciales y reemplaza los marcadores (`SHEET_ID`, `PHONE_NUMBER_ID`, `DRIVE_FILE_ID`, `CREDENTIAL_ID`, `ID_DEL_FLUJO_DE_ERRORES`, `responsable@example.com`, `TU-INSTANCIA`).

## Demostración
`Demo_U3_Reservas_WhatsApp.mp4`: recorrido de 40 segundos armado con capturas reales de las pruebas (no es una grabación en vivo): conversación, correo de aprobación, confirmación, registro en la hoja, rechazo y modelo de respaldo.

## Probar el flujo
Número de WhatsApp de prueba: **+52 1 55 2781 3634**, vigente hasta el 26 de diciembre de 2026.
Usa solo datos inventados (nombre, correo y teléfono ficticios). Cada reserva espera la aprobación del responsable, así que la confirmación puede tardar; si no responde en 12 horas se registra como no aprobada.
