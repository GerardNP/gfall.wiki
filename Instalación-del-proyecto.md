## Instalar dependecias con Composer
> Realizar los comandos dentro de la carpeta del proyecto.

`composer install`

## Archivo de configuración de Laravel
Consultar las variables **DB_DATABASE**, **DB_USERNAME** y **DB_PASSWORD** en el fichero para la posterior configuración de la base de datos. 

`cp .env.example .env`

## Crear un nuevo API key
`php artisan key:generate`

## Base de datos y migraciones
Conectarse a MySQL
`mysql -u homestead -p`

Crear la base de datos
`create database minijuegos;`

Salir de MySQL
`exit;`

Generar las tablas
`php artisan migrate `