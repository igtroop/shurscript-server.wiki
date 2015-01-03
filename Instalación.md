# Instalación desde Windows
## Servidor de BBDD mongodb
1. Creamos una cuenta gratuita en www.mongolab.com y verificamos el e-mail  
2. En nuestra cuenta dentro de **MongoDB Deployments** damos a **Create new**  
    En **Cloud provider** elegir **Amazon's EU (Ireland) Region (eu-west-1)**  
    En **Plan** elegir **Single-node** y a continuación **Sandbox**  
    Le damos el nombre que queramos a la base de datos  
3.  Una vez creada pulsamos encima de nuestra base de datos, nos saltará una aviso de que tenemos que crear un usuario, creamos un usuario con su contraseña  
4.  Copiamos la dirección que aparece debajo de `To connect using a driver via the standard URI (what's this?):`  
5.  En esa dirección cambiamos **\<dbuser\>** por el usuario que hemos creado antes y **\<dbpassword\>** por la contraseña  
6.  Guardamos esa dirección ya que la necesitaremos en el paso **9** de la siguiente parte  
  
## Servidor Cloud de Node.JS
1. Nos creamos una cuenta gratuita en www.heroku.com
2. Descargamos el heroku toolbet de https://toolbelt.heroku.com/ y lo instalamos
3. Abrimos una consola (Símbolo del sistema) para trabajar y creamos una carpeta donde vamos a poner todo, por ej `dev`
4. Clonamos el repositorio del shurscript-server con el comando:  
    `git clone https://github.com/igtroop/shurscript-server.git`

5. Entramos en la carpeta del shurscript-server  
6. Una vez en la carpeta nos logueamos en heroku con la orden `heroku login`, ponemos el email de registro y el password  
7. Creamos la app en heroku, si nos da igual el nombre ponemos:  
    `heroku apps:create --region eu`  
    Si queremos ponerle algún nombre especial lo añadimos al final:  
    `heroku apps:create --region eu mi-fantastica-app`  
    
    Si ya existe una app con ese nombre nos dará error, si todo ha ido correcto mostrará un mensaje similar a este:  
    
    `Creating mi-fantastica-app... done, region is eu`  
    `https://mi-fantastica-app.herokuapp.com/ | https://git.heroku.com/mi-fantastica-app.git`  
    `Git remote heroku added`  

8. Editamos el archivo server.js de la carpeta con el Notepad++ o cualquier editor que respete/entienda los finales de línea UNIX  
9. Vamos a la línea 49 donde aparece:  
    `var db_uri = process.env.MONGOLAB_URI || 'mongodb://localhost:27017/shurscript'`  
    Y cambiamos el URI del final por nuestra URI de mongolab.com, por ej:  
    `var db_uri = process.env.MONGOLAB_URI || 'mongodb://mi_dbuser:mi_dbpassword@ds012234.mongolab.com:29911/shurdatabase'`  
    Guardamos los cambios y salimos  

10. Ahora ponemos los siguientes comando para guardar los cambios que hemos hecho en nuestro git local:  

    `git config --local user.email "yo@yo.yo"`  
    `git add server.js`  
    `git commit -m "Modificado URI BBDD"`  
    
    Si todo ha ido bien mostrará algo similar a esto:  
    `[master 2735e60] Modificado URI BBDD`  
    ` 1 file changed, 1 insertion(+), 1 deletion(-)`  

11. Subimos el código a heroku para que lo compile con el comando `git push heroku master`  
12. Si todo ha ido bien podemos comprobar que funciona entrando en http://_**nombre-de-mi-app**_.herokuapp.com/config-master  
  
***

Ahora solo queda instalar el nuevo shurscript con soporte para cambiar el backend desde:  
https://github.com/igtroop/shurscript/raw/anycloud/shurscript.user.js