# Configurando Puma Web Server

1. Agregar en el Gemfile la gema.
2. Revisar si se ha creado en el directorio de la aplicación el archivo Procfile.
3. En el archivo Procfile debe ir dos líneas: `web: bundle exec puma -t 5:5 -p ${PORT:-3000} -e ${RACK_ENV:-development}` y `web: bundle exec puma -C config/puma.rb`
4. Se crea el archivo `config/puma.rb` para configurar el web server 
`workers Integer(ENV['WEB_CONCURRENCY'] || 2)
threads_count = Integer(ENV['MAX_THREADS'] || 5)
threads threads_count, threads_count

preload_app!

rackup      DefaultRackup
port        ENV['PORT']     || 3000
environment ENV['RACK_ENV'] || 'development'

on_worker_boot do
  # Worker specific setup for Rails 4.1+
  # See: https://devcenter.heroku.com/articles/deploying-rails-applications-with-the-puma-web-server#on-worker-boot
  ActiveRecord::Base.establish_connection
end`

5. En Heroku se asigna las variables `$ heroku config:set MAX_THREADS=1` y `workers Integer(ENV['WEB_CONCURRENCY'] || 2)`
6. Pasos adicionales o detalles en [Heroku Devcenter](https://devcenter.heroku.com/articles/deploying-rails-applications-with-the-puma-web-server#adding-puma-to-your-application) 
