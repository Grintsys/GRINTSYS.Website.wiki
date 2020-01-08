## Pasos para publicar el Website en github pages
### Instalar GitHub pages al proyecto
`npm install gh-pages --save-dev`
### Agregar configuración de github pages
-Buscar archivo **package.json**

Para realizar perfectamente esta configuración debemos agregar tres propiedades que son:
* homepage
* deploy
* predeploy

La primera propiedad que necesitamos agregar en el nivel superior es **homepage**, segundo definiremos esto como una cadena y el valor será "http://{username}.github.io/{repo-name}", {username} es su nombre de usuario de GitHub, y {repo-name} es el nombre del repositorio de GitHub que creó, y esto se mostraría de la siguiente manera:

`"homepage": "http://{username}.github.io/{repo-name}"`

Como segundo paso en la sección **scripts** debemos agregar las propiedades **deploy** y **predeploy** de la siguiente manera:

`"predeploy": "npm run build"`

`"deploy": "gh-pages -d build"`

Para realizar el deploy a GitHub pages ejecute el siguiente comando:

`npm run deploy
`

**Nota:** Si tiene paquetes instalados des actualizados después de ejecutar el comando se le mostrara en consola los paquetes que debe actualizar y que comando ejecutar, luego de eso deberá hacer deploy otra vez.