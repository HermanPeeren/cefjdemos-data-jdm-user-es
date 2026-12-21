<!--
{
    "source": "https://guide.joomla.org/user-guide/configuration/sending-email-using-oauth-2-0",
    "title": "Env\u00edo de correo electr\u00f3nico mediante OAuth 2.0",
    "description": " ",
    "author": ""
}
-->

Desde la versión 6.2, Joomla admite la autenticación OAuth 2.0 para conexiones SMTP.

En lugar de almacenar la contraseña de la cuenta SMTP, Joomla autoriza el acceso a través del proveedor de correo. El proveedor devuelve un **token de actualización** de larga duración, que Joomla puede utilizar posteriormente para solicitar **tokens de acceso** de corta duración para la autenticación SMTP.

El flujo básico es:

    Joomla
      ↓
    Página de autorización del proveedor OAuth
      ↓
    El usuario inicia sesión y concede acceso
      ↓
    El proveedor redirige de vuelta a Joomla
      ↓
    Joomla recibe un código de autorización
      ↓
    Joomla intercambia el código por tokens
      ↓
    Se almacena el token de actualización
      ↓
    Se crean tokens de acceso cuando se requiere autenticación SMTP

Por lo tanto, la contraseña SMTP no se utiliza para la autenticación OAuth 2.0.

## Antes de comenzar

La configuración consta de varios pasos.

1.  Cree o registre una aplicación OAuth con su proveedor de correo.
2.  Configure el URI de redirección permitido de la aplicación.
3.  Configure los permisos SMTP o ámbitos OAuth necesarios.
4.  Cree un ID de cliente y un secreto de cliente.
5.  Si el proveedor lo requiere, publique, implemente o active la aplicación OAuth.
6.  Espere hasta que los cambios del lado del proveedor se hayan propagado. Dependiendo del proveedor y de la configuración del inquilino, esto puede tardar aproximadamente hasta una hora.
7.  Introduzca la configuración de OAuth en Joomla.
8.  Guarde la configuración de Joomla.
9.  Inicie la autorización OAuth desde Joomla.
10.  Inicie sesión en la cuenta SMTP y conceda el permiso solicitado.
11.  Verifique que Joomla haya recibido y almacenado un token de actualización.
12.  Envíe un correo electrónico de prueba.

No dé por hecho que una aplicación OAuth recién creada o modificada se puede utilizar inmediatamente. Los cambios de configuración del lado del proveedor pueden tardar un tiempo en hacerse efectivos.

## Configuración de OAuth 2.0 de Joomla

Abra:

    Sistema
    → Configuración global
    → Servidor
    → Correo

Seleccione:

    Gestor de correo: SMTP
    Autenticación SMTP: OAuth 2.0

Joomla mostrará los campos de configuración de OAuth 2.0.

### Dirección de correo electrónico del remitente

La **Dirección de correo electrónico del remitente** configurada debe coincidir con el buzón utilizado como nombre de usuario SMTP.

Ejemplo:

    Dirección de correo electrónico del remitente:
    user@example.com
    
    Nombre de usuario SMTP:
    user@example.com

Para la configuración estándar de SMTP con OAuth 2.0, ambos valores deben hacer referencia al mismo buzón.

El uso de una dirección de remitente diferente puede requerir permisos adicionales del lado del proveedor, como **Enviar como**, alias o permisos de buzón delegado, y de lo contrario puede provocar que el proveedor rechace el mensaje.

### Nombre de usuario SMTP

El nombre de usuario SMTP identifica el buzón que Joomla utiliza para la autenticación SMTP.

Normalmente, es la dirección de correo electrónico completa:

    user@example.com

La cuenta autorizada durante el flujo OAuth normalmente debe ser la misma cuenta.

### ID de cliente de OAuth2

El ID de cliente identifica la aplicación OAuth registrada con el proveedor de correo.

El proveedor lo genera cuando se crea la aplicación OAuth o el cliente OAuth.

Ejemplo:

    aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee

El ID de cliente no es secreto.

### Secreto de cliente de OAuth2

El secreto de cliente autentica la aplicación OAuth de Joomla ante el proveedor.

El proveedor lo crea junto con la aplicación OAuth o después de crearla.

Ejemplo:

    Secreto de cliente de OAuth2:
    ••••••••••••••••

El secreto de cliente debe mantenerse privado.

No debe:

*   publicarse
*   confirmarse en un repositorio público
*   incluirse en la documentación
*   compartirse entre instalaciones de Joomla no relacionadas, a menos que se utilice intencionadamente la misma aplicación OAuth

### Ámbito de OAuth2

El ámbito indica al proveedor qué permisos solicita Joomla.

Los ámbitos dependen del proveedor.

Para la autenticación SMTP, el ámbito normalmente concede permiso para acceder al correo del usuario o enviarlo a través de su buzón.

Se pueden solicitar uno o más ámbitos.

Si se requieren varios ámbitos, normalmente se separan mediante espacios:

    scope1 scope2 scope3

El valor exacto del ámbito depende del proveedor de correo.

### URL de autorización de OAuth2

La URL de autorización es el punto de conexión del proveedor donde el usuario inicia sesión y concede acceso a Joomla.

Joomla redirige al administrador a esta URL cuando se inicia la autorización OAuth.

A continuación, el proveedor:

1.  autentica al usuario
2.  muestra los permisos solicitados
3.  solicita el consentimiento si es necesario
4.  redirige el navegador de vuelta a Joomla

La URL exacta depende del proveedor.

### URL del token de OAuth2

La URL del token es el punto de conexión del proveedor que Joomla utiliza para intercambiar las credenciales OAuth.

Se utiliza para dos operaciones importantes.

En primer lugar, después de la autorización:

    código de autorización
        ↓
    punto de conexión del token
        ↓
    token de acceso + token de actualización

Más adelante:

    token de actualización
        ↓
    punto de conexión del token
        ↓
    nuevo token de acceso

Normalmente, el administrador nunca interactúa directamente con este punto de conexión.

## URI de redirección de OAuth

Los proveedores de OAuth requieren que la URL de devolución de llamada de Joomla esté registrada en la aplicación de OAuth.

Para Joomla, la URL de devolución de llamada es:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Reemplace:

    https://www.example.com

por la URL real del sitio de Joomla.

La URI de redirección configurada en el proveedor debe coincidir con la URI que Joomla envía durante la autorización.

En particular, compruebe:

*   protocolo
*   nombre de host
*   ruta
*   cadena de consulta
*   ruta del administrador de Joomla

Por ejemplo:

    https://example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

y:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

son URI de redirección diferentes.

## Resumen de Microsoft 365

Para una configuración típica de Microsoft 365 de un solo inquilino, use:

    Host SMTP:
    smtp.office365.com
    
    Puerto SMTP:
    587
    
    Seguridad SMTP:
    STARTTLS
    
    Autenticación SMTP:
    OAuth 2.0
    
    Dirección de correo electrónico del remitente:
    user@example.com
    
    Nombre de usuario SMTP:
    user@example.com
    
    ID de cliente de OAuth2:
    <Application (client) ID>
    
    Secreto de cliente de OAuth2:
    <Client Secret Value>
    
    Ámbito de OAuth2:
    https://outlook.office.com/SMTP.Send offline_access
    
    URL de autorización de OAuth2:
    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize
    
    URL del token de OAuth2:
    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token

Registre esta URI de redirección en Microsoft Entra:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Asegúrese también de que **Authenticated SMTP** esté habilitado para el buzón.

Después de cambiar la aplicación, los permisos o la configuración de Exchange, espere aproximadamente una hora para que los cambios se propaguen.

### Descripción general de Microsoft 365

La configuración de Microsoft consta de:

1.  Registrar una aplicación en Microsoft Entra.
2.  Configurar la URI de redirección de Joomla.
3.  Configurar los permisos SMTP delegados.
4.  Crear un secreto de cliente.
5.  Asegurarse de que SMTP AUTH esté habilitado para el buzón.
6.  Esperar a que se propaguen los cambios de configuración si es necesario.
7.  Introducir la configuración de la aplicación en Joomla.
8.  Autorizar el buzón mediante Joomla.

Es posible que los cambios en los registros de aplicaciones, los permisos, el consentimiento o la configuración de Exchange no sean efectivos de inmediato. En algunos entornos, la propagación puede tardar aproximadamente una hora.

### 1. Registrar la aplicación

Abra el centro de administración de Microsoft Entra.

Vaya a:

    Identity
    → Applications
    → App registrations
    → New registration

Introduzca un nombre, como:

    Joomla SMTP OAuth

Para una instalación de Joomla utilizada con una sola organización de Microsoft 365, normalmente es adecuada una aplicación de un solo inquilino:

    Accounts in this organizational directory only

Después del registro, anote:

    Application (client) ID
    Directory (tenant) ID

Ambos valores están disponibles en la página Overview de la aplicación.

### 2. Configurar la URI de redirección

Abra:

    App registrations
    → Joomla SMTP OAuth
    → Authentication

Añada una plataforma:

    Web

Registre la URL de devolución de llamada de Joomla:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Use la URL real del sitio de Joomla.

### 3. Configurar los permisos SMTP

Joomla requiere acceso SMTP delegado.

El permiso SMTP es:

    https://outlook.office.com/SMTP.Send

Joomla también requiere un token de actualización para que la autenticación SMTP siga funcionando sin que el administrador tenga que iniciar sesión de nuevo.

Por lo tanto, el ámbito de Joomla debe incluir:

    offline_access

El ámbito final es:

    https://outlook.office.com/SMTP.Send offline_access

Según las directivas de Microsoft Entra de la organización, puede ser necesario el consentimiento del administrador.

### 4. Crear el secreto de cliente

Vaya a:

    App registrations
    → Joomla SMTP OAuth
    → Certificates & secrets
    → Client secrets
    → New client secret

Cree un secreto.

Microsoft muestra valores como:

    Secret ID
    Value

Joomla requiere el:

    Value

real.

No introduzca el Secret ID.

Guarde el secreto inmediatamente, ya que es posible que Microsoft solo muestre el valor una vez.

### 5. Habilitar SMTP AUTH

La autorización de OAuth por sí sola no es suficiente si SMTP AUTH está deshabilitado para el buzón.

En el centro de administración de Microsoft 365, compruebe el usuario afectado.

Vaya aproximadamente a:

    Users
    → Active users
    → User
    → Mail
    → Manage email apps

Asegúrese de que:

    Authenticated SMTP

esté habilitado.

Las directivas de Exchange Online de toda la organización o la configuración de seguridad de Microsoft también pueden deshabilitar SMTP AUTH.

Si el flujo de OAuth se completa correctamente, pero SMTP sigue fallando, esta configuración debe ser una de las primeras cosas que se verifiquen.

Los cambios en la configuración de Exchange o del buzón pueden tardar un tiempo en propagarse.

### 6. Configurar Joomla

Use:

    Servidor SMTP:
    smtp.office365.com
    
    Puerto SMTP:
    587
    
    Seguridad SMTP:
    STARTTLS
    
    Autenticación SMTP:
    OAuth 2.0
    
    Dirección de correo electrónico del remitente:
    user@example.com
    
    Nombre de usuario SMTP:
    user@example.com

La **Dirección de correo electrónico del remitente** y el **Nombre de usuario SMTP** normalmente deben ser idénticos.

Usar una dirección de remitente diferente puede requerir permisos adicionales de Microsoft 365, como **Enviar como**.

#### ID de cliente OAuth2 de Microsoft 365

Use el:

    ID de aplicación (cliente)

de la aplicación de Entra.

#### Secreto de cliente OAuth2 de Microsoft 365

Use el **Valor** del secreto de cliente.

#### Ámbito OAuth2 de Microsoft 365

https://outlook.office.com/SMTP.Send offline_access

#### URL de autorización OAuth2 de Microsoft 365

Para una aplicación de un solo inquilino:

    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize

Reemplace `TENANT_ID` por el ID de directorio (inquilino).

#### URL del token OAuth2 de Microsoft 365

https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token

Use el mismo ID de inquilino.

### 7. Autorizar la cuenta

Guarde la configuración de Joomla.

Inicie la autorización de OAuth.

Joomla redirige el navegador a Microsoft.

Inicie sesión con la cuenta configurada como:

    Nombre de usuario SMTP

Apruebe los permisos solicitados.

Microsoft redirige el navegador de vuelta a Joomla.

A continuación, Joomla intercambia el código de autorización por tokens de OAuth y almacena el token de actualización.

Después, Joomla puede obtener nuevos tokens de acceso sin requerir un inicio de sesión interactivo.

## Resumen de Google Gmail y Google Workspace

Para Gmail o Google Workspace, use:

    Servidor SMTP:
    smtp.gmail.com
    
    Puerto SMTP:
    587
    
    Seguridad SMTP:
    STARTTLS
    
    Autenticación SMTP:
    OAuth 2.0
    
    Dirección de correo electrónico del remitente:
    user@example.com
    
    Nombre de usuario SMTP:
    user@example.com
    
    ID de cliente OAuth2:
    <ID de cliente OAuth de Google>
    
    Secreto de cliente OAuth2:
    <Secreto de cliente OAuth de Google>
    
    Ámbito OAuth2:
    https://mail.google.com/
    
    URL de autorización OAuth2:
    https://accounts.google.com/o/oauth2/v2/auth
    
    URL del token OAuth2:
    https://oauth2.googleapis.com/token

Registre este URI de redireccionamiento para el cliente OAuth de Google:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

El cliente OAuth debe usar el tipo de aplicación:

    Aplicación web

Según la audiencia, el estado de publicación, la configuración de usuarios de prueba y los ámbitos solicitados, es posible que la aplicación OAuth deba publicarse o ponerse a disposición del usuario SMTP de alguna otra manera.

Después de cambiar la configuración de la aplicación OAuth, espere aproximadamente una hora para que los cambios se propaguen.

### Descripción general de Google

La configuración de Google consta de:

1.  Crear o seleccionar un proyecto de Google Cloud.
2.  Configurar Google Auth Platform / el consentimiento de OAuth.
3.  Configurar el ámbito de Gmail requerido.
4.  Crear un cliente OAuth web.
5.  Configurar el URI de redireccionamiento de Joomla.
6.  Publicar la aplicación OAuth o ponerla a disposición de los usuarios previstos.
7.  Esperar a que los cambios de configuración se propaguen si es necesario.
8.  Introducir la información del cliente OAuth en Joomla.
9.  Autorizar la cuenta de Gmail o Google Workspace.

Es posible que los cambios en la configuración de OAuth de Google, la configuración del consentimiento, los ámbitos, la configuración de usuarios de prueba o la publicación de la aplicación no sean efectivos inmediatamente. En algunos casos, espere aproximadamente una hora antes de considerar que una configuración está dañada.

### 1. Crear o seleccionar un proyecto de Google Cloud

Abra Google Cloud Console.

Cree un proyecto nuevo o seleccione un proyecto existente destinado a la instalación de Joomla.

La configuración y las credenciales de OAuth pertenecen a este proyecto.

### 2. Configurar Google Auth Platform

Abra:

    Google Auth Platform

Configure los siguientes elementos de la aplicación:

    Marca
    Audiencia
    Acceso a los datos

Como mínimo, configure:

*   nombre de la aplicación
*   correo electrónico de asistencia
*   contacto del desarrollador
*   audiencia prevista

Para una organización de Google Workspace, una aplicación destinada únicamente a usuarios dentro de la organización normalmente puede usar una audiencia interna.

Para aplicaciones externas, configure el estado de publicación y los usuarios de prueba adecuados.

### 3. Configurar el ámbito de Gmail

Para el acceso OAuth SMTP de Gmail, use:

    https://mail.google.com/

Esto concede el acceso OAuth necesario para la autenticación SMTP de Gmail.

Google considera que el ámbito es sensible o restringido, por lo que pueden aplicarse requisitos adicionales de verificación de Google a las aplicaciones públicas.

Para uso organizativo privado, especialmente con Google Workspace, los requisitos pueden ser diferentes.

### 4. Crear el cliente OAuth

Abra:

    Google Auth Platform
    → Clientes

Cree un cliente OAuth nuevo.

Elija:

    Aplicación web

Joomla es una aplicación web del lado del servidor y requiere un cliente OAuth web.

### 5. Configure la URI de redireccionamiento

En el cliente OAuth, añada la URI de redireccionamiento autorizada:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Utilice la URL exacta de Joomla.

Debe registrarse la URL completa de devolución de llamada.

Registrar únicamente:

    https://www.example.com

no es suficiente.

### 6. Publique o habilite la aplicación

Según la audiencia configurada y el tipo de cuenta de Google, puede que sea necesario publicar la aplicación o añadir explícitamente usuarios como usuarios de prueba.

Antes de solucionar problemas de Joomla, verifique que la cuenta utilizada para SMTP tenga realmente permiso para autorizar la aplicación OAuth.

Después de cambiar:

*   la audiencia
*   los usuarios de prueba
*   los ámbitos solicitados
*   el estado de publicación
*   la configuración del cliente OAuth

espere un tiempo para que los cambios se propaguen.

En algunos casos, esto puede tardar aproximadamente hasta una hora.

### 7. Copie las credenciales de OAuth

Google proporciona:

    ID de cliente
    Secreto de cliente

Un ID de cliente de Google normalmente tiene un aspecto similar a:

    123456789012-example.apps.googleusercontent.com

Copie ambos valores en Joomla.

Mantenga privado el secreto de cliente.

### 8. Configure Joomla

Utilice:

    Host SMTP:
    smtp.gmail.com
    
    Puerto SMTP:
    587
    
    Seguridad SMTP:
    STARTTLS
    
    Autenticación SMTP:
    OAuth 2.0
    
    Dirección de correo electrónico del remitente:
    user@example.com
    
    Nombre de usuario SMTP:
    user@example.com

La **Dirección de correo electrónico del remitente** y el **Nombre de usuario SMTP** normalmente deben ser idénticos.

Utilizar una dirección de remitente diferente puede requerir configuración adicional de alias o delegación en Google Workspace o Gmail.

#### ID de cliente de Google OAuth2

Utilice el ID de cliente OAuth creado en Google Cloud.

#### Secreto de cliente de Google OAuth2

Utilice el secreto creado para el cliente OAuth de Google.

#### Ámbito de Google OAuth2

https://mail.google.com/

#### URL de autorización de Google OAuth2

https://accounts.google.com/o/oauth2/v2/auth

#### URL de token de Google OAuth2

https://oauth2.googleapis.com/token

### 9. Autorice la cuenta

Guarde la configuración de Joomla.

Inicie la autorización de OAuth.

Joomla redirigirá al administrador a Google.

Inicie sesión utilizando la cuenta de Gmail o Google Workspace configurada como:

    Nombre de usuario SMTP

Apruebe el permiso de Gmail solicitado.

Google redirigirá de nuevo a Joomla.

Joomla intercambiará el código de autorización por tokens de OAuth y almacenará el token de actualización.

A continuación, el token de actualización se utilizará para solicitar nuevos tokens de acceso de corta duración cada vez que se requiera la autenticación SMTP.

## Comprobación final

Una vez completada la configuración, verifique lo siguiente:

*   La autenticación SMTP está configurada como `OAuth 2.0`.
*   La dirección de correo electrónico del remitente coincide con el nombre de usuario SMTP.
*   El nombre de usuario SMTP coincide con el buzón autorizado.
*   El ID de cliente es correcto.
*   El secreto de cliente es correcto.
*   El ámbito coincide con el proveedor.
*   La URL de autorización es correcta.
*   La URL de token es correcta.
*   La URL de devolución de llamada de Joomla está registrada exactamente en el proveedor.
*   La aplicación OAuth está habilitada o publicada para el usuario afectado.
*   Los cambios del lado del proveedor han tenido tiempo suficiente para propagarse.
*   Joomla ha completado correctamente la autorización de OAuth.
*   Joomla ha recibido un token de actualización.
*   Se puede enviar correctamente un correo electrónico de prueba desde Joomla.

*Traducido por openai.com*