# Backlog

Contexto y decisiones del proyecto: ver [CLAUDE.md](CLAUDE.md).

Se toman de a una, en orden. Para cada una: `/story` (criterios y plan) y luego `/pair` (construir con tests). Al terminar una, marcarla con `[x]`.

- [ ] 1. Como vecino afectado, quiero tener la app publicada con el stack de `fiestas-vecinos` y su base D1, para empezar a registrar sobre una base real.
- [ ] 2. Como vecino afectado, quiero registrar una fiesta con fecha, hora de inicio y hora de término desde mi celular, y verla en una lista con la fecha y hora en que quedó guardada, para dejar constancia. Requiere: #1
- [ ] 3. Como vecino afectado, quiero entrar con mi código de 5 números en un teclado tipo celular, para que nadie más vea mis registros. Requiere: #2
- [ ] 4. Como vecino afectado, quiero elegir de cuál de los 2 vecinos iniciales es la fiesta, para distinguirlos. Requiere: #2
- [ ] 5. Como vecino afectado, quiero agregar otros vecinos a la lista, para registrar a más gente. Requiere: #4
- [ ] 6. Como vecino afectado, quiero marcar si hubo ruidos molestos (sí o no), para documentar la molestia. Requiere: #2
- [ ] 7. Como vecino afectado, quiero seleccionar etiquetas de tipo de ruido (por ejemplo gritos), para detallar qué pasó. Requiere: #6
- [ ] 8. Como vecino afectado, quiero crear y editar la lista de etiquetas, para adaptarla a lo que ocurre. Requiere: #7
- [ ] 9. Como vecino afectado, quiero marcar la hora de inicio como aproximada, para registrar cuando no la sé con exactitud. Requiere: #2
- [ ] 10. Como vecino afectado, quiero iniciar un registro cuando empieza la fiesta y cerrarlo después con la hora de término, para no olvidar esa hora. Requiere: #2
- [ ] 11. Como vecino afectado, quiero editar o borrar un registro, para corregir errores. Requiere: #2
- [ ] 12. Como vecino afectado, quiero filtrar la lista por vecino, para ver el historial de cada uno. Requiere: #4
- [ ] 13. Como vecino afectado, quiero exportar todos mis registros, o solo los de un vecino, en CSV o JSON, para analizarlos con otras herramientas. Requiere: #4
