####SendToPushManager
#####Clase (singleton) que gestiona el registro en el servidor push.

Métodos:

- register: registra el dispositivo en el servidor push.
 - apikey: apikey proporcionado por el servidor push
 - company: compañía
 - appname: nombre de la app
 - deviceToken: token proporcionado por Google/Apple
- unregister: marca el dispositivo como desintalado (no se reciben notificaciones push).
- configure: configura opciones de registro en el servidor push
 - pushAlert: para indicar si queremos recibir alertas ("enable": queremos recibir alertas; "disable": no queremos recibir alertas; "system": recibimos alertas en base a la configuración que haya puesto el usuario en las notificaciones de la aplicación).
 - pushBadge: para indicar si queremos recibir badges (mismas opciones que las alertas)
 - pushSound: para indicar si queremos recibir un sonido (mismas opciones que las alertas).


