La plataforma que permite a los alumnos resolver los cuestionarios (tests) generados en Odoo es accesible al alumnado a través de una interfaz WEB (*frontend*). El acceso de los estudiantes a esta plataforma se puede gestionar desde el propio Odoo de forma masiva o individual. Para ello, existe un asistente que facilita tareas como la inscripción, la cancelación del acceso, el restablecimiento de contraseñas o el envío de enlaces de recuperación.

Este asistente puede iniciarse desde las vistas de lista y formulario correspondientes a los alumnos.

![Autenticación en el Frontend](images/frontend-autentication-action.png)

- **Vista de formulario**  
  Utilizando directamente la opción **Autenticación en el frontend** desde el botón desplegable **Acción**, situado en la parte superior del formulario del estudiante.

- **Vista de lista**  
  En esta vista, es necesario **seleccionar previamente** uno o varios estudiantes utilizando la casilla de verificación situada a la izquierda de cada registro.  
  Una vez seleccionados, se accede igualmente a la opción **Autenticación en el frontend** desde el botón **Acción**, en la parte superior de la vista.

## Opciones del asistente

Una vez iniciado el asistente, se mostrará un cuadro de diálogo con varias opciones que permiten configurar la acción que se desea ejecutar sobre los estudiantes seleccionados.

![Asistente](images/frontend-autentication-wizard.png)

Las opciones disponibles son:

- **Acción:**  
  Permite seleccionar la operación a realizar sobre el acceso al frontend. Las opciones incluyen *Inscribir*, *Cancelar*, *Restablecer contraseña* y *Enviar URL de recuperación*.  
  (Véase el apartado [Acciones](#acciones) para más información sobre cada una de ellas.)

- **Comunicar por email:**  
  Si está activado, los estudiantes recibirán una notificación por correo electrónico con información relevante, como el enlace de acceso o las credenciales, en función de la acción seleccionada.

- **N.º de estudiantes:**  
  Indica el número total de registros de estudiantes seleccionados al invocar el asistente.

- **N.º de objetivos:**  
  Representa el número real de registros de estudiantes sobre los que se va a aplicar la acción. Este valor puede ser menor que el total si alguno de los registros no cumple las condiciones necesarias para ejecutar la acción elegida (por ejemplo, si ya está inscrito o no tiene dirección de correo válida).

## Acciones

El asistente de autenticación en el frontend permite ejecutar diferentes operaciones relacionadas con el acceso del alumnado a la plataforma web. A continuación se describen las acciones disponibles:

### Inscribir

Esta opción habilita el acceso al frontend para las personas seleccionadas. Si no estaban registradas previamente, se generarán automáticamente sus credenciales de acceso.

Es habitual combinar esta acción con la opción *Comunicar por email*, de modo que cada estudiante reciba por correo electrónico sus datos de acceso y el enlace correspondiente.

### Cancelar

Revoca el acceso de las personas seleccionadas a la plataforma web. Esta acción es útil cuando un estudiante ha finalizado su formación, ha sido dado de baja o ya no debe acceder al entorno del frontend.

> **Importante:** Esta acción **no elimina** el registro del estudiante en Odoo, únicamente desactiva su autenticación en la plataforma web.

Si se combina esta acción con *Comunicar por email*, se enviará un mensaje informando al estudiante de la revocación de su acceso.

### Restablecer contraseña

Genera una nueva contraseña para las personas seleccionadas. Se recomienda utilizar esta opción cuando se tiene contacto directo con el estudiante y se puede confirmar de inmediato que ha recibido y puede usar la nueva contraseña.

Si no fuese posible esta confirmación directa, es más conveniente optar por [**Enviar URL de recuperación**](#enviar-url-de-recuperación), ya que permite que el propio estudiante establezca una nueva contraseña de forma segura.

También puede combinarse con la opción *Comunicar por email* para que el estudiante reciba directamente la nueva contraseña.

### Enviar URL de recuperación

Envía un enlace temporal, de un solo uso, que permite al estudiante establecer una nueva contraseña sin intervención directa del personal gestor.

Esta opción es la más adecuada cuando el estudiante aún tiene acceso a su correo electrónico pero ha olvidado su contraseña actual.

> **NOTA:**  
> La contraseña se genera automáticamente y se guarda cifrada, sin posibilidad de ser recuperada ni visualizada posteriormente.  
> Por este motivo, **no es posible consultar la contraseña actual de un estudiante**; solo puede restablecerse o enviarse un enlace de recuperación.




