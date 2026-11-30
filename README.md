# Locations-project

Application web de **location de véhicules, de logements et de places de parking**, développée avec **Laravel 8**.
Réalisé en 2023.

## Fonctionnalités

- Inscription et connexion des utilisateurs (Laravel Breeze)
- Gestion des véhicules : ajout, modification, suppression, galerie d'images
- Gestion des logements et des parkings
- Locations, réservations et conducteurs
- Formulaire de contact avec envoi d'e-mail
- Espace utilisateur et espace administrateur

## Technologies

- PHP 7.3+ / 8, Laravel 8
- MySQL
- Blade, Bootstrap, Tailwind CSS (Breeze)

## Installation

```bash
git clone https://github.com/AMaeva-K1/Locations-project.git
cd Locations-project
composer install
npm install && npm run dev
cp .env.example .env
php artisan key:generate
# configurer la base de données dans .env, puis :
php artisan migrate
php artisan storage:link
php artisan serve
```

Pour le formulaire de contact, renseigner `MAIL_*` et `MAIL_CONTACT_ADDRESS` dans `.env`.
