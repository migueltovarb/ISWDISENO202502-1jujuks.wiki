# 📋 Requerimientos del Sistema

## 🔹 Requerimientos Funcionales

| N° | Nombre | Descripción |
|----|---------|-------------|
| RQ-001 | Registro de usuarios | El sistema debe permitir a pacientes, médicos y personal administrativo registrarse con correo o número de documento. |
| RQ-002 | Autenticación de usuarios | El sistema debe permitir a los usuarios iniciar sesión con sus credenciales registradas, verificando correo y contraseña. |
| RQ-005 | Creación de citas | Los pacientes deben poder agendar citas seleccionando médico, fecha, hora y tipo de cita. |
| RQ-006 | Modificación de citas | Los pacientes deben poder modificar la fecha, hora o tipo de una cita agendada. |
| RQ-007 | Cancelación de citas | Los pacientes deben poder cancelar citas médicas antes de la hora programada, notificando al médico. |
| RQ-008 | Consulta de disponibilidad médica | El sistema debe mostrar los horarios disponibles de cada médico. |
| RQ-014 | Notificaciones automáticas | El sistema debe enviar recordatorios automáticos a pacientes y médicos. |
| RQ-016 | Historial de citas del paciente | El paciente debe poder consultar su historial de citas anteriores. |

## 🔹 Requerimientos No Funcionales

| N° | Categoría | Descripción |
|----|------------|-------------|
| RNF-01 | Usabilidad | La interfaz debe ser intuitiva, fácil de usar y accesible desde dispositivos móviles. |
| RNF-02 | Seguridad | Las contraseñas deben almacenarse encriptadas y la información médica protegida. |
| RNF-03 | Rendimiento | Las operaciones deben realizarse en menos de 3 segundos. |
| RNF-04 | Disponibilidad | El sistema debe estar disponible el 99% del tiempo. |
| RNF-05 | Escalabilidad | El sistema debe permitir agregar nuevos servicios sin afectar el rendimiento. |
| RNF-06 | Compatibilidad | Debe funcionar en los principales navegadores web. |
| RNF-07 | Mantenibilidad | El código debe estar modularizado y documentado. |
| RNF-08 | Confiabilidad | El sistema debe garantizar la integridad de los datos en todo momento. |
