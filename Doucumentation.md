# **Documentações do Projeto**
O Projeto deve conter o Banco de dados crud criado no SGBD MySQL, devidamente inserido no arquivo .env, com usuario e senha do seu SGBD.
Sempre que se da Fork ou Clona uma APP Laravel use comandos composer install ou composer update (se o progeto vier com a pasta vendor).
## Install Template Argon

### **Via composer**
1. Cd to your crud app
2. Type in your terminal: composer require laravel/ui and php artisan ui vue --auth
3. Install this preset via composer require laravel-frontend-presets/argon. No need to register the service provider. Laravel 5.5 & up can auto detect the package.
4. Run php artisan ui argon command to install the Argon preset. This will install all the necessary assets and also the custom auth views, it will also add the auth route in routes/web.php
5. In your terminal run composer dump-autoload
6. Run php artisan migrate --seed to create basic users table
7.  Enjoy!