# Agregando los assets

***
## Archivos:
En cada carpeta de app/assets/... guardar de acuerdo al tipo.

## Precompilado:
Para poder usar en las vistas, agregar a precompilación. Ejemplo: `Rails.application.config.assets.precompile += %w( main.js )`

## Imágenes desde templates: 
Se guardan en la carpeta public, si estaban en una carpeta, crearla con el mismo nombre.
