<a href="https://developer.android.com/docs" target="_blank"><img src="https://github.com/IESCampanillas/proyectos-dam-2023/blob/master/imagenes/logo_android.png?raw=true" width="500px" /></a>


## Requisitos funcionales

La aplicación Android será de temática libre y deberá ser totalmente funcional y estar lo suficientemente probada como para no contener errores. La funcionalidad de la aplicación deberá cubrir los contenidos impartidos durante el primer y segundo trimestre. No obstante, podrán incorporarse otras funcionalidades no estudiadas o estudiadas parcialmente en clase, aunque su utilización deberá documentarse convenientemente.

En este sentido, para el desarrollo de la app deberán utilizarse:
* Lenguaje Kotlin (**obligatorio**)
* Material Design (**obligatoriamente**).
* Diferentes layouts y vistas (**TextView**, **EditText**, **Button**, **Switch**, **Spinner**, etc.) en función de las necesidades de la aplicación. Esto es, el alumno no deberá basarse en el mismo tipo de layouts y elementos para construir la interfaz, sino que utilizará algunos de los estudiados para demostrar su conocimiento y dotar de versatilidad la UI.
* Se utilizará correctamente el control **RecyclerView** para mostrar listas de elementos en pantalla, utilizando de manera conveniente el adaptador asociado y el patrón de diseño **ViewHolder**.
* Menú genérico de opciones.
* Menú contextual (aparece con una presión larga en la pantalla).
* Se incluirán además diálogos (**Snackbar**) para mostrar mensajes al usuario siempre que sea conveniente, además de cuadros de alerta (**Material Design Alert Dialogs**), correctamente maquetados, para mostrar ventanas de solicitud de información
* Login/Logout sobre Firebase. Opcionalmente podrá utilizarse la librería **FirebaseUI** para realizar iniciar/cerrar sesión con cuentas de Facebook, Twitter o Github.
* Se deberá internacionalizar correctamente la aplicación (dos idiomas mínimo, incluido el español).
* Utilización de **Observables**.
* Botones flotantes.
* Acceso a datos con Firestore.
* Preferencias con Shared Preferences.
* Almacenamiento en la nube con Cloud Storage.
* Acceso a la galería y cámara del dispositivo.
* Comprobación y solicitud de permisos.
* Fragmentos.
* Animaciones y elementos multimedia (vídeo, sonido).

## Acceso a los datos
La persistencia se deberá realizar mediante una base de datos Firebase Storage o combinando ésta con una base de datos local SQLite (utilizando la librería **ROOM**), tal y como se estudió en clase. En cualquier caso, se deberá documentar convenientemente la opción elegida e incluir el esquema E/R y/o estructura de la base de datos. 

## Aplicación instalable
La aplicación debe estar compilada para ser instalada en un dispositivo Android. Se debe incluir obligatoriamente el fichero **APK** en el repositorio.
