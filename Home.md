# Welcome to the SVI wiki!
SVI is the Silex Voracious Interface — interface to work with Silex, Symfony (and others bundles) like in Symfony 2/3, but not in the usual way! It's a common code which provides own ORM based on DBAL, twig, Controllers, Bundles and etc. using Silex and Symfony bundles as a base.

## Requirements
**POSIX**! It's becouse SVI works with bundle's assets which uses `ln -s` to symlink files from bunles to the web/bundles dorectory. You want another way? So, I think we should to use more comfortable and modern ways to link assets from bundles to the public directory.

**PHP >= 7** It's becouse, I repeat, we should use more comfortable and modern ways in programming.

Type of **other technologies** is not important, becouse you can realise whatever you want using SVI!

## Installation
To install SVI you must cd into your project's directory and run <br/> 
`git clone --depth=1 https://github.com/shibaon/svi.git .`

Don't forget to remove binding to the SVI git repository: `rm -Rf .git`

Next steps:

1. cd to your new project directory
2. cp app/config/config.php.dist app/config/config.php #This file is main config of your project.
3. cp app/config/parameters.php.dist app/config/parameters.php #and make needed changes in new file: db config, mail, etc.<br/>
Don't forget to generate a key for encryption ("secret"), it's very important for security
4. cp app/config/bundles.php.dist to app/config/bundles.php #This file declares bundles which will be loaded and accessible in your project.
5. chmod 777 for app/cache/
6. chmod 777 for app/logs/
7. cp web/.htaccess.dist web/.htaccess #(if you use nginx you know what to do)
8. Do not forget to config nginx, if you use that, for file web/files/.htaccess
9. chmod 777 for web/files
10. cp composer.json.dist composer.json
11. wget https://getcomposer.org/composer.phar
12. php composer.phar install

## Samples
* [Simple Hello World](Simple-Hello-World)
* [Templated HTML5 Hello World](Templated-HTML5-Hello-World)
* [Using parameters in view templates](Using-parameters-in-view-templates)
* [Using base parameters in controllers](Using-base-parameters-in-controllers)
* [Using Services](Using-services)