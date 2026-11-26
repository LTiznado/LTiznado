# Sistema de salud — proyecto académico de POO

[Volver al perfil](../README.md)

**Origen:** proyecto académico de escritorio con Java Swing y MySQL.

## Trabajo original

Organización del sistema en modelos, vistas, controladores y DAO; formularios de acceso, personas y usuarios, con roles de administrador, doctor y paciente.

## Actualización con asistencia de IA

- Corrección del punto de entrada y de las dependencias de compilación mediante Maven.
- Configuración de la conexión fuera del código.
- Consultas SQL parametrizadas y contraseñas protegidas mediante hash con sal.
- Registro de persona, cuenta y rol dentro de una transacción.
- Agenda para crear, consultar y cancelar citas, con acceso según el rol y prevención de reservas simultáneas.
- Comprobante de cita y registro persistente de reclamos.
- Demo H2 local con identidades ficticias.
- **29 pruebas automatizadas correctas** en la entrega del 26 de noviembre de 2026, comprobadas localmente y en GitHub Actions.

**Tecnologías:** Java 17, Swing, JDBC, Maven, H2 y configuración para MySQL.

## Límites de la entrega

La instalación no se ha validado contra un servidor MySQL real. No incluye historia clínica, cobros ni notificaciones. Los formularios originales mantienen parte de su presentación y se conserva código de referencia académico.

Es una demostración académica y no está validada para uso clínico en producción. El código, el ejecutable y sus cuentas ficticias se mantienen en el repositorio privado; el dump original con datos y contraseñas antiguas no forma parte de esta presentación pública.
