# Fútbol en Claro Lab Publicador

Aplicación de uso propio para preparar, subir y programar vídeos educativos originales en el canal [Fútbol en Claro Lab](https://www.youtube.com/@futbolenclarolab). Su configuración y credenciales están en un repositorio privado separado; este repositorio solo contiene información pública.

La aplicación solicita autorización de YouTube para subir vídeos y leer la identidad, los vídeos y sus estados de publicación. Comprueba el identificador del canal antes de subir. No ofrece acceso a terceros ni requiere pagos. La autorización de Google y la subida programada se han verificado. La generación continua se activa por separado después de comprobar su calidad.

## Privacidad

Actualización: 3 de diciembre de 2026.

El publicador está destinado exclusivamente a la persona que administra Fútbol en Claro Lab. No admite registros de otros usuarios.

### Datos y finalidad

La conexión usa el identificador del canal, metadatos de sus vídeos, fechas y estados de publicación, además de credenciales OAuth para enviar los vídeos autorizados. Conserva un registro privado de identificadores, huellas de archivos y horarios para evitar subidas duplicadas y comprobar la programación. No necesita acceso a Gmail, contactos, pagos ni contraseñas de Google.

### Servicios y conservación

Google procesa la autorización y aloja los vídeos. GitHub Actions ejecuta el publicador; las credenciales se guardan como secretos cifrados del repositorio privado y se utilizan en memoria durante las ejecuciones. Los registros de publicación permanecen en ese repositorio mientras sean necesarios para gestionar el canal. Los archivos temporales de producción pueden conservarse en cachés o artefactos privados con caducidad.

Las fuentes públicas de fútbol y los guiones originales se envían a Gemini API para redactar y revisar el contenido. Se envían también imágenes de las animaciones propias para comprobar su coherencia visual. Los guiones originales se envían a Speechify para generar la narración. Estas solicitudes no incluyen credenciales ni datos privados obtenidos de YouTube. Los datos obtenidos mediante YouTube API no se utilizan para entrenar modelos de inteligencia artificial, ni se venden, ni se ceden a anunciantes. No se introducen credenciales en este repositorio público.

### Control del acceso

La persona administradora puede revocar el acceso desde [las conexiones de su cuenta de Google](https://myaccount.google.com/connections), desactivar el flujo de GitHub Actions y retirar sus secretos. Revocar la conexión no borra los vídeos que ya se hayan subido a YouTube. Para solicitar la eliminación de registros privados, puede contactar con correoiaig@gmail.com.

El uso de la información recibida de las APIs de Google se ajustará a la [Política de Datos del Usuario de los Servicios de las APIs de Google](https://developers.google.com/terms/api-services-user-data-policy), incluidos los requisitos de uso limitado cuando sean aplicables.

Las páginas de GitHub y los servicios externos aplican también sus propias políticas de privacidad.

## Condiciones de uso

Esta herramienta es de uso privado para administrar el canal del titular que autoriza la conexión. No ofrece servicios a terceros, suscripciones ni cargos. El acceso se limita a las funciones autorizadas y puede revocarse desde la cuenta de Google. No garantiza disponibilidad permanente, visualizaciones, ingresos ni admisión en el Programa para Partners de YouTube. El uso de cada plataforma sigue sujeto a las condiciones de esa plataforma.
