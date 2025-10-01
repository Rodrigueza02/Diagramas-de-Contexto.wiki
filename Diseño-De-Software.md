Primera Actividad 

Taller – Modularización y Componentización
Ejercicio 1 – Centro Médico
1.	Funcionalidades
Registro y autenticación de pacientes, médicos y administradores.
Reserva y cancelación de citas.
Gestión de agenda y disponibilidad de médicos.
Administración de usuarios, especialidades y reportes.
Envío de notificaciones de recordatorios y cambios de citas.
2.	Componentes
:Usuarios
:Agenda
:Citas
:Notificaciones
:FrontendPacientes (afuera del subsistema)
3.	Interfaces
Usuarios provee DatosUsuario
Agenda provee Disponibilidad
Notificaciones provee EnviarAviso
Citas requiere DatosUsuario, requiere Disponibilidad, requiere EnviarAviso, provee GestionCitas
FrontendPacientes requiere GestionCitas
4.	Análisis
El módulo central es Citas, que orquesta las reservas y depende de Agenda, Usuarios y Notificaciones. Este diseño permite bajo acoplamiento y facilita ampliaciones como teleconsultas o integración móvil.

<img width="953" height="530" alt="image" src="https://github.com/user-attachments/assets/5437ee73-4acb-41bb-8f84-b5c93677a65e" />

Ejercicio 2 – Rappi/Uber Eats
1.	Funcionalidades
Registro de usuarios, restaurantes y repartidores.
Gestión de pedidos, pagos y entregas.
Visualización de menú y disponibilidad de productos.
Asignación automática de repartidores.
Notificaciones del estado de pedido.
2.	Componentes
:GestiónUsuarios
:GestiónRepartidores
:Pagos
:GestiónPedidos
:Notificaciones
:FrontendClientes (afuera del subsistema)
3.	Interfaces
GestiónUsuarios provee DatosUsuario
GestiónRepartidores provee DisponibilidadRepartidor
Pagos provee EstadoPago
GestiónPedidos requiere DatosUsuario, requiere DisponibilidadRepartidor, requiere EstadoPago, provee CrearPedido, provee ConfirmacionPedido
Notificaciones requiere ConfirmacionPedido
FrontendClientes requiere CrearPedido, requiere ConfirmacionPedido
4.	Análisis
El núcleo del sistema es GestiónPedidos, que coordina con Usuarios, Repartidores y Pagos. Este diseño asegura escalabilidad y permite trabajar con microservicios, de modo que cada componente se puede desplegar y mantener de manera independiente.

<img width="886" height="608" alt="image" src="https://github.com/user-attachments/assets/72ac940e-f2aa-41eb-bc13-e1eba0969791" />

Ejercicio 3 – Biblioteca
1.	Funcionalidades
Consultar catálogo de libros.
Registrar usuarios y préstamos.
Procesar devoluciones y controlar moras.
Generar reportes de uso.
Enviar recordatorios.
2.	Componentes
:CatálogoLibros
:GestiónUsuarios
:Préstamos
:Notificaciones
:FrontendUsuarios (afuera del subsistema)
3.	Interfaces
CatálogoLibros provee ConsultarLibros
GestiónUsuarios provee DatosUsuario
Préstamos requiere ConsultarLibros, requiere DatosUsuario, provee RegistroPrestamo
Notificaciones requiere RegistroPrestamo
FrontendUsuarios requiere ConsultarLibros, requiere RegistroPrestamo
4.	Análisis
El sistema se refactoriza en componentes independientes. Préstamos queda como núcleo y depende de CatálogoLibros y GestiónUsuarios. Con esta modularización se logra alta cohesión y bajo acoplamiento, lo que facilita el mantenimiento y la futura extensión, como por ejemplo préstamos digitales.

<img width="921" height="602" alt="image" src="https://github.com/user-attachments/assets/e28e536f-77fb-487c-a56d-6c1a3e0f7358" />



