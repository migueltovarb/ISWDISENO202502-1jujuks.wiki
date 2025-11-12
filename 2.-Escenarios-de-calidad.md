# 🧩 Escenarios de Calidad — Sistema de Gestión de Citas Médicas

A continuación, se presentan los escenarios de calidad identificados para el sistema de gestión de citas médicas, considerando los principales atributos de calidad definidos en la arquitectura del sistema.

| Nº | Atributo de calidad | Estímulo | Fuente | Ambiente | Respuesta esperada | Medida de éxito | Prioridad |
|----|----------------------|-----------|----------|------------|--------------------|-----------------|------------|
| 1 | **Rendimiento** | Registrar una cita médica | Usuario autenticado | Normal (50 usuarios simultáneos) | La cita se guarda correctamente en menos de 3 segundos | Tiempo de respuesta menor a 3 segundos | Alta |
| 2 | **Disponibilidad** | Intentar acceder al sistema | Paciente o médico | Sistema en horario de atención | El sistema responde y permite acceso sin errores | Porcentaje de tiempo en línea mayor al 99% | Alta |
| 3 | **Seguridad** | Intento de acceso con credenciales incorrectas | Usuario no autenticado | Normal | El sistema bloquea el acceso y muestra mensaje de error sin revelar datos | Accesos no autorizados = 0 | Alta |
| 4 | **Usabilidad** | Navegar por el módulo de agendamiento | Paciente | Normal | El usuario logra agendar una cita sin ayuda externa | Tasa de éxito del 95% en pruebas de usuarios | Media |
| 5 | **Mantenibilidad** | Actualizar módulo de recordatorios | Equipo de desarrollo | En mantenimiento planificado | Los cambios se despliegan sin afectar otros módulos | Tiempo de despliegue menor a 15 minutos | Media |
| 6 | **Escalabilidad** | Incremento de usuarios activos de 100 a 500 | Sistema en producción | Alta demanda | El sistema mantiene tiempos de respuesta aceptables | CPU < 80% y sin caídas | Alta |
| 7 | **Confiabilidad** | Corte inesperado de energía | Sistema | Repentino | El sistema se recupera automáticamente y preserva los datos agendados | Recuperación en menos de 1 minuto y sin pérdida de datos | Alta |
