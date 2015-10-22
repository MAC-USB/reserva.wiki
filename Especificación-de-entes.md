Descripción de los entes relevantes para el sistema. Cabe destacar que los entes **no se refieren a entidades ni tablas en la base de datos**. Este documento sólo describe pedazos de información recolectada como universo del discurso.


### 1. Sala
**Descripción:** Espacio físico del edificio donde se puede dar clases.

**Atributos:**
* Nombre
* Capacidad
* Ubicación
* Preparador LDAC responsable
* Sistemas operativos disponibles
* Posee video beam funcional
* Software disponible (versiones incluídas) 

### 2. Departamento
**Descripción**: Según los criterios de la universidad.

**Atributos:**
* Nombre
* Teléfono
* Correo
* Persona de contacto (nombre solamente)

###3. Reservador
**Descripción**: Persona que puede hacer una reserva. Puede ser administrador o no. 

**Atributos**:
* Nombre
* Contraseña
* Correo 
* Departamento al que se asocia (a menos que sea administrador)

###4. Responsable 
**Descipción:** Persona responsable por la reserva. Puede ser cualquier persona que designe el departamento.

**Atributos**:
* Nombre
* Título
* Teléfono
* Correo

###5. Encargado
**Descripción**: Persona que imparte una clase en una sala. Puede ser cualquier persona que designe el responsable o el departamento

**Atributos**:
* Nombre
* Titulo (profesor, preparador, otro)
* Correo
* Teléfono
* Carnet (opcional)
* Carrera (opcional)
* Oficina (opcional)

###6. Materia
**Descripción**: Según los criterios de la universidad.

**Atributos**:
* Código
* Nombre
* Departamento al que pertenece


###7. Reserva
**Descripción**: Secuencia de sala, materia, responsable, reservador y encargado (opcional).

**Atributos**:
* Listas de horarios: lista compuesta de: dia, hora inicio, hora fin.
* Lista de semanas activas: Números de las semanas a las que aplica la reserva.
* Requiere video-beam
* Requirimientos adicionales: Texto que puede solicitar un reservador
