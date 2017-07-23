# Welcome to the SVI wiki!
SVI is the Silex Voracious Interface — interface to work with Silex, Symfony (and others bundles) like in Symfony 2/3, but not in the usual way! It's a common code which provides own ORM based on DBAL, twig, controllers, Bundles and etc using Silex and Symfony bundles as a base.

## Requirements
**POSIX**! It's becouse SVI works with bundle's assets which uses `ln -s` to symlink files from bunles to the web/bundles dorectory. You want another way? So, I think we should to use more comfortable and modern ways to link assets from bundles to the public directory.

**PHP >= 7** It's becouse, I repeat, we should use more comfortable and modern ways in programming.

Type of **other technologies** is not important, becouse you can realise whatever you want using SVI!