### Si deseas migrar la configuración que se quedó en los antiguos servidores de shurscript debes realizar estos pasos  

1. Apunta tu API Key, la puedes ver en la pestaña **Acerca de** del shurscript o entrando en tu **Panel Control** de FC, apartado **Temas Suscritos** > **Editar Carpetas**, ahí tendras una carpeta que se llamará shurkey-**XXXXXXXXXXXXXXXX**, ese **XXXXXXXXXXXXXXXX** es tu antigua API Key  

2. Teniendo tu API Key entra entra en tu APP usando esta URL `https://nombre-de-mi-app.herokuapp.com/migrate?apikey=XXXXXXXXXXXXXXXX`  
    En XXXXXXXXXXXXXXXX debes poner tu API Key, si todo ha ido bien veras el siguiente mensaje  
    `"ok": "Migrada configuración para apikey: XXXXXXXXXXXXXXXX"`  
      
    Además entrando en `https://nombre-de-mi-app.herokuapp.com/preferences?apikey=XXXXXXXXXXXXXXXX` podrás ver tu configuración  

### Para poder usar tu propio backend de shurscript tienes dos opciones
* En el código javascript de shurscript que está en el plugin que uses (Greasemonkey, Tampermonkey, etc..) remplazar las referencias a `http://cloud.shurscript.org:8080/` por la URL de tu app `https://nombre-de-mi-app.herokuapp.com/`  
  
* Instalar la nueva versión de shurscript que estoy desarrollando, cuando la tengas instalada verás una opción nueva en preferencias que se llama **Preferencias backend**, ahí puedes poner la URL de tu APP en Heroku para que la use, se debe poner de la siguiente manera `https://nombre-de-mi-app.herokuapp.com/` y pulsar en **Guardar URL**  
      
    Puedes instalarla desde aquí https://github.com/igtroop/shurscript/raw/anycloud/shurscript.user.js  
