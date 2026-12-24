# Fix-Track
A web-based computer repair management system that allows customers to submit service requests, schedule appointments, track repair progress, and make payments online.

## Demo

*(To be added)*

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. See deployment for notes on how to deploy the project on a live system.

### Prerequisites

* XAMPP (with `zip` and `intl` extensions enabled in .ini)
* MySQL (via XAMPP)
* Composer
* Laravel CLI (`composer global require laravel/installer`)
* Node.js
* VS Code (with PHP Intelephense, Laravel, Laravel Blade Formatter, Laravel Blade Snippets, Laravel Artisan)

### Installation

1. Clone the repo

2. Setup the web

```
cd web
composer install
npm install
```

3. Open XAMPP, then start Apache and MySQL

4. Create a database named fix_track in phpMyAdmin (`http://localhost/phpmyadmin`)

5. Configure the database in .env (remove the hashtags also)

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=fix_track
DB_USERNAME=root
DB_PASSWORD=
```

6. Delete the cache and jobs files from migrations folder (which is found in database folder)

7. Configure the QUEUE_CONNECTION and CACHE_STORE in .env

```
# QUEUE_CONNECTION = runs jobs immediately (sync) — no jobs table needed
QUEUE_CONNECTION=sync

# CACHE_STORE = uses the filesystem (storage/framework/cache) — no database table needed
CACHE_STORE=file
```

8. Create tables from migrations folder 

```
php artisan migrate
```

9. Test the database connection

```
php artisan db:show
```

10. Start the development server

``` 
composer run dev
```

## Deployment

*(To be added)*

## Built With

* [PHP](https://www.php.net/) - Backend Development
* [JavaScript](https://www.javascript.com/) - Frontend Development
* [Laravel](https://laravel.com/php/docs/12.x/installation/) - Fullstack Web Framework
* [Blade](https://laravel.com/docs/blade) - Frontend Templating
* [MySQL](https://www.mysql.com/) - Database

## Contributing

This is a personal portfolio project and is not currently accepting public contributions.

## Versioning

Versioning follows [SemVer](http://semver.org/).

## Authors

* **Marion Kenji** - Initial work - [Mk-Merc](https://github.com/Mk-Merc)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details

## Acknowledgments

* Laravel community for their documentation and development resources
* MySQL for database management