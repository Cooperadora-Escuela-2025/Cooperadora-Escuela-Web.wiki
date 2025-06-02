## Proyecto Web
> La aplicación web implementa medidas de seguridad como:

Validación de credenciales: Se verifica que el email exista y que la contraseña coincida con hash seguro.

Usuario activo: Solo se permite acceso si la cuenta está activa.

Generación de JWT: Si todo está bien, se crean y devuelven los tokens JWT access y refresh.

El login valida que el usuario sea legítimo antes de darle acceso, y entrega tokens para la siguiente fase.

Su perfil es protegido con autenticación JWT: Solo usuarios con token válido IsAuthenticated pueden acceder.

Se usa el token para identificar al usuario y mostrar o actualizar su perfil.

No permite acceso anónimo: Sin token válido, no se puede consultar ni modificar el perfil.

***
## Proyecto Móvil
> La app móvil implementa medidas de seguridad como:

Autenticación con JWT: Uso de access y refresh tokens para sesiones seguras.

Validación local: Verificación de formato de email y longitud de contraseña antes de enviar datos.

Almacenamiento cifrado: Tokens guardados con EncryptedSharedPreferences usando cifrado AES-256.

Clave maestra segura: MasterKey protege las preferencias cifradas.

Validación y actualización segura del perfil: Los datos del usuario (DNI, teléfono, turno, grado) se validan localmente y se actualizan mediante llamadas autenticadas con token.

