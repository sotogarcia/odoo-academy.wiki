Este documento ofrece una guía paso a paso para acceder a la plataforma Odoo, desde la recepción del correo de invitación hasta las opciones disponibles para recuperar el acceso en caso de haber olvidado la contraseña.

## Invitación

La creación de una nueva cuenta en Odoo debe ser gestionada por un administrador del sistema, quien la asociará a la dirección de correo electrónico de la persona interesada.

Una vez creada la cuenta, se enviará un **correo electrónico de invitación** a la dirección proporcionada. Este mensaje incluirá un enlace que permite acceder a una página donde el usuario podrá **definir su contraseña personal**.

Las contraseñas se almacenan de forma cifrada, por lo que **nadie más puede conocerlas ni recuperarlas**. En caso de pérdida, será necesario restablecerla mediante el procedimiento indicado más adelante.

### Sobre las contraseñas

A continuación, se ofrecen algunas recomendaciones para crear una contraseña segura:

- Utiliza al menos 8 caracteres.
- Combina letras mayúsculas y minúsculas, números y símbolos.
- Evita datos personales fácilmente identificables, como nombres, fechas de nacimiento o direcciones.
- No reutilices contraseñas que ya hayas usado en otros servicios.

Para mantener un nivel adecuado de seguridad, se recomienda **cambiar la contraseña al menos cada seis meses**.

## Iniciar sesión

Para acceder a la plataforma, visita la dirección correspondiente al sitio web. En la parte superior derecha encontrarás un enlace con el texto **«Identificarse»**, que lleva a la página de inicio de sesión: `/web/login`.

![Iniciar sesión](images/login.png)

Una vez en la página de inicio de sesión:

1. Introduce tu nombre de usuario (normalmente, tu dirección de correo electrónico).
2. Escribe tu contraseña.
3. Haz clic en **Iniciar Sesión**.

Tras iniciar sesión, serás **redirigido automáticamente a la página de inicio** asociada a tu cuenta de usuario.


## Restablecer la contraseña

Si has olvidado tu contraseña o no puedes acceder a tu cuenta, puedes restablecerla fácilmente desde la página de inicio de sesión.

En dicha página encontrarás un enlace con el texto **Restablecer contraseña**, ubicado debajo del botón de inicio de sesión.

![Restablecer contraseña](images/login-reset-password-button.png)

Al hacer clic en ese enlace, serás redirigido al formulario de recuperación de acceso `/web/reset_password`, cuya apariencia es similar a la siguiente:

![Formulario de restablecimiento](images/reset_password.png)

En esta página:

1. Introduce la dirección de correo electrónico **asociada a tu cuenta de Odoo**.
2. Haz clic en **Confirmar**.  
   En unos instantes recibirás un **correo electrónico con un enlace y las instrucciones necesarias** para continuar con el proceso.

Ese enlace te llevará directamente a un formulario donde podrás establecer una nueva contraseña:

![Establecer la contraseña nueva](images/set-new-password.png)

En este formulario deberás:

- Confirmar tu dirección de correo electrónico (que ya vendrá pre-rellenada),
- Introducir la nueva contraseña,
- Confirmarla nuevamente escribiéndola por segunda vez,
- Y hacer clic en **Confirmar** para finalizar el proceso.

> **NOTAS IMPORTANTES:**
>
> - El enlace para restablecer la contraseña es **de un solo uso** y tiene una validez limitada en el tiempo.
> - No puede usarse para iniciar sesión directamente; su única función es permitirte definir una nueva contraseña.
> - Si en el futuro vuelves a olvidar tu contraseña, puedes repetir este mismo procedimiento cuantas veces sea necesario.
> - Si no recibes el correo de restablecimiento, revisa tu carpeta de **correo no deseado (spam)** o contacta con el administrador del sistema para obtener asistencia.

Este mecanismo es la única forma disponible para recuperar el acceso a tu cuenta en caso de olvidar la contraseña, ya que Odoo **no almacena las contraseñas en texto plano** y nadie —ni siquiera los administradores— puede consultarlas ni recuperarlas manualmente.



