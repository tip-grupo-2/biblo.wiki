## Tecnologias
* Ruby 2.5.1
* Rails 4.2.8
* Postgres 10.5

### Instalar Postgres
```
sudo add-apt-repository 'deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main'
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib
```
(Ejemplo para Ubuntu 16.04, para otras versiones chequear [aqui](https://www.postgresql.org/download/linux/ubuntu/))

#### Configuración

Ingresamos al admin
```
sudo -i -u postgres
```
Chequeamos la conexión
```
psql
\conninfo -- Debe decir que estamos conectados. 		
\q
```
Creamos un nuevo rol
```
postgres@user-PC:~$ createuser user
```
Le otorgamos permisos
```
psql 
ALTER ROLE user WITH CREATEDB; --O el permiso que necesitemos
\du --Podemos ver el rol que creamos con los permisos que nuevos
\q  -- salimos
```
creamos db del proyecto
```
createdb biblioteca_popular_development
```
podemos chequear que se haya creado corriendo:

```
psql
\l
```	
### Instalar Ruby
```
 gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E37D2BAF1CF37B13E2069D6956105BD0E739499BDB 
 \curl -sSL https://get.rvm.io | bash -s stable --ruby --rails
```
#### Configuración
```
rvm install 2.5.1
rvm use --default 2.5.1
```
Correr en la raiz del proyecto el comando
```
bundle install
```
Nota: si falla, chequear los logs. Puede ser porque falta la libreria libpq-dev. De ser asi correr:
```
sudo apt-get install libpq-dev
```
y reintentar.

### Correr el servidor 

Ejecutar en consola:
```
rails s
```
Nota: puede que se necesite instalar node-js
```
sudo apt-get install nodejs
```