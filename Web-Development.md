# Installing NPM on Mac
	npm -v
	brew -v
	brew install node
  
  
# Turn Sublime Text into An Awesome IDE for Laravel / PHP with LSP and Intelephense
## Installing Intelephense
	npm -g i intelephense
	
	
# How to Run Laravel Artisan Commands in Sublime Text
## Install Laravel Artisan Package
	Command Palette --> Install Package Control
	Go to Preference->Package Control and type ‘install’.
	Type ‘Laravel 5 Artisan’ 
	
# Download Composer

`php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"`
`php -r "if (hash_file('sha384', 'composer-setup.php') === '756890a4488ce9024fc62c56153228907f1545c228516cbf63f885e036d37e9a59d27d63f46af1d4d07ee0f76181c7d3') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"`
`php composer-setup.php`
`php -r "unlink('composer-setup.php');"`

`$ composer`
-bash: composer: command not found

`$ sudo mv composer.phar /usr/local/bin/composer`

`$ composer `
Composer version 2.1.1 2021-06-04 08:46:46

# Installing Laravel Framework

`$ composer global require laravel/installer`

`$ laravel`
-bash: laravel: command not found

`$ PATH=$PATH:$HOME/.composer/vendor/bin`

`$ laravel`
Laravel Installer 4.2.6

`$ laravel new "Project Name"` OR
`$ composer create-project --prefer-dist laravel/laravel "Project Name"`

`$ php artisan`
Laravel Framework 8.45.1

`$ php artisan serve`
Starting Laravel development server: http://127.0.0.1:8000

`$ php artisan make:auth`
  Command "make:auth" is not defined.  

`$ composer require laravel/ui`
Using version ^3.3 for laravel/ui
./composer.json has been updated

`$ php artisan ui:auth`
Authentication scaffolding generated successfully.

$ npm install


## Compiling Assets (Mix)

`node -v`
`npm -v`

`$ npm run dev`

> > dev
> > npm run development

> > development
> > mix

> sh: mix: command not found

`npm i --save-dev laravel-mix@latest && `
`npm i --save-dev sass-loader@latest && `
`npm i --save-dev postcss@latest && `
`npm i --save-dev webpack@latest`






