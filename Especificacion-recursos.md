**Rutas utilizadas por el servicio web del sistema para acceder a sus recursos**

| Nombre   | URI            | GET   | POST   | PUT   | DELETE   |
| -------- |:--------------:|:-----:|:------:|:-----:|:--------:|
| Lista recursos | r/| Lista de recursos |
| Lista salas | r/salas/       | Lista de salas | 
| Salas | r/salas/a/ | Detalles de la sala |   | Modificar atributos de la sala   |
| Lista reservas | r/salas/a/reservas/   | Lista de reservas   | Agregar reserva   |   | Dropear todo   |
| Reserva | r/salas/a/reservas/id2   | Detalles de la reserva   |   | Modificar reserva   | Borrar reserva   |
| Lista software | r/salas/a/software/ | Lista de software   | Crear software   |   | Dropear lista   |
| Software | r/salas/a/software/id3 | Detalles del software | | Modificar Atributos | Borrar software |
| Lista materias | r/materias/   | Lista de materias | Crear materia |
| Materias | r/materias/CI1111   | Detalles materia | | Modificar | Borrar materia |
| Lista usuarios | r/Usuarios/ | Lista usuarios | Crear usuario |
| Usuario | r/Usuarios/id8 | Detalles usuario | | Modificar | Borrar |
| Lista departamentos | r/Departamentos/ | Lista departamentos |
| Departamento | r/Departamentos/MA | Detalles del departamento | | Modificar |