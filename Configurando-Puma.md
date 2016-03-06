# Configurando Puma Web Server

1. Agregar en el Gemfile la gema.
2. Revisar si se ha creado en el directorio de la aplicación el archivo Procfile.
3. En el archivo Procfile debe ir dos líneas: `web: bundle exec puma -t 5:5 -p ${PORT:-3000} -e ${RACK_ENV:-development}` y `web: bundle exec puma -C config/puma.rb`
