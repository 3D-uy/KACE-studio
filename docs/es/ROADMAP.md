# KACE Studio — Roadmap

🌐 [English](../../ROADMAP.md) · [Español](../../docs/es/ROADMAP.md) · [Português](../../docs/pt/ROADMAP.md)

Prioridades de este código, sin fechas prometidas ni afirmaciones de calificación completada. Las guías de release siguen siendo la autoridad para los gates; este roadmap no modifica versiones, hashes, targets de firmware ni pins.

## 📍 Disponible en código

Existen imagen guiada, provisión del primer arranque, Discovery, SSH/SFTP, progreso de bootstrap y recuperación del checkpoint KACE. Python conserva la autoridad; el frontend debe respetar validaciones, identidades de operación y resultados terminales.

Las correcciones en código agregan búsqueda remota explícita de operaciones tras reabrir, publicación SFTP ligada a identidad, peticiones Moonraker acotadas y apagado normal revisado con acción separada de parada de emergencia Klipper. La reconexión nunca reanuda automáticamente; la parada de emergencia no es aislamiento eléctrico. La autorización persistente de IP está alineada en EN/ES/PT.

El paquete de banco de `05c2118` pasó las pruebas de código, el arranque con WebView2 y la reconstrucción independiente en Windows. Falta probar el primer arranque de la Pi y el control físico de alimentación en el banco. [Artefacto y suma de verificación](README.md) · [Resultados de CI](https://github.com/3D-uy/KACE-studio/actions/runs/45675094914)

## 🧭 Prioridades

La ayuda de Crowsnest aclara que desmarcar la opción conserva una instalación existente. Verificar esa explicación en EN/ES/PT y WebView2 nativo, y probar tanto una imagen limpia como otra con Crowsnest presente durante la calificación controlada del primer arranque; este cambio de código no califica un paquete.

| Prioridad | Resultado requerido | Referencia |
| --- | --- | --- |
| 1 · Validación de interfaz | Verificar selectores/iconos de Imager, teclado y foco, credenciales, SFTP persistente y recuperación tanto desde código como en WebView2 nativo. | [Desarrollo (EN)](../../docs/DEVELOPMENT.md) |
| 2 · Evidencia de código y paquete | Repetir en el commit de integración la matriz de SO/Python y las verificaciones del bootstrap, los recursos empaquetados y WebView2. | [Checklist (EN)](../../RELEASE_CHECKLIST.md) |
| 3 · Calificación controlada | Probar identidad real del destino, elevación, lectura de verificación, expulsión, primer arranque, SSH/SFTP y finalización KACE bajo control del operador. | [Provisión (EN)](../../docs/IMAGE_PROVISIONING.md) |
| 4 · Distribución y mantenimiento | Para una release pública, obtener autorización y conservar el ejecutable del commit exacto de main, el SHA-256, el manifiesto y la atestación de reconstrucción independiente en Windows. Aplicar la política de firma de esa release. | [Checklist (EN)](../../RELEASE_CHECKLIST.md) |

## Límites de alcance

Pruebas en Linux no equivalen a soporte del escritorio/writer en Linux. Los nuevos targets de firmware y decisiones de seguridad de la impresora corresponden a KACE. Plataformas o flujos adicionales requieren alcance y validación separados.

[Volver al README](README.md)

Las acciones oficiales de reanudación y configuración ahora rechazan importar o ejecutar KACE durante una actualización del runtime o mientras su journal siga pendiente. Tras una actualización interrumpida, completar la recuperación con el instalador verificado antes de reanudar. Esta protección en código no califica el ejecutable histórico.
