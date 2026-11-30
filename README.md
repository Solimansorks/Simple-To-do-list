How to run :
git clone https://github.com/Solimansorks/Simple-To-do-list.git
cd Simple-To-do-list
unzip todolist.zip
cd todolist
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve

Tech Stack:

Backend: Laravel 10

Frontend: Blade, Tailwind CSS, Alpine.js

Database: MySQL (or any Laravel-supported DB)

CSRF Protection and RESTful routes
