Diagrama de flujo

![Diagrama de flujo](docs/df.png)
![Diagrama de clases](docs/dc.png)
![Diagrama de Pseudocodigo](docs/ps.png)

## Clases principales

### Clase `SistemaCitasConsultorio`
- Clase principal que gestiona la ejecución del programa y los menús según rol.
- Contiene listas de `Doctor`, `Paciente`, `Cita` y `Usuario`.

### Clase `Persona` (abstracta)
- Clase base para `Doctor` y `Paciente`.
- Atributos: `nombre`, `edad`.
- Métodos abstractos: `mostrarInfo()`, `getRol()`.

### Clase `Doctor`
- Hereda de `Persona`.
- Atributos: `especialidad`.
- Métodos: `toString()`, getters.

### Clase `Paciente`
- Hereda de `Persona`.
- Atributos: `historialMedico`.
- Métodos: `toString()`, getters.

### Clase `Cita`
- Relaciona un `Doctor` con un `Paciente` en una fecha.
- Atributos: `doctor`, `paciente`, `fecha`.
- Métodos: `toString()`.

### Clase `Usuario`
- Representa credenciales de acceso.
- Atributos: `nombreUsuario`, `rol`, `contrasena`.
- Métodos: `validarLogin()`, getters, setters.