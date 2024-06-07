
### 1. Concern : Portabilidad:
- ATRIBUTO DE CALIDAD: Modificabilidad
* #### Correcta Gestión de Citas por parte de los pacientes a mediante Página web:   
Los pacientes deben poder gestionar sus citas a través de una plataforma en Internet. Esta plataforma les permitirá agendar, modificar, cancelar y consultar sus citas de manera fácil y segura. Además, los pacientes deben poder acceder a sus datos personales y a los resultados de sus exámenes asociados a su RUT.

### 2. Concern: Configurabilidad y composabilidad:
- ATRIBUTO DE CALIDAD: Modificabilidad 
* #### Gestión de Cuentas de Usuario con Roles Específicos:   
Cada persona debe tener su propia cuenta de acceso con un rol específico que defina sus facultades y responsabilidades dentro del sistema. Es decir, una cuenta con el rol de paciente no puede gestionar horas con sobrecupos ni acceder a las estadísticas realizadas. Estas facultades están reservadas para el personal médico y el jefe de unidad, respectivamente. 

* #### Gestión de Sobrecupo :  
La aplicación web debe permitir de manera eficiente generar horas de sobrecupos si es que se requiere. El rol de  personal administrativo (Secretaria) y Tens son los encargados principalmente de evaluar y agendar estas citas adicionales. 

### 3. Concern:  Auditoría y registro de transacciones:
- ATRIBUTO DE CALIDAD: Modificabilidad 
Que pueda ver la disponibilidad de personal, vacaciones, licencias
médicas, permisos administrativos.

analísis de de concerns

1.- Hasta ahora 

2.- En nuestro diseño creamos diferentes roles para cada tipo de usuario en la página. Los sobrecupos solo los puede realizar el usuario con rol de jefe de unidad, los resultados de exámenes solo pueden verlos los médicos, TENS y el jefe de unidad. Todo esto está organizado a la hora de guardar los usuarios en la base de datos.

Para la gestión de sobrecupo, nuestra idea es implementar una opción de agregar un sobrecupo como una extensión horaria. Por ejemplo, si el horario es hasta las 19:00, se creará un horario para las 19:00 el cual será realizado por TENS y médicos que deseen hacer tiempo extra pagado. Todo quedará en el registro de la página el cual la secretaria lo tendrá anotado.

Trade-offs: 
- A cambio de crear un sistema de sobrecupos podríamos estar afectando al personal del hospital, dado que no respetamos sus tiempos.
- Si por ejemplo implementaramos el sobrecupo como para "inyectar" un horario en medio de los otros del día, transgrediríamos a los pacientes con su toma de horarios. Además, deberíamos de reestructurar todo el sistema de la base de datos, para que cuando se crease un sobrecupo, se moverían todos los horarios del día, complicando en extremo el desarrollo.
- Una opción dejar un equipo destinado para Sobrecupo a partir de una cierta hora, pero quizás afectaríamos el flujo de trabajo y no podríamos gestionar mas de un Sobrecupo a la vez.

3.- Un concern importante es la gestión de vacaciones y licencias de los/as trabajadores/as. Dado que nosotros no poseemos con un sistema de gestión de vacaiones ni gente capacitada para ello (RRHH), la única opción que tenemos es de dar este poder al jefe de unidad, el cual no posee las cualidades para gestionar licencias, vacaiones, entre otros.

Trade-offs:
- Dado que no existe un ente regulador de vacaciones, habría que darle la gestión de este al jefe de unidad, el cual no posee las capacidades ni capacitaciones para esto. Algo que podemos ofrecer es una ventana en la cual se muestra la disponibilidad de cada empleado/a, la cual debe ser declarada a inicios de mes para implementarla en la BD.

