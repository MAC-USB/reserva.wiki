### Sala
**Descripción:** Espacio físico del edificio donde se puede dar clases.

**Atributos:**
* Nombre
* Capacidad
* Ubicación
* Preparador LDAC responsable
* Sistemas operativos disponibles
* Posee video beam funcional
* Software disponible (versiones incluídas) 

### Departamento
**Descripción**: Según los criterios de la universidad.

**Atributos:**
* Nombre
* Teléfono
* Correo
* Persona de contacto (nombre solamente)

###Reservador
**Descripción**: Persona que puede hacer una reserva. Puede ser administrador o no. 

**Atributos**:
* Nombre
* Contraseña
* Correo 
* Departamento al que se asocia (a menos que sea administrador)

###Responsable 
**Descipción:** Persona responsable por la reserva. Puede ser cualquier persona que designe el departamento.

**Atributos**:
* Nombre
* Título
* Teléfono
* Correo

###Encargado
**Descripción**: Persona que imparte una clase en una sala. Puede ser cualquier persona que designe el responsable o el departamento

**Atributos**:
* Nombre
* Titulo (profesor, preparador, otro)
* Correo
* Teléfono
* Carnet (opcional)
* Carrera (opcional)
* Oficina (opcional)

###Materia
**Descripción**: Según los criterios de la universidad.

**Atributos**:
* Código
* Nombre
* Departamento al que pertenece


###Reserva
**Descripción**: Secuencia de sala, materia, responsable, reservador y encargado (opcional).

**Atributos**:
* Horarios: dia, hora, semana
* Requiere video-beam
* Software mínimo requerido
